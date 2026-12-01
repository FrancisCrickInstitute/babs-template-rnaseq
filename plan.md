# Plan: converting the BABS bulk RNA-seq downstream analysis into Claude skills

## 1. Goal and constraints

Produce a Claude skills plugin that lets an agent be pointed at an nf-core/rnaseq
output directory, an `experiment_table.csv` and one or more `*.spec` files, and
carry out the BABS downstream analysis (initialisation, exploratory QC,
differential expression, enrichment) exactly as the existing `make`-driven
pipeline does.

Hard constraints:

- The statisticians' R code is the analysis. It is **not** rewritten, refactored
  or "simplified". The skills ship byte-identical copies of `babs/differential/R/*.r`
  and `babs/differential/resources/*.qmd`, and the agent runs that code.
- Nothing in the existing code base is edited. All new material lives in a new,
  self-contained plugin directory at the top of this repo, marked
  `export-ignore` so it never reaches project tarballs (decision 1).
- The user supplies `experiment_table.csv` and the `.spec` file(s). The skills
  validate them and run; they do not invent experimental designs.
- Anything the current `makefile` does that affects the analysis (parameter
  values, file layout, order of steps, container/package versions) is replicated
  faithfully by the skill scripts rather than re-imagined.

The thing being replaced is **only the orchestration layer** (make, the
docs/ingress/nfcore gathering, the Quarto staging). The thing being preserved is
**everything that executes inside R**.

## 2. How the current pipeline works (what the skills must reproduce)

### 2.1 Stage orchestration (`babs/makefile`)

```
docs  ->  ingress  ->  nfcore  ->  differential     (biologic is optional, out of scope)
```

`make all` in `babs/` equals `make differential`; each stage pulls its
prerequisites from the stage upstream of it via make dependencies.

| Stage | What it does | Relevant to the skills? |
|---|---|---|
| `docs` | Checks `*.spec`, `*.config`, `experiment_table.csv`, `samplesheet.csv` exist and are well formed (`ID` first column, `sample_label` second column recommended). | Yes, the validation rules carry over. |
| `ingress` | Copies docs files, strips CR, fills config defaults (`universal=yes`, `strandedness=auto`, `aligner=star_rsem`), md5s fasta/gtf. | Only the CR stripping and the `aligner` default matter downstream. |
| `nfcore` | Builds per-config samplesheet (sqlite join), runs `nf-core/rnaseq` (`-r 3.26.0` in `module.mk`, the version targeted here; the docs example configs still show 3.10.1), symlinks `results/<config>/merged.gene_counts.tsv` and `results/<config>/multi-qc`. | No. The agent starts from an existing nf-core output. The skills must *discover* the same files `differential` would have pulled. |
| `differential` | The downstream R/Quarto analysis. | Yes, entirely. |

### 2.2 What `differential/make run` gathers (the input contract)

For each `data_source` (the basename of a `*.config`, e.g. `GRCh38`) and each
`spec` (basename of a `*.spec`), `make run` assembles this layout inside the
`differential` folder, which is also the working directory for every R chunk
(`quarto render --execute-dir $(CURDIR)`):

```
differential/
├── R/                                   # function library (sourced by every qmd)
├── resources/                           # qmd templates, _quarto.yml, css, html, _extensions, typescript, params.yml
├── extdata/
│   ├── <spec>.spec                      # copied from docs
│   ├── <ds>.config                      # at minimum "<ds>.org.db=org.Hs.eg.db" (prefixed with the data_source name)
│   ├── metadata.csv                     # experiment_table.csv, CR-stripped
│   ├── metadata_<ds>.csv                # metadata INNER JOIN nfcore samplesheet on metadata.ID = samplesheet.sample
│   ├── genes.results/<ds>/*.genes.results            # star_rsem: hard-linked from nfcore/results/<ds>/star_rsem/
│   ├── genes.results/<ds>/star_salmon/<sample>/quant.sf + salmon_tx2gene.tsv   # if aligner=star_salmon
│   └── R.bib                            # knitr::write_bib of every package in renv.lock
├── results/multiqc-<ds>/                # copied from nfcore/results/<ds>/multi-qc
├── data/                                # R objects written by the qmds
├── staging/                             # generated qmds + _quarto.yml + R.bib + css/html/_extensions
├── results/<VERSION>/                   # rendered html, tsv, xlsx, pdf/png figures, manifest
└── logs/
```

### 2.3 Report sections and per-page parameters

`resources/make/project.mk` defines `sections = 00_init 01_exploratory 02_differential 03_enrichment`.
(`04_gene_plots.qmd` exists but is **not** in `sections`, has hard-coded
aesthetics, and is treated as work in progress; excluded by decision 5.)

Pages are instantiated per combination:

| Section | Instantiated per | Parent (must run first) | Reads | Writes |
|---|---|---|---|---|
| `00_init` | data_source | none | `extdata/<ds>.config`, `extdata/metadata_<ds>.csv`, `extdata/genes.results/<ds>/` | `data/counts_<ds>.rda` + `.rds` (annotated `DESeqDataSet`, design `~1`) |
| `01_exploratory` | spec x data_source | `00_init_<ds>` | `data/counts_<ds>`, `extdata/<spec>.spec` | `data/ddsList_<ds>_<spec>.rda`, `data/exploratory_plots.rds`, assay/PC/cluster/expected tsv, manifest |
| `02_differential` | spec x data_source | `01_exploratory_<spec>_<ds>` | `data/ddsList_<ds>_<spec>` | `data/<spec>_x_<ds>.rds` + `.rda` (fitted ddsList with results), `differential_<dataset>.xlsx`, cluster tsv, manifest |
| `03_enrichment` | spec x data_source | `02_differential_<spec>_<ds>` | `data/counts_<ds>`, `data/<spec>_x_<ds>` | enrichment dotplots and csv tables |

Each staged qmd gets a YAML header merged (by `resources/typescript/merge_yml.ts`)
from four sources: the template qmd, `resources/params.yml` (authors), the
make-generated `staging/<VERSION>.params.yml`, and a per-page `staging/<page>.yml`.
The resulting `params` the R code depends on are:

```
res_dir      = results/<VERSION>
VERSION      = git tag | "unreleased" | "modified" (from shared.mk)
GIT_REF      = _<VERSION>-<short hash>     (embedded in every output filename via p2filename / rename_with_tag)
staging_dir  = staging
file_col     = ID                           (metadata_id_column)
name_col     = sample_name
metadata     = extdata/metadata_<ds>.csv
counts       = extdata/genes.results/<ds>/
data_source, spec, specname, data_sourcename, script, section
```

The skill drivers must produce these same params; the R code reads them via the
knitr `params` object (and via `load_params(choose_staging(...))` only when run
interactively outside knitr).

### 2.4 The R data flow (the code that must run unchanged)

- **`00_init.qmd`**: `get_data_source_params()` reads the config; loads/installs
  the `org.db`; chooses rsem vs salmon input by the presence of
  `star_salmon/salmon_tx2gene.tsv`; `tximport` -> `DESeqDataSetFromTximport(~1)`;
  drops all-zero rows; `add_org_annotation()` adds `symbol`/`entrez`/`ensembl`
  via `mapIds`; `trim_names()` shortens sample labels; saves `counts_<ds>`.
  Alternative entry points already in the code: `<ds>.rda`, `<ds>.rds`, `<ds>.csv`
  (limma mode), or simulation when `ID` is blank.
- **`01_exploratory.qmd`**: `load_specs()` evaluates the spec file in a
  controlled environment (the `specification/sample_set/model/mult_comp/...`
  grammar documented in `pkgdown/vignettes/spec.rmd`); `build_dds_list()` expands
  sample_sets x models x comparisons with cascading defaults, applies `subset`,
  `transform`, feature filters, palettes; `sample_norm()` (size factors, `vst`);
  `removeLow()` (`baseMeanMin`); `add_extra_assays()`; then per dataset x model x
  `profile_plot`: top-variable heatmap (`bluster` clustering, `hmap_fn`), sorted
  heatmap, cluster-centroid profiles, 2-D PCA, covariate x PC association
  (`mat_x_terms`), 1-D PC plots; writes assays, PC projections, clusters,
  expected values, manifest.
- **`02_differential.qmd`**: `fit_models()` -> `fit_model()` -> `check_model()`
  (lm rank check, `drop_unsupported_combinations`, constraints) ->
  `fit_comparison()` choosing Wald / LRT / emmeans-expanded `multiWald`
  (`emcontrasts`) / limma / voom; `get_result()` (DESeq2 `results` with `IHW`
  `filterFun`, `alpha`, `lfcThreshold`, `ashr` shrinkage, `class` labels
  `Up*`/`Down*`/`Low Count`/`Outlier`/`Zero Count`, LRT max-fold-change
  heuristic); saves `<spec>_x_<ds>`; `write_results()` (xlsx per dataset);
  summary tables, p-value diagnostics, per-comparison MA plot, significant-gene
  heatmaps, cluster profiles, PCA; manifest.
- **`03_enrichment.qmd`**: four default approaches (GO MF and Reactome, each as
  GSEA and over-representation) via `functional_api()` (clusterProfiler /
  ReactomePA on `entrez` keyed `shrunkLFC`), `default_post_process()`,
  dotplots and `gt` tables.

Shared machinery the qmds rely on: `plot_tracker()`/`table_tracker()` (emit knitr
child chunks and record figure paths), `dmc_heading()`/`src2bullets()` (headings
from the spec), `nested_modify()`/`leaf_modify()` (tree traversal of the
ddsList), `p2filename()` (output naming with `GIT_REF`).

### 2.5 Runtime environment

- R 4.6.0 / Bioconductor 3.23 inside
  `ghcr.io/franciscrickinstitute/babs-environments/bioconductor_docker:3.23-R-4.6.0-v1.14.0`
  (`.env`), run via singularity, docker or bare shell (`EXECUTOR` in `shared.mk`).
- Package versions pinned in `babs/differential/renv.lock`; `resources/_dependencies.R`
  gets `library(<org.db>)` appended before `renv::restore()`.
- Quarto (with Deno for the two `.ts` helpers), `tooltips` and `notes` lua
  extensions, `R.bib` bibliography.
- The `renv`, `R.bib` and `_quarto.yml` generation are make recipes and have to
  be replicated by the skills.

## 3. Design decisions for the conversion

1. **Vendor, don't port.** The plugin contains verbatim copies of `R/`,
   `resources/*.qmd`, `resources/_quarto*.yml`, `resources/params.yml`,
   `resources/css`, `resources/html`, `resources/_extensions`,
   `resources/typescript`, `resources/_dependencies.R`, `renv.lock`, `.env`,
   `resources/docker/`. A `sync-check` script diffs the vendored copies against
   `babs/differential` so drift is impossible to miss.
2. **Replace make with thin driver scripts, one per section.** Each driver does
   exactly what the corresponding make recipe does (write `staging/<page>.yml`,
   run `merge_yml.ts`, build `_quarto.yml` with `sidebar.ts`, `quarto render`
   with `--execute-dir`), nothing more. The R chunks therefore run in the same
   working-directory layout, with the same params, as under `make run`.
3. **The agent's working directory mirrors `differential/`.** The first skill
   creates an analysis folder with the layout in section 2.2 so every relative
   path in the R code resolves unchanged.
4. **Render pages individually and in dependency order** (the makefile's `pages`
   path, which it notes is equivalent to `run` but safer sequentially). This
   gives the agent a natural checkpoint after each section to read logs, surface
   warnings (for example the "Can't estimate some coefficients" rank warning)
   and report back before continuing.
5. **The agent interprets, the R code computes.** New code is limited to
   drivers, validators and read-only summarisers of the output objects. No new
   statistics.
6. **Structure follows the Claude skills anatomy** (`SKILL.md` with name and
   description frontmatter, `scripts/`, `references/`, `assets/`), with one
   orchestrating skill and one skill per stage, so each SKILL.md stays short and
   the heavy material is in references loaded on demand.

## 4. Proposed plugin layout

```
babs-rnaseq-skills/                          # new directory (or repo), nothing else in the repo changes
├── .claude-plugin/plugin.json               # plugin manifest (verify field names against current Claude Code plugin docs)
├── README.md                                # how to install, prerequisites, quick start
├── shared/                                  # single vendored copy used by every skill
│   ├── R/                                   # byte-identical to babs/differential/R
│   ├── resources/                           # byte-identical subset of babs/differential/resources (see section 3, decision 1), including _dependencies.R at its original path
│   ├── renv.lock  .env
│   ├── scripts/
│   │   └── render-section.sh                # generic per-page driver used by ingest and the three analysis skills
│   └── sync-check.sh                        # diff -r against babs/differential; fails on any difference
└── skills/
    ├── babs-rnaseq-downstream/              # orchestrator: the whole workflow, order, decision points
    ├── rnaseq-env-setup/                    # container + renv + quarto readiness
    ├── rnaseq-ingest/                       # nf-core discovery, inputs validation, 00_init
    ├── rnaseq-exploratory/                  # 01_exploratory
    ├── rnaseq-differential/                 # 02_differential
    ├── rnaseq-enrichment/                   # 03_enrichment
    └── rnaseq-report/                       # site assembly, manifest, results reading
```

### 4.1 Skill by skill

**`babs-rnaseq-downstream` (orchestrator)**
- Triggers on: "analyse this nf-core run", "run the BABS downstream", "DESeq2
  on these counts with this spec", any mention of experiment table + spec.
- Body: the stage order and the parent dependencies from section 2.3; what to
  ask the user up front (nf-core results dir, experiment table, spec(s), org.db
  / species, aligner); the checkpoint protocol (after each stage: show the log
  tail, the warnings, the key numbers, ask before continuing only when something
  looks wrong); where outputs land.
- `references/pipeline-overview.md`: condensed version of section 2 of this
  plan. `references/spec-grammar.md`: the `spec.rmd` vignette, verbatim.
  `references/experiment-table.md`: the docs/readme rules.

**`rnaseq-env-setup`**
- Target runtime is singularity on NEMO (decision 2). `scripts/check-env.sh`:
  load the singularity module, report versions, locate or pull the `.sif` for
  the image named in `.env` (`SINGULARITY_IMAGEDIR` then the cache), locate the
  renv cache. The docker and shell branches of `shared.mk` are kept in the
  wrapper for completeness but are untested and documented as such.
- `scripts/restore-renv.sh`: replicate the makefile `renv` target (append
  `library(<org.db>)` to `resources/_dependencies.R`, `renv::restore()`, install org.db,
  `knitr::write_bib` -> `extdata/R.bib`).
- `scripts/run-in-container.sh <cmd>`: the `CONTAINER_OPTIONS` / bind logic from
  `shared.mk`, so every later driver runs through one wrapper regardless of
  executor.
- SKILL.md explains why the pinned image and lockfile matter (reproducibility
  of the statisticians' results) and what to do when the image cannot be pulled.

**`rnaseq-ingest`**
- `scripts/init-workdir.sh <analysis_dir>`: create the section 2.2 layout,
  copy `shared/R`, `shared/resources` into it, and `git init` with a bootstrap
  tag exactly as `resources/shell/isolated.sh` does, so `VERSION`/`GIT_REF`
  and therefore every output filename behave as under `make run` (decision 7).
- `scripts/discover-nfcore.sh <nfcore_results_dir>`: find
  `star_rsem/*.genes.results`, the multiqc folder and the samplesheet of an
  nf-core/rnaseq 3.26.0 run (decision 4); print what was found. Salmon input
  (`star_salmon/*/quant.sf` + `salmon_tx2gene.tsv`) is already understood by
  `00_init.qmd`, so the script reports it if present but it is not a tested
  path. Other release layouts are reported as unrecognised rather than guessed.
- `scripts/stage-inputs.sh`: the gathering recipes from the differential
  makefile: CR-strip the experiment table to `extdata/metadata.csv`; inner-join
  with the samplesheet on `ID` = `sample` to make `extdata/metadata_<ds>.csv`
  (same semantics as the sqlite recipe; report dropped samples); hard-link or
  copy counts into `extdata/genes.results/<ds>/`; copy multiqc to
  `results/multiqc-<ds>/`; write `extdata/<ds>.config` with the `<ds>.` prefix
  and at least `org.db`; copy spec(s) to `extdata/`.
- `scripts/validate-inputs.sh`: the `docs` stage checks (first column `ID`,
  `sample_label` advice, non-empty files), plus the `check_spec` recipe
  (`parse()` every spec in R) and a covariate check (every variable named in
  spec designs/transforms exists in the experiment table).
- `shared/scripts/render-section.sh <section> <ds> [<spec>]`: the generic driver used
  by this and the three analysis skills (per-page yml, `merge_yml.ts`,
  `sidebar.ts` -> `_quarto.yml`, `<VERSION>.params.yml`, `quarto render
  --execute-dir`, log to `logs/`). Lives in `shared/scripts/`, referenced from each skill.
- SKILL.md: run `00_init` and then read `data/counts_<ds>.rds` with a read-only
  helper (`scripts/summarise-counts.R`: dims, samples kept/dropped, annotation
  coverage, organism) so the agent can report the ingest outcome.

**`rnaseq-exploratory`**
- Runs `render-section.sh 01_exploratory <ds> <spec>`.
- `scripts/summarise-exploratory.R` (read-only): feature-filter table, datasets
  and models found in the spec, which profile plots were produced, the
  covariate x PC association table, paths of the figures and tsv downloads.
- `references/reading-exploratory.md`: the explanatory prose already in the qmd
  (heatmaps, cluster centroids, PC association, PC scatter) so the agent
  interprets plots the way the report text does.

**`rnaseq-differential`**
- Runs `render-section.sh 02_differential <ds> <spec>`.
- `scripts/summarise-differential.R` (read-only): loads `data/<spec>_x_<ds>.rds`,
  prints per dataset/model/comparison the counts of `Up*`/`Down*`/other
  classes, the approach used (Wald/LRT/multiWald/limma), the `alpha`,
  `lfcThreshold`, `filterFun` in force, and the xlsx path.
- `references/results-columns.md`: meaning of `baseMean`, `log2FoldChange`,
  `shrunkLFC`, `padj`, `sig`, `class`, `maxLog2FoldChange`, the `A-B|M` naming
  convention, and the caveats paragraph from the spec vignette (multiplicity,
  Table Two fallacy).
- SKILL.md tells the agent what warnings mean (rank deficiency, dropped models
  with no replication, dropped comparisons) and that fixes belong in the spec,
  not in the code. The agent validates the user's spec and explains failures;
  it edits a design only when the user asks (decision 6).

**`rnaseq-enrichment`**
- Runs `render-section.sh 03_enrichment <ds> <spec>`.
- `scripts/summarise-enrichment.R` (read-only): top terms per approach and
  comparison from the csv tables the page writes.
- `references/reading-enrichment.md`: the "Introduction to Functional Analysis"
  text from the qmd (OR vs GSEA, relative effect, NES).

**`rnaseq-report`**
- `scripts/build-site.sh`: the `index.qmd` listing, `notes.md`, the combined
  `manifest<GIT_REF>.txt`, `results/latest` symlink, `downloads.php`
  substitution; optionally the `publish` copy.
- `scripts/list-outputs.sh`: tabulate everything under `results/<VERSION>/`.
- SKILL.md: how to hand results back (the html site, the xlsx, the rds objects
  and how a bioinformatician loads them, as in `BABS-RNASeq.rmd`).

## 5. Step-by-step conversion process

### Phase 0: freeze a reference run (before writing any skill)
1. Run the existing pipeline end to end on the airway test data
   (`make test`, `make test-differential` in the repo root; the cached
   `airway/nfcore.tar.gz` route avoids re-aligning). Keep the whole
   `test/babs/differential` folder as the golden reference: `data/*.rds`,
   `results/<VERSION>/**`, `staging/*.qmd`, `logs/*`.
2. Record the exact image tag, `renv.lock` hash, quarto version and the git
   `VERSION`/`GIT_REF` used, so the skills can be checked against them.
3. Save the generated `staging/*.yml`, `staging/<VERSION>.params.yml` and
   `staging/_quarto.yml`; these are the specification for what the driver
   scripts must emit.

**Phase 0 outcome (done 2026-11-19 on NEMO).** The reference lives in
`/nemo/stp/babs/working/bootj/phase0-reference-20261119/`:
`differential.tar.gz` (the whole `test/babs/differential` folder, without
`renv/library` or any `.env.local*`/`.env.mk`), `nfcore.tar.gz`,
`provenance.txt` and `phase0-determinism.txt`.

- Template commit `43dfede` (main, `v1.17.0-30-g43dfede`), image
  `bioconductor_docker:3.23-R-4.6.0-v1.14.0`, R 4.6.0, quarto 1.9.36.
- Output files are stamped `v9.9.9-35d73cb1`, as `make test-differential`
  sets `VERSION=v9.9.9`. `provenance.txt` says `VERSION=unreleased`, which was
  read outside the test target; the archived file names are the truth.
- Determinism: a second run in a fresh copy gave identical counts and
  identical results for all 14 contrasts (`identical()` TRUE). The tsv/csv
  tables matched once file names were paired across the two version stamps.
- The archived `renv.lock` (md5 `98680fff…`) is not the repo's (md5
  `097d8968…`). The run re-saved it after installing `org.Hs.eg.db` 3.23.1,
  and `rlang` is 1.3.0 instead of the locked 1.2.0; the rest is
  `Repository` field churn. Phase 8 compares against the archived lockfile,
  not the repo's.
- Consequence for Phase 8: skill runs will usually be stamped `unreleased`, so
  `compare-to-reference.sh` must pair files with the version stamp removed and
  ignore it inside `search.json` and the manifest.

**Phase 0 reference re-rendered (2026-12-01).** After PR #49 fixed models
without `profile_plots` (airway M2/M3), the reference was re-rendered from
main `6e506de` with `make test-differential` in an `sbatch` job on `ncpu`, and
archived in `/nemo/stp/babs/working/bootj/phase0-reference-20261201/`
(`differential.tar.gz`, `nfcore.tar.gz`, `provenance.txt`,
`phase0-new-vs-old.txt`). The RUNBOOK's `REFARC` points here; the 20261119
archive is kept.

- Same image, R, quarto and `renv.lock` (md5 `98680fff…`). Files are stamped
  `v9.9.9-26a35b19`.
- Against the 20261119 reference, M1 is identical (0 differing leaves, all M1
  tables and figures match). The only changes are the new M2/M3 outputs and the
  02_differential page no longer containing an R error.
- Render references on compute nodes, not `babs002`: numerics depend on the CPU
  (see iteration 1), which showed up as M1 differences when the PR was tested on
  `babs002`.
- The xlsx session sheet shows `systemfonts` 1.3.4 instead of 1.3.2, coming
  from the shared renv cache; the lockfile is unchanged.

### Phase 1: plugin skeleton and vendored assets
4. Create `babs-rnaseq-skills/` with the layout in section 4; copy the files
   listed in design decision 1 verbatim; write `sync-check.sh` and run it.
5. Write `.claude-plugin/plugin.json` and a README with prerequisites
   (container runtime or R 4.6 + quarto, renv cache location, org.db packages).

### Phase 2: environment skill
6. Write `check-env.sh`, `run-in-container.sh`, `restore-renv.sh` by lifting
   the corresponding logic from `shared.mk` (EXECUTOR branches, bind paths,
   env vars like `OMP_NUM_THREADS`, `BIOCPARALLEL_WORKER_NUMBER`) and the
   makefile `renv` target.
7. Test: inside a fresh directory, the scripts reach a state where
   `Rscript -e 'library(DESeq2); library(IHW); library(emmeans)'` and
   `quarto --version` succeed inside the chosen executor.

### Phase 3: ingest skill
8. Write `init-workdir.sh`, `discover-nfcore.sh`, `stage-inputs.sh`,
   `validate-inputs.sh` and the shared `render-section.sh`.
9. Test `render-section.sh 00_init GRCh38` against the airway reference:
   the staged qmd header must match the reference `staging/00_init_GRCh38.qmd`
   header (modulo `VERSION`/`GIT_REF`/author) and `data/counts_GRCh38.rds` must
   be identical in dims, colData, rowData and counts.
10. Write `summarise-counts.R` and the SKILL.md.

### Phase 4: exploratory skill
11. Test `render-section.sh 01_exploratory GRCh38 analyse` against the
    reference: `ddsList_GRCh38_analyse.rda` equal (sample sets, models,
    assays, filters); every tsv under `results/<VERSION>/01_exploratory_*/`
    equal after stripping `GIT_REF` from names; same set of figures.
12. Write `summarise-exploratory.R`, references and the SKILL.md.

### Phase 5: differential skill
13. Test `02_differential` likewise: `analyse_x_GRCh38.rds` results tables equal
    (padj, shrunkLFC, class) per comparison; xlsx sheets equal.
14. Write `summarise-differential.R`, references and the SKILL.md.

### Phase 6: enrichment skill
15. Test `03_enrichment` likewise (csv tables equal given the same seed).
16. Write `summarise-enrichment.R`, references and the SKILL.md.

### Phase 7: report skill and orchestrator
17. Write `build-site.sh` and `list-outputs.sh`; confirm the rendered site
    opens with the index listing and the manifest downloads resolving.
18. Write the orchestrator SKILL.md and its references (section 4.1).

**Phases 2 to 7 test outcome (reports reviewed 2026-11-25).** Run on NEMO
following `tests/RUNBOOK.md`, stamped `unreleased-944aef0c`. The full
comparison after `build-site.sh` gave 40 pass, 1 fail, 1 skip: `counts`,
`ddsList` and `analyse_x` identical, all 34 tsv/csv tables and all figure
names identical, the same up/down counts for all 14 contrasts. Neither of the
reported failures was a real difference, and both were fixed in the test
scripts:
- The Phase 4 to 6 per-page checks flagged figures and some tsv files as
  missing because they sit under `staging/results/<VERSION>/` until
  `build-site.sh` copies them across; the comparison now reads both folders.
- The one xlsx failure was the `R Packages`/`R Details` session-info sheets
  (render date, one package version, in line with the Phase 0 lockfile
  drift); those sheets now give a WARN. The results sheets were identical.

### Phase 8: end-to-end agent trials
19. Using the skill-creator workflow, write 3 to 4 test prompts (airway with the
    shipped spec; a two-factor spec from `example_docs/analyse.spec`; a
    deliberately broken spec with an unknown covariate; a request to add a
    comparison to an existing spec) and run them
    through an agent with the plugin installed, saving outputs per iteration.
    *Drafted 2026-11-25:* the four cases are in
    `babs-rnaseq-skills/skills/babs-rnaseq-downstream/evals/`
    (`airway-shipped-spec-matches-reference`,
    `airway-two-specs-renders-every-page`,
    `unknown-covariate-stops-before-render`,
    `add-comparison-to-finished-run`), run on NEMO in the Claude Code VS Code extension (the CLI cannot be
    installed there), set up by `tests/prepare-trial.sh` and collected and
    checked by `tests/finish-trial.sh`; `tests/RUNBOOK.md` has the steps. The
    two-factor case adapts the example's single-factor spec (Untreated as
    reference, cell line as a blocking term). The example's interaction spec
    cannot be fitted on airway, because no cell line x treatment cell is
    replicated.
    *Iteration 1 (2026-11-25):* the agent did what each case asks. Two
    harness checks were wrong and were fixed (a trailing comma added to
    chain a new `mult_comp` counted as a changed line; the treatment
    comparison was matched against the reference instead of within the
    run). The two airway runs differed from the reference in the last digits
    (`dispIter`, `shrunkLFC`, PCA, GSEA p-values) with the same package
    versions: the renders ran on the machine VS Code was connected to, not
    a compute node, and the numerical libraries are CPU-dependent.
    Re-rendered on a compute node, `02_differential` matched exactly. Added
    `BABS_SUBMIT` (`.env.local`): `render-section.sh` and `restore-renv.sh`
    re-run themselves as a Slurm job with that command, the drivers'
    counterpart of `make ... sbatch_args=`, but blocking.
    *Iteration 2 (2026-11-30, the two airway cases):* the shipped-spec run
    matched the reference exactly (40 pass, the session WARN). But NEMO
    refuses `srun` outside its interactive partition `nint`, and the agents
    worked round it on their own: one wrote an `.env.local` with
    `--partition=nint`, the other ran all pages in its own `sbatch` script.
    `BABS_SUBMIT` now also takes `sbatch` (submitted with `--wait`, output
    printed at the end), which is the recommended setting, and the skills
    tell the agent to stop and report a failing `BABS_SUBMIT` rather than
    work round it. The two-spec agent also found an R error in
    `02_differential` for models without `profile_plots` (``Error in
    `lst[ind]`: invalid subscript type 'list'``, also hit by the shipped
    spec's M2 and M3) that the harness missed: it is printed as ordinary
    output, not an error block. The checks now count it. It is in the
    vendored R code, so it is fixed in `babs/differential`, not here.
    *Iteration 3 (2026-12-01, all four cases, after PR #49 and the
    re-rendered reference):* every objective check passed. The shipped-spec
    run matched the reference (40 pass, the session WARN); no page had an R
    error; every render went through `BABS_SUBMIT` with `sbatch`, with no
    workarounds. Agents asked or reported the nf-core version
    inconsistently: one grepped the MultiQC report for `v3.10.1` and asked,
    the others said it could not be read. `discover-nfcore.sh` only looked in
    `pipeline_info/`, which a BABS nfcore folder lacks; it now falls back to
    the MultiQC report. The cached airway output is nf-core/rnaseq 3.10.1,
    not the tested 3.26.0, so every fresh-ingest case now gets that note:
    the ingest skill asks once, after validation and before
    `restore-renv.sh`, and the cases record the question as expected.
    Side finding, a template issue: after the add-comparison edit, the GO
    GSEA for the unchanged C1 lost two borderline terms, because
    `03_enrichment.qmd` seeds once per page and the permutations depend on
    the comparisons before it.
20. Compare against the Phase 0 reference with
    `babs-rnaseq-skills/tests/compare-to-reference.sh`: same objects, same
    tables, same figure set. Fix drivers until they match; the R code is never
    the thing fixed. The same script, driven by `tests/RUNBOOK.md`, is how the
    test steps of Phases 2 to 7 are run.
21. Have the statisticians review one full agent run and the SKILL.md texts
    (particularly what the agent is told to say about results).

### Phase 9: polish
22. Tune the skill descriptions for triggering (skill-creator's description
    optimiser), package, document installation, and add the plugin directory
    to `.gitattributes` as `export-ignore` (the one edit outside the plugin
    directory, agreed in decision 1).

## 6. Verification standard

A skill run is correct when, for the same inputs, image, lockfile and seed, it
produces the same `data/*.rds` contents and the same tsv/csv/xlsx tables as
`make run`, differing only in `VERSION`/`GIT_REF`, author metadata and
timestamps. This is checkable because all randomness is seeded from
`settings$seed` and the code is identical.

## 7. Decisions (agreed 2026-11-16)

1. **Location.** The plugin lives in this repo as a top-level directory, marked
   `export-ignore` in `.gitattributes`, so project tarballs never include it
   and the vendored R code sits next to its source for the sync check.
2. **Executor.** Singularity on NEMO with the pinned BABS bioconductor image
   and the renv cache on fast disk. Docker and bare-R paths are retained from
   `shared.mk` but untested and flagged as such in the env skill.
3. **Report.** The full Quarto HTML report is rendered, because the figure and
   table helpers only write their outputs inside knitr and this is the only
   way to run the qmd code unchanged.
4. **nf-core layout.** The ingest skill targets nf-core/rnaseq 3.26.0 (the `-r` pinned in `babs/nfcore/module.mk`)
   `star_rsem` output (`star_rsem/<sample>.genes.results` plus multiqc). Other
   releases and Salmon are reported, not assumed.
5. **Sections.** `00_init`, `01_exploratory`, `02_differential`,
   `03_enrichment`. `04_gene_plots.qmd` and the `biologic` export are out of
   scope.
6. **Spec role.** The user supplies the spec. The skills parse-check it, check
   its covariates against the experiment table and explain failures. They
   edit a design only when the user asks, using the vignette grammar, and
   never draft a spec unprompted.
7. **Git versioning.** The analysis directory is `git init`ed with a bootstrap
   tag as `isolated.sh` does, so `VERSION`/`GIT_REF` and the output filenames
   match a make run.
8. **Multiple specs and configs.** The drivers loop over spec x data_source,
   honouring `<ds>.spec` / `<ds>.nospec` from the config, as the makefile does.
9. **Crick-specific text.** Terms of Use and the BABS affiliations in
   `params.yml` stay verbatim, consistent with vendoring the qmds byte for byte.

## 8. Explicitly out of scope

- Running nf-core/rnaseq, fetch_ngs, or any alignment.
- The Shiny `Explorer.R`, RStudio/Jupyter launchers, publishing to intranet.
- Any change to statistical methodology, defaults, thresholds or plots.
