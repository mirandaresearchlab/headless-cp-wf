# Headless CellProfiler

Run CellProfiler on microscopy plates with Nextflow to produce label masks and one combined table of cell measurements.

**You must provide your own CellProfiler pipelines.** The workflow needs two files: `1_illumination.cppipe` and `2_analysis.cppipe`.
Make them for your images: your channels, your objects and your measurements.
The files in `cp-configs/` are examples for one screen. They do not fit other images.
See [provide your own pipelines](docs/usage.md#provide-your-own-pipelines).

## Quick start

Install [Nextflow](https://docs.seqera.io/nextflow/install) and Docker (or Apptainer on a cluster).
You do not install CellProfiler: the workflow runs it in a container image.
The image is private, so log in one time first: see [installation](docs/getting-started/installation.md#a-use-the-container).
Run this command from the repository folder. Replace `<samplesheet.csv>` with your samplesheet: one row per image file.
To make it from a folder of plate folders, see [Prepare the inputs](docs/usage.md#prepare-the-inputs).
Replace `<configs>` with the folder that holds your two pipeline files.

```bash
nextflow run . -profile local,docker --input <samplesheet.csv> --configs <configs> --project my_run
```

Use `-profile local,apptainer` with Apptainer. To use a conda environment instead of a container, see the [installation guide](docs/getting-started/installation.md).
For clusters, GPUs and other computers, see [examples for different computers](docs/usage.md#examples-for-different-computers).

Results go to `projects/my_run/`, unless that name belongs to another run.
Nextflow prints the actual output path. Both supplied profiles preserve work files.
On the Berzelius cluster, follow [Run on Berzelius](docs/how-to/run-on-hpc.md).

## Documentation

Start with the [documentation home](docs/index.md), [first run](docs/tutorials/first-run.md),
or [troubleshooting](docs/how-to/troubleshooting.md).
The MkDocs site includes job diagrams, setup, inputs, outputs, and generated reference pages.
See [preview and build instructions](docs/about/contributing.md).
The hosted documentation is at <https://mirandaresearchlab.github.io/headless-cp-wf/>.

## Citation

No project DOI or citation file is supplied. Record the code revision, pipeline files,
and environment versions used for your analysis. See [citation guidance](docs/about/citation.md).

## License

No license file is supplied in this checkout. Ask the maintainers about reuse permissions.
