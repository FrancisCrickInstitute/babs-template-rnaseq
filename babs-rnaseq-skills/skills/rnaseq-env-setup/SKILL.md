---
name: rnaseq-env-setup
description: Prepare and check the runtime for the BABS RNA-seq downstream analysis - the pinned BABS Bioconductor singularity image (R 4.6.0 / Bioconductor 3.23), the renv library from renv.lock, Quarto, and the R.bib bibliography. Use before rendering any BABS rnaseq report page, when a render fails with missing packages or a missing image, or when asked to check, pull or set up the analysis container or renv.
---

# Runtime for the BABS RNA-seq analysis

The results are only reproducible with the pinned container image (`.env`:
`ghcr.io/franciscrickinstitute/babs-environments/bioconductor_docker:3.23-R-4.6.0-v1.14.0`)
and the package versions in `renv.lock`. Do not substitute a different R,
Bioconductor or package version to "get it working". If the image cannot be
obtained, stop and tell the user.

`PLUGIN` = two directories above this file. Every script takes `--dir ANALYSIS_DIR`.

## Supported executor

**Singularity on NEMO** is the tested path (plan decision 2). Set
`EXECUTOR=docker` or `EXECUTOR=shell` only if the user asks. Both are
transcribed from `shared.mk` but untested, and `shell` is not reproducible.

The analysis directory's `.env` chain is read as make reads it: `.env`,
`.env.local`, `.env.$USER`, `.env.local.$USER`, from the outermost
directory inwards. On NEMO, `.env.local` normally needs:

```
export SINGULARITY_MODULE=Singularity/3.11.3
export SINGULARITY_IMAGEDIR=/path/to/shared/sif/store
export SINGULARITYENV_RENV_PATHS_ROOT=/path/on/fast/disk/renv-cache
export BABS_SUBMIT="sbatch --partition=ncpu --cpus-per-task=8 --mem=64G --time=0-02:00:00"
```

Without `SINGULARITYENV_RENV_PATHS_ROOT`, `--containall` gives a throw-away
home directory and packages are reinstalled on every call.

With `BABS_SUBMIT` set, `render-section.sh` and `restore-renv.sh` run
themselves as a Slurm job with that command. They wait for it and print its
output, so use them exactly as without it. With `sbatch` the output is
printed when the job ends (it is kept in `logs/slurm-<driver>-<jobid>.out`;
`logs/html-<page>.log` shows a render's progress meanwhile). `srun` also
works where the cluster allows it; NEMO allows interactive `srun` only on
its interactive partition, so use `sbatch` there. Outside a Slurm job,
set it whenever Slurm is available: the numerical libraries give results
that differ in the last digits from one CPU type to another, so renders on
a login node do not reproduce renders on compute nodes, and the renders are
too heavy for a shared login node anyway. `check-env.sh` says when Slurm is
there but `BABS_SUBMIT` is not set. Inside a Slurm job (`SLURM_JOB_ID` set)
it is ignored.

`BABS_SUBMIT` is the user's setting. If it is missing, or the cluster rejects
it (an unknown or interactive-only partition, say), stop and tell the user,
with the error and a suggested line for their `.env.local`. Do not write or
edit `.env` files yourself, and do not get round it by submitting your own
job scripts: the user chose where the work runs and what it may use.

## Steps

1. `PLUGIN/skills/rnaseq-env-setup/scripts/check-env.sh --dir ANALYSIS_DIR`
   reports the executor, the singularity version, where the `.sif` is, and the renv cache.
   - Image missing: re-run with `--pull`. Pulling from ghcr.io may need
     `DOCKER_USERNAME`/`DOCKER_PASSWORD` (falls back to `GITHUB_PAT`). Ask the
     user to set these; never type a token yourself.
2. After `rnaseq-ingest/stage-inputs.sh` has written `extdata/<ds>.config`, run
   `PLUGIN/skills/rnaseq-env-setup/scripts/restore-renv.sh --dir ANALYSIS_DIR`.
   This replicates the makefile `renv` target, with one addition:
   - adds `library(<org.db>)` to `resources/_dependencies.R`
   - runs `renv::restore()`, then installs the org.db packages
   - runs `renv::restore()` again (not in the makefile): installing the
     org.db packages can upgrade a dependency past its locked version, and
     this puts it back so the library matches `renv.lock`
   - commits ("Renv initialised by pipeline")
   - writes `extdata/R.bib`

   The first run downloads a lot. Run it in the background (with `BABS_SUBMIT`
   it runs on a compute node).
3. Confirm with `check-env.sh --dir ANALYSIS_DIR --deep`. It runs R and
   quarto inside the container and prints versions of DESeq2, IHW, emmeans,
   ashr, clusterProfiler and ReactomePA. Anything `MISSING` means the restore failed: read
   `logs/renv.log`.

## Running anything else in the container

`PLUGIN/shared/scripts/run-in-container.sh --dir ANALYSIS_DIR -- <command>`
uses the same bind, env and `--containall --cleanenv` options as `shared.mk`.
Read-only R helpers go through `PLUGIN/shared/scripts/run-r-helper.sh`.
