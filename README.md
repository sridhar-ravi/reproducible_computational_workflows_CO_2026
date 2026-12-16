# Reproducible Computational Workflows 2026

This introductory repository demonstrates how to create, document, and reproduce isolated Python and R software environments on High-Performance Computing (HPC) systems, including Digital Research Alliance of Canada clusters.

It covers two approaches:

- **Python:** Isolated environments using `virtualenv` and `requirements.txt`.
- **R:** Custom package libraries using `R_LIBS_USER` and project-level environments using `renv`.

The examples use Python 3.13 and R 4.5.0. Adjust the module versions to match the software available on your HPC system.

> **Important:** Package lockfiles help reproduce software dependencies, but they do not capture every system-level dependency, compiler, GPU driver, or hardware-specific requirement. For greater portability, consider using containers such as Apptainer alongside environment lockfiles.

---

## Table of Contents

1. [Python Environment Isolation and Reproduction](#1-python-environment-isolation-and-reproduction)
   - [A. Create and Freeze an Environment](#a-create-and-freeze-an-environment)
   - [B. Reproduce from `requirements.txt`](#b-reproduce-from-requirementstxt)
2. [R Environment Isolation and Reproduction](#2-r-environment-isolation-and-reproduction)
   - [Option A: Custom R Library (`R_LIBS_USER`)](#option-a-custom-r-library-r_libs_user)
   - [Option B: Project-Level Environment with `renv`](#option-b-project-level-environment-with-renv)
3. [Containerized Workflows with Apptainer](#3-containerized-workflows-with-apptainer)
   - [Create a Definition File (`fastani.def`)](#a-create-a-definition-file-fastanidef)
   - [Build and Run the Container](#b-build-and-run-the-container)
4. [Archiving and Citation](#4-archiving-and-citation)
5. [Additional Resources](#5-additional-resources)

---

## 1. Python Environment Isolation and Reproduction

Python virtual environments allow you to isolate package dependencies for individual projects without modifying the system-wide Python installation.

On HPC systems, consider building temporary environments in node-local storage, such as `$SLURM_TMPDIR`, when available. This avoids unnecessary use of your home directory and can improve I/O performance.

### A. Create and Freeze an Environment

The following example creates an isolated environment, installs packages, and records their versions in `requirements.txt`.

```bash
# Load the target Python module
module load python/3.13

# Create and activate an isolated virtual environment
ENVDIR=/tmp/$RANDOM
virtualenv --no-download $ENVDIR
source $ENVDIR/bin/activate

# Upgrade pip and install required packages from local HPC wheels
pip install --no-index --upgrade pip
pip install --no-index tensorflow

# Export exact package versions (including +computecanada tags)
pip freeze --local > requirements.txt

# Clean up the temporary environment
deactivate
rm -rf $ENVDIR
```

- `--no-index` prevents pip from accessing online package indexes. It does not, by itself, identify where local packages are stored.
- `pip freeze` records installed package versions, including transitive dependencies.
- Keep `requirements.txt` in your Git repository.

### B. Reproduce from `requirements.txt`

Run the following commands in an interactive session or within a Slurm job to recreate the environment.

```bash
module load python/3.13
ENVDIR=/tmp/$RANDOM
virtualenv --no-download $ENVDIR
source $ENVDIR/bin/activate

pip install --no-index --upgrade pip
pip install --no-index -r requirements.txt
```

**HPC considerations:**

- Use the same Python version and compatible package builds when reproducing an environment.
- Packages containing compiled extensions may depend on the CPU architecture, operating system, compiler, CUDA version, and other system libraries.
- The wheelhouse must contain compatible packages for the selected Python version and platform.

Documentation: [Digital Research Alliance of Canada – Python](https://docs.alliancecan.ca/wiki/Python/en)

---

## 2. R Environment Isolation and Reproduction

R package dependencies can be managed using either a custom library directory or `renv`.

Use a custom library when you need a separate package installation location. Use `renv` when you want to record and restore project-specific package versions.

### Option A: Custom R Library (`R_LIBS_USER`)

A custom R library allows you to install packages into a project-specific directory instead of the default user library.

```bash
# Load the required R module
module load r/4.5.0

# Create a custom package library
mkdir -p "$PWD/workflow_1_R/library"

# Set the custom library location
export R_LIBS_USER="$PWD/workflow_1_R/library"

# Install packages into the custom library
R -e 'install.packages("ggplot2", repos="https://cloud.r-project.org")'

# Verify the library paths
R -e '.libPaths()'
```

To use this library in an R script:

```r
# Add the custom library to the search path
.libPaths(c(
  Sys.getenv("R_LIBS_USER"),
  .libPaths()
))

library(ggplot2)
```

**Important:** A custom library directory provides package isolation, but it does not automatically record package versions. You must document the installed package versions separately if you want to reproduce the environment.

### Option B: Project-Level Environment with `renv`

[`renv`](https://rstudio.github.io/renv/) provides project-level package isolation and records package versions and sources in a lockfile named `renv.lock`.

This is the recommended approach when sharing R projects with collaborators or reproducing analyses on different HPC systems.

#### 1. Initialize the project

```bash
# Load the required R module
module load r/4.5.0

# Create the project directory
mkdir -p "$PWD/workflow_1_Renv"
cd "$PWD/workflow_1_Renv"

# Initialize renv
R -e 'renv::init()'
```

Initialization creates the project infrastructure, including `.Rprofile`, `renv/`, and `renv.lock`.

#### 2. Install packages and create the lockfile

```bash
# Install required packages
R -e 'renv::install("ggplot2")'

# Record project dependencies in renv.lock
R -e 'renv::snapshot()'
```

By default, `renv::snapshot()` records packages identified as dependencies of the project. If you need to capture all packages in the project library, you can use:

```r
renv::snapshot(type = "all")
```

After installing or updating packages, run `renv::snapshot()` again and commit the updated lockfile to Git.

#### 3. Restore the environment on another HPC system or node

Clone the repository and load the compatible R module:

```bash
# Load the R version used by the project
module load r/4.5.0

# Move to the project directory
cd workflow_1_Renv

# Restore packages recorded in renv.lock
Rscript -e 'renv::restore(prompt = FALSE)'
```

The project `.Rprofile` activates `renv` when R starts in the project directory. The restore operation installs the package versions recorded in `renv.lock`.

**HPC considerations:**

- The appropriate R version should be loaded before restoring `renv` so compiled packages link against compatible system libraries.
- Run `renv::restore(prompt = FALSE)` on a login or data-transfer node if compute nodes lack internet access.
- Redirect the `renv` package cache (`export RENV_PATHS_CACHE="/scratch/$USER/renv/cache"`) to avoid exceeding `/home` storage quotas.
- Load required system modules (such as `gdal`, `proj`, or `udunits`) prior to restoration when packages depend on external C/C++ libraries.

---

## 3. Containerized Workflows with Apptainer

When your workflow requires specific OS-level libraries, system binaries, or complex toolchains, **Apptainer** (formerly Singularity) packages the entire software stack into a single portable `.sif` image file.

### A. Create a Definition File (`fastani.def`)

Define the base OS and installation steps in a plain-text recipe file (`fastani.def`):

```singularity
Bootstrap: docker
From: ubuntu:22.04
Stage: build

%post
    apt-get update && apt-get -y upgrade
    ln -fs /usr/share/zoneinfo/America/New_York /etc/localtime
    export DEBIAN_FRONTEND=noninteractive
    apt-get -y install fastani
```

### B. Build and Run the Container

Build the Singularity Image Format (`.sif`) file from your definition recipe and verify the installation:

```bash
# Load Apptainer if required on your cluster
module load apptainer

# Build the container image
apptainer build fastani.sif fastani.def

# Launch an interactive shell inside the container and verify the tool
apptainer shell fastani.sif
Apptainer> fastANI -version
```

To run commands non-interactively inside a Slurm job script:

```bash
apptainer exec fastani.sif fastANI -version
```

**HPC considerations:**

- Building containers from a `.def` file requires internet access. Some build may require `fakeroot` privileges or building on a local Linux machine before transferring the `.sif` image to the HPC cluster.
- Commit the human-readable `.def` recipe file to Git, and archive large compiled `.sif` images on **Zenodo** (supports files up to 50 GB).
- Use `--bind /path/to/data` (or `--bind /cvmfs` when needed) to expose host directories inside the container at runtime.

Documentation: [Digital Research Alliance of Canada – Apptainer](https://docs.alliancecan.ca/wiki/Apptainer)

---

## 4. Archiving and Citation

For journal submissions and long-term reproducibility:

1. **Anonymized Peer Review:** Connect your GitHub repository to the [Open Science Framework (OSF)](https://osf.io/) to generate a view-only, anonymized link for double-blind peer review.
2. **Permanent DOI Archiving:** Link your repository to [Zenodo](https://zenodo.org/) and publish a tagged release (e.g., `v1.0.0`) to mint a permanent, citable DOI for your code, `requirements.txt`, and `renv.lock`.

---

## 5. Additional Resources

- [Digital Research Alliance of Canada – Python Documentation](https://docs.alliancecan.ca/wiki/Python/en)
- [Digital Research Alliance of Canada – R Documentation](https://docs.alliancecan.ca/wiki/R)
- [Digital Research Alliance of Canada – Apptainer Documentation](https://docs.alliancecan.ca/wiki/Apptainer)
- [`renv` Official Documentation](https://rstudio.github.io/renv/)

