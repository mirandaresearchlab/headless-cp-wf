# The software of every workflow task: CellProfiler 4.2.8.1, Cellpose-SAM (cellpose 4.0.6 with a
# CUDA PyTorch, which also runs without a GPU), the Cellpose-SAM model, and the packages of bin/*.py.
# bin/ and plugins/ are not in the image: each task gets them from the repository.
# Build: docker build -t headless-cp-wf:<tag> container/
FROM mambaorg/micromamba:2.10.0-debian13-slim@sha256:e1476182cd40eb1f7c0cfae4adec9bfd78f3d7f05c61368306abfdc8939c1198

USER root
# procps: Nextflow uses ps for the task metrics.
RUN apt-get update && apt-get install -y --no-install-recommends procps && rm -rf /var/lib/apt/lists/*

COPY conda-linux-64.lock requirements.txt /tmp/
RUN micromamba install -y -n base -f /tmp/conda-linux-64.lock \
    && micromamba clean -a -y \
    && /opt/conda/bin/python -m pip install --no-cache-dir --no-deps -r /tmp/requirements.txt

# Set without an activation script, because Apptainer does not run one. HOME: a writable folder for
# any user (Apptainer sets its own HOME). The model is in the image, so tasks need no internet.
ENV PATH=/opt/conda/bin:$PATH \
    JAVA_HOME=/opt/conda/lib/jvm \
    HOME=/tmp \
    CELLPOSE_LOCAL_MODELS_PATH=/opt/cellpose/models
RUN python -c "from cellpose.models import cache_CPSAM_model_path; cache_CPSAM_model_path()" \
    && chmod -R a+rX /opt/cellpose \
    && cellprofiler --version

LABEL org.opencontainers.image.source="https://github.com/mirandaresearchlab/headless-cp-wf"
ENTRYPOINT []
CMD ["bash"]
