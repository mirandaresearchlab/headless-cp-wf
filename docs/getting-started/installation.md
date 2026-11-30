# Install the workflow

This page prepares a computer that can run the workflow. You need Nextflow, and one of these two:

| Option | You install | Use it when |
|---|---|---|
| A. Container (recommended) | Nextflow, and Docker or Apptainer | You can read the GitHub repository. The software versions are the same everywhere |
| B. Conda environment | Nextflow and the `cp-headless` conda environment | You cannot use Docker, Apptainer or Singularity |

## Before you start

Use a Linux workstation or your cluster's supported Linux environment.
The repository uses Bash and Unix commands. Other operating systems were not validated here.
Obtain a copy of this repository from your maintainer, then open a terminal in its root folder.
The root contains `main.nf` and `environment.yml`.

Nextflow requires Bash and Java 17 or later, as described in its [installation guide](https://docs.seqera.io/nextflow/install).

## A. Use the container

1. Install Nextflow 25.10.4 or later with the [official installation guide](https://docs.seqera.io/nextflow/install).
   On a cluster without Java, Conda can install both: `conda create -n nextflow -c conda-forge -c bioconda "nextflow>=25.10.4"`.
2. Get a container program:
    - On a laptop, workstation or server: install [Docker](https://docs.docker.com/engine/install/). Docker Desktop on macOS and Windows (WSL 2) also works.
    - On an HPC cluster: use the Apptainer or Singularity of the cluster. Ask your cluster support if `apptainer --version` and `singularity --version` both fail.
3. Log in to the GitHub container registry, one time. The image is private: only people with access to the
   [repository](https://github.com/mirandaresearchlab/headless-cp-wf) can download it.
    1. On GitHub, make a personal access token (classic) with only the permission `read:packages`:
       **Settings**, **Developer settings**, **Personal access tokens**, **Tokens (classic)**.
       Copy the token. GitHub shows it only once.
    2. Log in with your container program. Give your GitHub user name, and paste the token when the command asks for a password:

        ```bash
        docker login ghcr.io -u <github-user>
        apptainer registry login -u <github-user> docker://ghcr.io
        singularity remote login -u <github-user> docker://ghcr.io
        ```

        Use the line for your container program. It saves the login in your home folder, so you do this one time on each computer.
        Nextflow then uses the same login when it downloads the image.
4. Check that the container program can run the image. The first time, this downloads the image (about 8 GB):

    ```bash
    docker run --rm ghcr.io/mirandaresearchlab/headless-cp-wf:1.0.0 cellprofiler --version
    apptainer exec docker://ghcr.io/mirandaresearchlab/headless-cp-wf:1.0.0 cellprofiler --version
    ```

    Use the line for your container program. Expected result: `4.2.8.1`.

That is all. The image has CellProfiler, Cellpose-SAM, the Cellpose-SAM model and the Python packages of the workflow.
Add `docker`, `apptainer` or `singularity` to the profile of every run, for example `-profile local,docker`.
See [examples for different computers](../usage.md#examples-for-different-computers).

!!! note "Computers that can use the image"
    The image is for Linux on x86-64 processors (Intel and AMD), like most workstations and clusters.
    On a Mac with an Apple processor, Docker Desktop runs it more slowly, through emulation.
    It does not run on ARM servers, for example NVIDIA Grace.

## B. Use a conda environment

Install Conda using your institution's instructions or the
[official Miniforge guide](https://github.com/conda-forge/miniforge#install).

### 1. Create the CellProfiler environment

```bash
conda env create -f environment.yml
conda activate cp-headless
```

Expected result: Conda creates and activates `cp-headless`.
The environment pins Python 3.9.19 and CellProfiler 4.2.8.1.
It also includes NumPy, SciPy, scikit-image, tifffile, pandas, pyarrow (for the Parquet tables), and pytest.
An environment made before pyarrow was added needs it once: `conda install -c conda-forge pyarrow=16.1.0` in the activated environment.
Do not install pyarrow with pip there: the pip wheel loads an older system C++ library, and then pandas does not import.
For Cellpose-SAM it installs cellpose 4.0.6 and PyTorch 2.5.1 with CUDA 12.1 from pip.
This PyTorch also runs on computers without a GPU. It needs about 5 GB of disk space.
The file pins key packages, but it is not a complete dependency lock file.
The complete list of the validated environment is in `container/conda-linux-64.lock` and `container/requirements.txt`.
Allow time and internet access for downloads and dependency resolution.

!!! important "Activate this environment for each run"
    The profiles enable Conda support but no process declares a Conda environment.
    Nextflow therefore uses the Python and CellProfiler commands from the launch environment.
    The profiles do not automatically install `environment.yml`.

### 2. Install Nextflow separately

Keep Nextflow available outside the CellProfiler environment.
Follow the [official installation guide](https://docs.seqera.io/nextflow/install) to install version 25.10.4 or later.
Use 25.10.4 when reproducing the baseline documented in this repository.

If activating Conda changes Java, set `NXF_JAVA_HOME` to your Nextflow-compatible Java installation.
Do not change CellProfiler's Java dependencies merely to satisfy the Nextflow launcher.
Your cluster administrator can provide the appropriate Java location.

### 3. Check the active tools

Run these checks after activating `cp-headless`:

```bash
python --version
python -c "from importlib.metadata import version; print(version('cellprofiler')); print(version('cellprofiler-core'))"
nextflow -version
cellprofiler --help
```

Expected values: Python 3.9.19, two lines containing 4.2.8.1, Nextflow 25.10.4 or later, and CellProfiler help text.
An import error or missing command means the environment is not ready.

For Cellpose-SAM on a GPU, also check that PyTorch sees the GPU. Run this on a computer or node with a GPU:

```bash
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

Expected value: `2.5.1+cu121 True`. On Berzelius, this was checked on an A100 node.

The first SEGMENT task downloads the Cellpose-SAM model (`cpsam`, 1.2 GB) to `~/.cellpose/models`.
To use a model file that you already have, give its folder with `--cellpose_models <folder>`.

## Prepare storage and data

Keep inputs, results, and work files in separate folders.
The default local budget is 2 CPUs and 16 GB. Each task requests 6 GB.
These are scheduler requests, not measured minimum requirements for all datasets.
See [resource planning](../reference/resources.md) before processing large images.

The repository does not include images. Use your own images, with one folder per plate.
Then continue with the [first run](../tutorials/first-run.md).
