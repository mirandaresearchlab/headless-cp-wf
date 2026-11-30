# Run your own images

Use this guide after installing the software and checking the small example.

## Prepare the inputs

A run needs two inputs: a samplesheet (`--input`) and the folder with the two pipeline files (`--configs`).
The samplesheet is a CSV file with one row per image file:

```text
plate,well,site,channel,path
plate1,A02,1,DNA,/data/plate1/A02_s1_w1.tiff
plate1,A02,1,RNA,/data/plate1/A02_s1_w2.tiff
plate1,A02,1,AGP,/data/plate1/A02_s1_w3.tiff
plate1,A02,1,Mito,/data/plate1/A02_s1_w4.tiff
plate1,A02,1,ER,/data/plate1/A02_s1_w5.tiff
```

These five rows form one image set. `channel` is the image name in the pipelines.
The files can have any names and be in any folder. A relative path starts from the folder of the samplesheet.
Extra columns become metadata in the per-cell table. All columns are in [file formats](reference/file-formats.md#samplesheet).

Every image set needs all channels of the pipelines. All images within one plate must have the same width and height.
Do not use RGB images, image stacks, or floating-point TIFFs.
Plate names must start with a letter or digit. Remaining characters may be letters, digits, dots, underscores, or hyphens.
Do not name a plate `logs`, `pipelines`, or `manifests`.

### Make the samplesheet from plate folders

You do not have to write the samplesheet by hand. Your files can be in plate folders
(`images/<plate>/<file>.tiff`), with names that the filename rule of the pipelines can read.
Then this command writes the samplesheet for you:

```bash
python bin/make_samplesheet.py --images images --configs cp-configs --out samplesheet.csv
```

The script skips hidden files, such as macOS `._` files. Open the result and check it.
Delete rows to run only some plates, wells, or sites.
Every run also writes its samplesheet to `logs/run_inputs/samplesheet.csv`.

You must also provide two CellProfiler pipeline files. See [Provide your own pipelines](#provide-your-own-pipelines).

## Provide your own pipelines

The workflow does not create pipelines. You provide the two CellProfiler pipeline files.

!!! important "The files in `cp-configs/` are examples"
    The supplied files fit one screen. That screen has five channels (DNA, RNA, AGP, Mito, ER) and its own file names.
    They may not fit your channels, your file names or your objects. Make your own files for your images.

The configuration folder must contain exactly these two `.cppipe` files:

- `1_illumination.cppipe`: calculates the illumination correction of each plate
- `2_analysis.cppipe`: applies the correction, finds the cells and measures them

The workflow stops with an error if the folder has other `.cppipe` files or if one of the two names is missing.
Use CellProfiler 4.2.8.1 to make and save the files. Keep the filename and channel rules the same in both pipelines.
Before the first job starts, PREPARE checks the pipelines. The rules are on the page [Change a CellProfiler pipeline](how-to/modify-pipeline.md).
Test your pipelines on a few image sets before you run a full screen.

Give the folder with `--configs <folder>`. On Berzelius, see [Before you start](how-to/run-on-hpc.md#before-you-start).

## Start a local run

Run from the repository root. Replace `samplesheet.csv` with your samplesheet.
This command uses Docker for the software:

```bash
nextflow run . -profile local,docker \
  --input samplesheet.csv --configs cp-configs \
  --outdir results --project screen01 \
  --nf_work_dir work-screen01
```

Expected results go to `results/projects/screen01/`.
If another session owns that project name, Nextflow warns and uses its session ID instead.
Always use the output path printed at startup.

## Choose a profile

The profile has two parts, with a comma between them: where the tasks run, and where the software comes from.
For example, `-profile local,docker` runs the tasks on this computer, in the Docker container.

| Where the tasks run | Use it for |
|---|---|
| `local` | This computer. The tasks share `--total_cpus` and `--total_memory` |
| `berzelius` | Slurm jobs on the Berzelius cluster. See [Run on Berzelius](how-to/run-on-hpc.md) |

| Where the software comes from | What the computer needs |
|---|---|
| `docker` | Docker. Rootless Docker also works: the profile finds it and changes the user settings for it |
| `apptainer` | Apptainer. Most HPC clusters have it |
| `singularity` | SingularityCE or Singularity 3, on older clusters |
| None of these | The activated `cp-headless` conda environment (see [installation](getting-started/installation.md)) |

With `docker`, `apptainer` or `singularity`, every task runs in the same container image:
`ghcr.io/mirandaresearchlab/headless-cp-wf:1.0.0`.
The image has the same software as `environment.yml`: CellProfiler 4.2.8.1, Cellpose-SAM (cellpose 4.0.6 with PyTorch 2.5.1)
and the Cellpose-SAM model. So you do not install CellProfiler, and the versions are the same on every computer.
The image is private. Log in one time first: see [installation](getting-started/installation.md#a-use-the-container).
The first run downloads the image (about 8 GB). Later runs use the saved copy.
With `--segmentation gpu`, the profile gives the GPU to the SEGMENT tasks only. You do not add a GPU option.

Always select a profile. Without one, profile-specific resource limits, reports, and retries do not apply.
Use single-dash Nextflow options such as `-profile` and `-resume`.
Use double-dash workflow parameters such as `--input` and `--batch_size`.
All workflow parameters appear in the [generated reference](reference/parameters.md).

## Examples for different computers

All examples use the same inputs. Only the profile and the resources change.
Results always go to `<outdir>/projects/<project>/`.

### A laptop or workstation with Docker

Give the cores and the memory that the run can use:

```bash
nextflow run . -profile local,docker \
  --input samplesheet.csv --configs cp-configs \
  --outdir results --project screen01 \
  --total_cpus 8 --total_memory '32 GB'
```

Each task uses one core and `--task_memory` (default 6 GB). So 8 cores and 32 GB run 5 tasks at the same time.
The same command works on a server with rootless Docker.

### A workstation with an NVIDIA GPU, for Cellpose-SAM

Add `--segmentation gpu`. The computer needs the NVIDIA driver and the NVIDIA Container Toolkit for Docker:

```bash
nextflow run . -profile local,docker \
  --input samplesheet.csv --configs cp-configs-cellpose \
  --outdir results --project screen01 \
  --total_cpus 16 --total_memory '64 GB' \
  --segmentation gpu
```

Only one SEGMENT task at a time uses the GPU. The measurements (ANALYSIS) use the CPUs.

### An HPC cluster with Slurm and Apptainer

Write a small configuration file for your cluster, for example `my-cluster.config`.
Ask your cluster support for the partition names and your account:

```groovy
process {
    executor = 'slurm'
    queue = '<cpu partition>'
    clusterOptions = '--account=<account>'
    resourceLimits = [cpus: 64, memory: '256 GB', time: '72h']

    // Only for --segmentation gpu: SEGMENT goes to the GPU partition with one GPU.
    withName: SEGMENT {
        queue = '<gpu partition>'
        clusterOptions = '--account=<account> --gpus=1'
    }
}
executor {
    queueSize = 50
}
```

Then start Nextflow in a small batch job or a `screen` session on the login node, as your cluster allows:

```bash
export NXF_APPTAINER_CACHEDIR=/<shared folder>/containers
nextflow run . -profile apptainer -c my-cluster.config \
  --input samplesheet.csv --configs cp-configs \
  --outdir /<shared folder>/results --project screen01 \
  --nf_work_dir /<shared folder>/work-screen01
```

- `NXF_APPTAINER_CACHEDIR` keeps one copy of the image (one file, about 8 GB) for all runs. Use a folder with space, not your home folder.
- The work folder and the results must be on storage that the compute nodes can read.
- `-profile apptainer` without `local`: your file sets the executor. Use `singularity` if your cluster has Singularity.

### A cluster without internet on the compute nodes

Nextflow downloads the image on the computer where Nextflow runs. If that computer has no internet either,
download the image on a computer that has internet, and copy the file to the cluster.
Log in on that computer first (see [installation](getting-started/installation.md#a-use-the-container)):

```bash
apptainer pull headless-cp-wf-1.0.0.sif docker://ghcr.io/mirandaresearchlab/headless-cp-wf:1.0.0
```

Then add this line to your configuration file (`my-cluster.config`), with the full path of the file:

```groovy
process.container = '/<shared folder>/headless-cp-wf-1.0.0.sif'
```

### The Berzelius cluster

Use the scripts in `scripts/` with `ENGINE=apptainer`. See [Run on Berzelius](how-to/run-on-hpc.md#run-in-the-container).

### Without a container

Activate the `cp-headless` conda environment (see [installation](getting-started/installation.md)) and use only the first part of the profile:

```bash
conda activate cp-headless
nextflow run . -profile local \
  --input samplesheet.csv --configs cp-configs \
  --outdir results --project screen01
```

If you forget both the container profile and the conda environment, the run stops at the start with this message:
`CellProfiler not found. Add a software profile, for example -profile local,docker or -profile local,apptainer, or activate the cp-headless conda environment.`

## Segment only

With RunCellpose (Cellpose-SAM) in `2_analysis.cppipe`, you can stop the run after segmentation,
for example to check the masks before you spend CPU time on the measurements.
Add `--segmentation_only`:

```bash
nextflow run . -profile local \
  --input samplesheet.csv --configs cp-configs-cellpose \
  --outdir results --project screen01 \
  --nf_work_dir work-screen01 \
  --segmentation_only
```

PREPARE, ILLUMINATION and SEGMENT run. ANALYSIS and MERGE do not, so there is no `cp_features/`.
SEGMENT publishes one folder per batch to `masks/<plate>/<batch>/`: the label masks in `masks/`,
`mask_manifest.csv` (which mask belongs to which image set and object) and `validation.json`.

To measure later, run the same command without `--segmentation_only` and with `-resume SESSION_ID`
(see [Resume a run](#resume-a-run)). Nextflow reuses the ILLUMINATION and SEGMENT tasks, and runs only
ANALYSIS and MERGE. Do not change other options, or the reused tasks run again.

Without RunCellpose, segmentation is part of ANALYSIS, and `--segmentation_only` stops the run at the start
with `--segmentation_only needs RunCellpose in 2_analysis.cppipe`.

## Resume a run

Keep `.nextflow/`, the work directory, inputs, code, and original output folder.
Resume from the same launch directory with the same active environment.

The startup message includes the session ID, inputs, and output path.
It omits the profile, resource overrides, batch size, and custom work directory.
Add those original options when resuming.

Template only: replace `SESSION_ID` with the ID from `run.json`.

```bash
nextflow run . -profile local \
  --input samplesheet.csv --configs cp-configs \
  --outdir results --project screen01 \
  --nf_work_dir work-screen01 \
  -resume SESSION_ID
```

Do not change the samplesheet before a resume. A changed samplesheet runs PREPARE again, and then every task.

Nextflow can reuse valid cached tasks when their inputs and settings still match.
Missing work outputs or changed inputs can cause tasks to run again.
Neither profile deletes work files automatically.
Only remove a run's work data after checking and archiving results, when you no longer need resume.

With `--project`, both profiles write `trace.txt`, `report.html`, and `timeline.html` to `report/` in the project folder.
Without `--project`, they overwrite these files in the launch folder. Avoid concurrent runs from the same launch folder.
For cluster use, see [run on Berzelius](how-to/run-on-hpc.md).
