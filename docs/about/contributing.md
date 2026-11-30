# Build and maintain the documentation

Use this page to preview the site and keep it consistent with the code.

## Preview the site

Run from the repository root with Python 3.12 available:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-docs.txt
.venv/bin/python -m mkdocs serve
```

Expected result: MkDocs serves the guide at `http://127.0.0.1:8000`.
Stop the server with Ctrl-C. Documentation dependencies are separate from the CellProfiler environment.

For a strict build:

```bash
.venv/bin/python -m mkdocs build --strict
```

Expected result: the static site appears in `site/` with no warnings or broken internal links.
The build hook regenerates parameter defaults from configuration files,
CLI arguments from Python syntax, and pipeline module lists from the `.cppipe` files.
It does not import CellProfiler or run scientific jobs.
Edit explanations in the generator and source settings in their original files.
Do not edit generated reference pages directly.

Mermaid diagrams use [Material's supported configuration](https://squidfunk.github.io/mkdocs-material/reference/diagrams/).
The browser renders them from text. A strict build checks Markdown and links, but does not execute Mermaid in a browser.

## Continuous checks and optional hosting

The `docs` GitHub Actions workflow builds documentation on pushes and pull requests.
Each push to the default branch also publishes the site to
[GitHub Pages](https://mirandaresearchlab.github.io/headless-cp-wf/).
Pull requests build the site but never publish it.
Hosting requires GitHub Actions as the source in the repository's Pages settings.

The `pre-commit` workflow runs on the same events. It runs the ruff and Nextflow hooks of
`.pre-commit-config.yaml`. On a pull request from a branch of this repository, it commits their fixes
to the pull request branch ("Apply pre-commit fixes"). Then it runs the hooks again. They must pass without changes.
On a pull request from a fork, it cannot push. It shows the changes and fails: run pre-commit locally and push the result.
After the hooks, it runs the `tests` workflow on the commit that passed them.
These are the input, output, merge and segmentation-task tests, with NumPy, tifffile, pyarrow and pytest only.
The CellProfiler and Cellpose tests do not run on GitHub.
After a fix commit, pull it (`git pull`) before you push again.

## Pre-commit checks

The CellProfiler plugin tests run locally before each commit. Install the hooks once:

```bash
conda env create -f environment.yml
uvx pre-commit install
```

When a Python file, pipeline or `environment.yml` changes, the hook runs the full suite in
the `cp-headless` environment through `scripts/test-cellprofiler.sh`. It works with conda, mamba
or micromamba. Set `CP_ENV` to use another environment name or a prefix path.
A second hook runs the strict documentation build when documentation sources change.
Ruff fixes and formats changed Python files, then reports the errors it cannot fix. Its settings are in `ruff.toml`.
`nextflow lint -format` formats the workflow, the modules and the configuration files, then reports errors.
It needs `nextflow` on `PATH`, for example in the activated `cp-headless` environment.
If a hook changes files, the commit stops. Check the changes, add them with `git add`, and commit again.
Run every check by hand with `uvx pre-commit run --all-files`.

## Code layout

The workflow follows the nf-core layout:

| Path | Content |
|---|---|
| `main.nf` | Entry point: checks the parameters, chooses the output folder, starts the workflow |
| `workflows/cellprofiler.nf` | The workflow: how the samplesheet, plates and batches flow through the steps |
| `modules/local/<step>/main.nf` | One process each: PREPARE, ILLUMINATION, SEGMENT, ANALYSIS, MERGE |
| `nextflow.config` | All parameters, reports and profiles |
| `conf/base.config` | Process settings for every profile |
| `conf/local.config`, `conf/berzelius.config` | Executor settings for one profile |
| `bin/` | Python scripts that the processes run. `cp_inputs.py` is the shared input library |
| `plugins/` | The SaveLabelMasks CellProfiler module |
| `scripts/` | Berzelius run scripts |
| `container/` | The container image: `Dockerfile` and the two lock files with the exact package versions |
| `.github/workflows/` | GitHub checks: documentation, pre-commit, tests, and the container image (`container.yml`) |
| `tests/` | Unit tests and `make_fixture.py` |

Python functions use NumPy-style docstrings. The processes stage `bin/` and `plugins/` as inputs,
so a change to a script reruns the tasks that use it on `-resume`.

## Check software changes

In the full `cp-headless` environment, run:

```bash
python -m pytest -q tests
```

Expected result: all tests pass. The full suite requires CellProfiler and Java.
The input, output, and merge tests can also run with their smaller NumPy/tifffile/pyarrow/pytest dependencies.
Keep documentation changes with the behavior changes they describe.
See [pre-commit checks](#pre-commit-checks) to run the full suite automatically before each commit.

### Test the whole workflow with stubs

`tests/test_workflow_stub.py` runs `main.nf` from start to end with `nextflow run -stub`, on a
samplesheet of tiny TIFFs (2 plates, 3 batches). Each process has a `stub:` block that writes
small stand-in files instead of running CellProfiler, so the test takes less than a minute.
It needs Nextflow and Java, and is skipped without them. GitHub runs it in the `workflow-stub` job.

PREPARE runs `prepare.py --stub`: it checks the samplesheet and plans the batches as in a real run,
but copies the pipelines unchanged and writes a short contract. The later stubs write which plate,
batch, group and illumination folder each task got, and MERGE writes these records to
`<plate>.parquet` (a text file in a stub run). The test checks that:

- each batch gets the illumination folder of its own plate;
- with RunCellpose, each batch gets the SEGMENT folder of its own plate and batch;
- each batch reaches the MERGE task of its plate exactly once;
- a new run with `--project` writes into `projects/<project>/`.

Run it for both configurations (`cp-configs/` and `cp-configs-cellpose/`) after any change to
`workflows/`, `modules/`, `main.nf` or the configs:

```bash
python -m pytest -q tests/test_workflow_stub.py
```

When you add a process or change its outputs, change its `stub:` block too, so that it writes the
same output names as the `script:` block. A stub run does not test CellProfiler, the pipelines or
the measurements: the other tests and a real run on the tutorial images do that.

### Tests of the Parquet output

`tests/test_merge.py` also tests the Parquet table that MERGE writes. Each test has a one-line docstring:

| Test | What it proves |
|---|---|
| `test_parquet_matches_csv_value_by_value` | Row n of the Parquet file is row n of the merged CSV, and every value equals the CSV text parsed by the type rule. It runs with one row per row group and with the default row group size |
| `test_parquet_types_do_not_depend_on_values` | The column types come from the column names: a measurement column with `nan` is still a float column, with nulls |
| `test_value_that_is_not_a_number_fails` | A measurement that is not a number stops the conversion |
| `test_check_finds_two_swapped_cells` | The read-back check finds two cells that changed places |
| `test_check_finds_nucleus_of_another_cell` | The read-back check finds a row that holds the nucleus of another cell |
| `test_check_finds_a_lost_cell` | The read-back check finds a file with fewer rows than MERGE counted |
| `test_command_writes_only_the_parquet_table` | The `plate` command writes `<plate>.parquet` and deletes its temporary CSV |

Run only these tests with `python -m pytest -q tests/test_merge.py -k "parquet or check"`.

## Update the container image

The profiles `docker`, `apptainer` and `singularity` run every task in one image.
`process.container` in `conf/base.config` names the image, for example `ghcr.io/mirandaresearchlab/headless-cp-wf:1.0.0`.
`container/Dockerfile` builds it. It installs exactly the packages in two lock files:

| File | Content |
|---|---|
| `container/conda-linux-64.lock` | Every conda package of the `cp-headless` environment, with version and checksum |
| `container/requirements.txt` | Every pip package of the same environment (Cellpose-SAM and PyTorch) |

The lock files come from an environment that passed the tests. Do not edit them by hand.
To change the software:

1. Change `environment.yml`. Update the `cp-headless` environment and run the tests in it (`python -m pytest -q tests`).
2. Write the two lock files from that environment. Nextflow is not in the image, so the first command removes it:

    ```bash
    env=/path/to/envs/cp-headless
    conda list -p "$env" --explicit --md5 | grep -v '/nextflow-' > container/conda-linux-64.lock
    { echo '--extra-index-url https://download.pytorch.org/whl/cu121'
      conda list -p "$env" | awk '$NF == "pypi" {print $1 "==" $2}'; } > container/requirements.txt
    ```

3. Give the image a new tag in `conf/base.config`, for example `1.0.0` to `1.1.0`.
4. Open a pull request. The `container` check builds the image on a GitHub computer. Then it runs the CellProfiler tests
   and the stub run of the whole workflow (`-profile local,docker`) in the image.
5. Merge. On the default branch, the same check publishes the image to the GitHub container registry (ghcr.io).

The check never replaces a published tag: results made with a tag always keep the same software.
If `container/` changes and the tag stays the same, the check fails with a message.
Each run writes the image name to `run.json` (`container`), so a result always shows its software.

!!! note "The image is private"
    The package on ghcr.io stays private. Users log in one time with a token (see [installation](../getting-started/installation.md#a-use-the-container)).
    After the first publish, check who can download it: the organization page, then **Packages**, `headless-cp-wf`,
    **Package settings**, **Manage access**. Select **Inherit access from source repository**, so that everyone
    who can read the repository can download the image. Do not change the visibility to public.

To run the tests in the image on your computer (here with Apptainer):

```bash
apptainer exec docker://ghcr.io/mirandaresearchlab/headless-cp-wf:1.0.0 python -m pytest -q tests
STUB_PROFILE=local,apptainer python -m pytest -q tests/test_workflow_stub.py
```

The second command needs Nextflow, Java, NumPy, tifffile and pytest on the computer.

## Validation status

The documentation was checked against `main.nf`, both profiles, Python helpers, pipelines, and saved work artifacts.
The strict MkDocs build passed. All 26 input, output, and merge unit tests passed.
Those tests used Python 3.9.25, NumPy 1.24.4, tifffile 2022.4.8, and pytest 7.4.4.
This smaller test environment is not the complete pinned CellProfiler environment.
The documentation skill checker reported zero errors and three configuration warnings.
Two concern the unknown hosting URLs. The third concerns the absent Nextflow schema.
Parameter documentation instead reads defaults directly from the configuration files.
The real-image fixture command was run in a temporary folder.
The table-reading example was checked against a saved plate table.

A complete Nextflow run, a fresh Conda install, and Slurm execution were not performed.
On Berzelius, the conda setup in [Run on Berzelius](../how-to/run-on-hpc.md) was done.
A test with `scripts/berzelius-interactive.sh` on 18 cores ran all 62 tasks on 3 plates (54 image sets).
It took 22 minutes and 5.1 core-hours.

The three Berzelius scripts then ran on a small input: 3 plates with 2 cropped image sets each.
Each run had 14 tasks and ended with `[SUCCESS] completed=14 failed=0`.
Each run wrote 98 table rows to its own results folder.

- `scripts/berzelius-run.sbatch` (Slurm head job): completed in 5 minutes 47 seconds.
- `scripts/berzelius-interactive.sh` (6-core Slurm allocation): completed in 1 minute 39 seconds.
- `scripts/berzelius-run-plates.sbatch` (one plate at a time): completed in 15 minutes 40 seconds.
  It ran 3 plates, wrote the `DONE` files and deleted the work folders.

A run with three plates of 17,100 images each stopped on plate 3 because two tasks reached a time limit of 2 hours.
The failure text in [When a job stops or fails](../how-to/berzelius-faq.md#when-a-job-stops-or-fails) comes from that run.
The restart of that run, and a `scancel` of the head job, were not tested when the FAQ was written.

The small runs found two problems. Both are fixed and checked again.
Projects that started from the repository folder shared one session and one results folder.
The check for free disk space was skipped when `nscquota` gave no answer. The script now tries three times.
This workspace did not provide Nextflow, Conda, or CellProfiler.
Historical runtime and disk figures are labelled in [resource planning](../reference/resources.md).
Scientific claims require representative image review beyond these software checks.
