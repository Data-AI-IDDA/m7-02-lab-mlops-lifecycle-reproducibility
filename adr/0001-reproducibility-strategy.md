# ADR 0001: Reproducibility Strategy for NorthStar Models

**Status:** Accepted  
**Date:** 2024-06-10  
**Deciders:** ML Platform Team, Dispatch ML Team, SRE  

---

## Context

NorthStar's two production models (ETA, Dispatcher Routing) are currently stored as ad-hoc S3 objects named with suffixes like `_FINAL.onnx`, with no registry, no dataset versioning, and no record of which code version or data snapshot produced any given artifact. A post-incident review in Q1 2024 showed the team could not reproduce the last ETA model within two days — the data pipeline had been re-run and overwrote the training dataset. Regulatory requirements under the EU AI Act (applicable to logistics automation at our scale from 2025) also require that we demonstrate reproducibility on demand for any model in production.

---

## Decision

We adopt a four-layer reproducibility strategy. Each layer is owned by a specific tool and enforced in CI.

### Layer 1 — Environment

All training runs execute inside a **Docker container** built from `training/Dockerfile` in the monorepo. The `FROM` line pins a specific image digest, not a tag (e.g., `FROM python:3.11.9@sha256:abc123…`). Python dependencies are pinned via `pip-compile` (pip-tools) to a locked `requirements.lock` that includes all transitive dependencies with hashes. The container image is built by GitHub Actions and pushed to AWS ECR with a tag matching `git_sha`. The MLflow run records the full image digest (`training_image` field). No training runs are permitted outside this container — the CI pipeline rejects any run that does not log a `training_image` lineage field.

### Layer 2 — Data

Dataset snapshots are versioned with **DVC** backed by S3 (`s3://northstar-dvc-store`). Every snapshot is committed to DVC at creation time, producing a `.dvc` pointer file with a SHA-256 content hash (`dataset_hash`). The training harness reads the dataset by calling `dvc pull <dataset_version_tag>` at the start of every run, and logs both `dataset_hash` and `dataset_version` to MLflow. The raw data pipeline is also DVC-tracked, so the full provenance chain from raw events → feature store snapshot is reproducible by running `dvc repro`. Snapshots are retained in S3 for 18 months; after archival, the `.dvc` pointer and SHA-256 remain in Git permanently.

### Layer 3 — Code

All training code lives in the monorepo under `ml/`. Every model registration requires a `git_sha` pointing to a clean commit on `main` (no dirty working trees). GitHub Actions enforces this: the `register-model` step fails if `git status --porcelain` is non-empty. Branch protection rules require squash-merge to `main` with a passing CI run. The combination of `git_sha` + `training_image` digest uniquely identifies the exact code + environment used for any registered model version. To reproduce a run: `git checkout <git_sha> && docker pull <training_image> && dvc pull <dataset_version>`.

### Layer 4 — Randomness

All stochastic operations (train/validation split, weight initialization, data augmentation, hyperparameter search) receive a single global `random_seed` integer (default: `42`). This seed is passed explicitly to NumPy (`np.random.seed`), Python's `random` module, PyTorch (`torch.manual_seed` + `torch.cuda.manual_seed_all`), and scikit-learn estimators via their `random_state` parameter. The seed is logged as a required MLflow lineage field. For GPU training, we additionally set `CUBLAS_WORKSPACE_CONFIG=:4096:8` and call `torch.use_deterministic_algorithms(True)` to eliminate non-deterministic CUDA ops. The CI evaluation job re-runs training with the logged seed on each registered version to verify bit-for-bit reproducibility before promotion to Staging.

---

## Alternatives Rejected

- **Rely on S3 object timestamps for data versioning.** S3 timestamps are mutable (object copies reset them), not content-addressed, and give no way to reconstruct the exact byte sequence used for training. A pipeline re-run silently overwrites the dataset. This is what caused the Q1 2024 incident.

- **Use `requirements.txt` with unpinned ranges (e.g., `torch>=2.0`).**  Unpinned ranges mean `pip install` on different dates produces different environments. A regression that appeared 3 months later could be caused by a transitive dependency bump that is impossible to isolate without a lock file. We reject this in favor of `pip-compile` lock files with hashes.

- **Per-notebook experiment tracking (manual copy-paste of metrics into a spreadsheet).** This was the status quo. It does not capture hyperparameters, dataset versions, or environment, and cannot be queried programmatically. MLflow gives us a queryable, artifact-linked record at near-zero overhead once the training harness logs it.

---

## Consequences

- Every training run must be executed via the CI pipeline or the `train.sh` wrapper script that enforces logging of all lineage fields. Ad-hoc `python train.py` runs on developer laptops are permitted for exploration but may not be registered.
- The DVC S3 bucket (`northstar-dvc-store`) becomes a critical dependency. SRE must include it in backup and availability SLOs (target: 99.9% read availability).
- Enforcing deterministic GPU ops (`torch.use_deterministic_algorithms(True)`) imposes a ~5–15% training time penalty on GPU workloads. This is acceptable at current model sizes; revisit if training time exceeds 6 hours.

---

## Revisit If

- The team moves to distributed multi-GPU or multi-node training at scale (e.g., >8 GPUs), where full bit-for-bit determinism across nodes is impractical and the performance cost of deterministic ops becomes prohibitive — at that point, statistical reproducibility (same model quality within confidence intervals) may replace exact reproducibility for the randomness layer.
