# ADR 0001: Reproducibility Strategy for NorthStar Models

**Status:** Accepted
**Date:** 2026-05-30

## Context

Both production models (eta, dispatcher-routing) are stored as bare files in S3
(e.g. eta_v2_FINAL.onnx) with no registry, no dataset versioning, and no run metadata.
Last quarter an ETA regression took three days to investigate and could not be reproduced
because neither the dataset version, Python environment, nor random seed were recorded.

## Decision

**Layer 1 - Environment:** Docker + AWS ECR image digest pinning.
Dockerfile hard-pins Python 3.11.9, CUDA 12.4.1, ONNX Runtime 1.18.0.
pip-compile generates requirements.lock committed to git.
ECR image digest (sha256:...) logged to MLflow as base_image_digest per run.
CI rejects any job referencing a mutable tag like :latest.

**Layer 2 - Data:** DVC backed by s3://northstar-data/.
Every split tracked with SHA-256 manifest hash (dataset_hash).
Frozen eval split under S3 Object Lock COMPLIANCE mode, 2-year retention.
dvc.lock and mlflow_run_id committed to git per training run.
Airflow pre-training task runs dvc status; aborts on uncommitted changes.

**Layer 3 - Code:** Git SHA (exact HEAD commit, never a branch name).
Only CI-originated runs can be promoted to Staging (ci_run_id lineage gate).
Mono-repo: feature engineering, training, and evaluation share one SHA.

**Layer 4 - Randomness:** RANDOM_SEED env var, explicit seeding at every call site.
numpy.random.default_rng(seed), torch.manual_seed(seed),
torch.cuda.manual_seed_all(seed), sklearn random_state=seed.
PYTHONHASHSEED fixed in Dockerfile CMD.
torch.use_deterministic_algorithms(True) enforced; CI fails if absent.

## Alternatives Rejected

- S3 ETag + timestamp dataset tracking: ETags change on multipart re-upload;
  exact root cause of last quarters failed reproduction.
- conda instead of Docker: cannot pin CUDA/libstdc++ causing float non-determinism.
- Hard-coded seed in script: stale on first edit; MLflow param externalization preferred.

## Consequences

- CI is the only path to a promotable artifact; adds ~10 min to iteration loop.
- DVC discipline required: dvc add before training; Airflow enforces via dvc status.
- Monthly base-image reviews; no ad-hoc mid-sprint package upgrades permitted.

## Revisit If

Team grows beyond 10 engineers AND torch.use_deterministic_algorithms(True) causes
>5% GPU throughput loss, OR SOC 2 / ISO 27001 requires tamper-evident ML metadata store
(evaluate Weights & Biases Artifacts or SageMaker Experiments at that point).
