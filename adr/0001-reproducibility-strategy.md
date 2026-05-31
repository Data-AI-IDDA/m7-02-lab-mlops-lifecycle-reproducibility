# ADR 0001: Reproducibility strategy for NorthStar models

## Context
Models currently live in S3 as hand-named files like `eta_v2_FINAL.onnx`, with no registry, no dataset versioning, and no record of the code, environment, or seed that produced them. We cannot rebuild any past model bit-for-bit, which makes debugging regressions and satisfying audit requests impossible.

## Decision
We pin reproducibility across all four layers and enforce that the pins are recorded as registry lineage (see `model-registry.yaml`) before any version can enter Staging.

- **Environment.** Training and serving run in a **Docker image pinned by digest** (`@sha256:...`), not a floating tag. Python dependencies are locked with **`uv` + a committed `uv.lock`** (alternatively Poetry's lockfile); CUDA/driver versions are baked into the base image. The image `env_digest` is stored on every registered model so the exact toolchain is recoverable.
- **Data.** Datasets are versioned with **DVC**: the data lives in S3 but each training input is a content-addressed snapshot whose `dataset_hash` (sha256) is committed to git alongside the code. The frozen evaluation set is a separate DVC-tracked artifact with an `eval_set_version` tag, so gate metrics are always computed against a known, immutable set.
- **Code.** Every training run records its **`git_sha`**, and CI refuses to register a model from a dirty working tree. The training entrypoint is a committed config (Hydra/YAML), so hyperparameters are versioned with the code rather than passed ad hoc on the command line.
- **Randomness.** A single **`random_seed`** is set and propagated to the framework, NumPy, and the data-split/shuffling logic, and is stored in lineage. We enable deterministic dataloader ordering and accept the documented residual nondeterminism of GPU kernels (recorded in the model card).

All five+ lineage fields (`git_sha`, `dataset_hash`, `mlflow_run_id`, `env_digest`, `random_seed`, `eval_set_version`) are **required** by the registry's Staging gate — a run missing any of them cannot be promoted.

## Alternatives rejected
- **Rely on S3 timestamps / `*_FINAL` naming for data and models.** No content addressing means a silently mutated file looks identical; impossible to prove which data trained which model. This is the status quo that broke.
- **`requirements.txt` with unpinned versions + a `latest` Docker tag.** Transitive deps and base-image drift make the environment unreproducible weeks later; "works on my machine" returns.
- **Heavyweight platform (full Kubeflow + Feast feature store) up front.** Overkill for a 4-engineer team and two models; the operational cost outweighs the benefit at this scale. We adopt MLflow + DVC, which a team this size can run in a sprint.

## Consequences
- Every training run must execute in CI (or a pinned container) and emit complete lineage; ad-hoc local runs cannot be promoted. This adds discipline but guarantees rebuildability.
- The team maintains a DVC remote and a model-registry backend (Postgres + S3 artifacts), plus an image-build pipeline — modest ongoing infra ownership.
- Storage grows with retained dataset snapshots and `retention_versions: 10` per model; a lifecycle/pruning job is required to bound cost.

## Revisit if
- Scale or compliance changes — e.g. regulatory audit requiring bit-identical GPU reproduction, or the team/model count grows enough to justify a managed feature store and full pipeline orchestration (Kubeflow/SageMaker Pipelines).
