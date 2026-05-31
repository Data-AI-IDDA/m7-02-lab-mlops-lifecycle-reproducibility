# ADR 0001: Reproducibility Strategy for NorthStar Models

**Status:** Accepted
**Date:** 2026-05-31
**Deciders:** ML Team (4 engineers), CTO
**Ticket:** MLOPS-42

---

## Context

NorthStar's two production models (ETA, dispatcher routing) are stored as bare ONNX files
in S3 under names like `eta_v2_FINAL.onnx` with no registry, no dataset versioning, and no
record of which code, data, or environment produced any given file. In two incidents over the
past quarter, on-call engineers needed to retrain or rollback a model under pressure and could
not: in both cases the training notebooks had been modified after the run, and the exact
dataset partition could not be recovered from S3 object timestamps alone — timestamps were
unreliable due to multi-part upload clock skew and post-hoc file moves between prefixes.
The CTO has directed the ML team to build a registry and fix reproducibility before the team
grows past four engineers.

---

## Decision

We adopt a four-layer reproducibility strategy enforced by CI. Every production-bound model
must satisfy all four layers. There is no bypass path for hotfixes or "quick" retrains.

### Layer 1 — Environment

Training runs inside a Docker image built from `docker/Dockerfile.train`. The base image is
pinned by SHA-256 digest in the `FROM` statement:

```dockerfile
FROM python:3.11.9-slim@sha256:a3f2b1c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2
```

All Python dependencies are managed by **pip-tools**: `requirements.in` lists unpinned
top-level packages; CI runs `pip-compile --generate-hashes` to produce `requirements.lock`
with exact versions and SHA-256 content hashes for every package in the full closure. No
floating specifiers (`>=`, `~=`, `^`) are permitted in `requirements.lock` — this is enforced
by a `grep -E '[~^>]=|>=[0-9]' requirements.lock && exit 1` check in `.github/workflows/train.yml`.
The full Docker image digest is logged as MLflow parameter `training_docker_image_digest` at
run start, so the exact compute environment — Python version, glibc, BLAS, ONNX Runtime — can
be reconstructed from the registry entry alone via `docker pull <image>@sha256:<digest>`.

### Layer 2 — Data

All training datasets are versioned with **DVC 3.x** using an S3 remote
(`s3://northstar-dvc-store`, S3 Versioning enabled, Object Lock in Governance mode with
90-day retention). The training pipeline is declared as a `dvc.yaml` pipeline file committed
to Git; the CI job runs `dvc repro` from the committed state. DVC computes a SHA-256 content
hash of every input Parquet file and records it in `dvc.lock`. The `dataset_hash` logged to
MLflow is the SHA-256 of `dvc.lock` at training time, computed by:

```bash
sha256sum dvc.lock | awk '{print "sha256:"$1}'
```

This content-addresses the exact file set, not S3 paths or modification timestamps. Label data
(actual delivery times, courier accept/reject outcomes) is extracted from Snowflake into S3
Parquet nightly by `jobs/label_refresh.py`; DVC tracks the Parquet manifest file. No training
run may start without a committed, pushed `dvc.lock`; `ci/preflight.sh` runs `dvc status` and
exits 1 if the working tree has uncommitted DVC changes.

### Layer 3 — Code

All training runs execute in **GitHub Actions** CI (`.github/workflows/train.yml`). A
pre-flight step runs:

```bash
git diff --stat HEAD
[ -z "$(git status --porcelain)" ] || (echo "Dirty working tree. Commit all changes before training." && exit 1)
```

This eliminates "just a small local tweak" runs from ever reaching the registry. MLflow
auto-logs `git_sha = $(git rev-parse HEAD)` at run start. All training logic lives in `src/`
under version control. **Jupyter notebooks are forbidden in the training execution path** —
enforced by:

```bash
grep -r "import ipykernel" src/ && exit 1
grep -r "from IPython" src/ && exit 1
```

When a model version is registered, its MLflow entry includes the GitHub Actions run URL as
tag `ci_run_url`, so any model can be traced back to the exact log output that produced it.
Notebooks remain permitted for exploration in `notebooks/` but must never be imported by or
called from `src/`.

### Layer 4 — Randomness

`src/utils/seeds.py` exports a single function:

```python
def set_global_seeds(seed: int) -> None:
    random.seed(seed)
    numpy.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    os.environ["PYTHONHASHSEED"] = str(seed)
```

This function is called as the **first statement in `src/train.py:main()`**, before any data
loading, model instantiation, or library import that involves randomness. The seed defaults to
`42`, is configurable via `--seed` CLI argument, and is logged as MLflow parameter
`global_seed`. Train/val/test splits use **hash-based partitioning on the entity key**:

```python
# ETA model — partitioned on order_id
int(hashlib.sha256(str(order_id).encode()).hexdigest(), 16) % 100
# 0-79 → train, 80-89 → val, 90-99 → test
```

This split is invariant to row insertion order in Snowflake. Appending 6 months of new
deliveries to the warehouse never changes the split assignment of any existing order, which
means the frozen holdout sets (defined by their `order_id` hashes) remain stable as the
training distribution grows.

---

## Alternatives Rejected

- **S3 object timestamps for dataset versioning.** Timestamps are not content-addressed: two
  writes to the same key at different times have different timestamps but may have different
  content, and multi-part upload clock skew means the "upload timestamp" does not reliably
  reflect when the file was finalized. There is no way to reconstruct the complete set of files
  present at a given training time from S3 `ListObjects` alone — listing order is
  non-deterministic, and files may be renamed, overwritten, or moved after training. This is
  exactly the failure mode that caused both incidents described in the Context.

- **`pip freeze > requirements.txt` without Docker.** Even a fully-pinned `requirements.txt`
  does not capture the host's BLAS/LAPACK/MKL library version, CUDA toolkit version, or glibc
  minor version — all of which affect floating-point results in ONNX training and inference.
  We verified this experimentally: running the ETA training script under the same
  `requirements.txt` on Ubuntu 22.04 vs 24.04 produced models with a holdout MAE delta of
  0.31 minutes — enough to flip a gate pass into a gate failure. Docker image pinning by
  SHA-256 digest eliminates this class of variance entirely.

- **Permitting local training runs and notebook-originated models.** Both previous incidents
  involved hotfix changes applied in Jupyter notebooks outside the Git working tree, with the
  stated intent to "clean up and commit later." In both cases the committed version differed
  from the actual training run (different hyperparameter values in one case; a different
  preprocessing step that was "simplified" for clarity in another). Restricting all
  production-bound training to CI eliminates this failure mode. The cost is real — a
  researcher cannot push a model from a laptop in under 5 minutes — and we explicitly accept
  it in exchange for a complete, unambiguous audit trail.

---

## Consequences

1. **All training runs go through CI.** A typical ETA model training run takes approximately
   18 minutes end-to-end in CI (5 min Docker layer cache hit + 3 min DVC data pull from S3
   + 10 min training). The team must maintain a warmed GitHub Actions self-hosted runner with
   a Docker layer cache; if the runner is cold, the Docker build alone takes 12 minutes and
   the total can exceed 30 minutes. SRE must provision and maintain at least one warm runner
   as part of the infrastructure charter for this project.

2. **`s3://northstar-dvc-store` is critical-path infrastructure.** A corrupted or
   inaccessible DVC remote blocks all new training runs — there is no fallback dataset path.
   The bucket must have S3 Versioning enabled, Object Lock in Governance mode (90-day
   retention minimum), and IAM access policies equivalent to production data. SRE must add it
   to the infrastructure runbook and disaster-recovery plan alongside the MLflow tracking
   server and the `northstar-eval-sets` frozen holdout bucket.

3. **Feature schema changes require coordinated, explicit releases.** Any change to Feast
   feature view definitions (new features, renamed fields, changed aggregation windows)
   requires: bumping `feature_schema_version` in `feast/feature_store.yaml`, re-running
   `dvc repro` to regenerate the training dataset under the new schema, and re-evaluating
   both models against their frozen holdout sets before any production promotion can proceed.
   Implicit schema evolution that "works by coincidence" in training will surface as a gate
   failure when the holdout set was generated under the old schema — which is the intended
   behavior. Schema changes that would invalidate the frozen holdout sets require a new ADR.

---

## Revisit If

- The ML team grows beyond 8 engineers **or** adopts distributed training across more than 4
  GPUs (Ray Train / Horovod): at that scale, per-worker seed management, deterministic
  distributed data loading, and artifact sizes will exceed what DVC + single-node MLflow
  handle gracefully. Evaluate **Weights & Biases Artifacts** for dataset versioning (native
  distributed support, built-in lineage graph) and **Ray's fault-tolerant checkpointing**
  for reproducible randomness across workers. Also revisit if a compliance audit requires
  cryptographic proof of data provenance beyond what SHA-256 content-addressing provides
  (e.g., SLSA Level 3 or SOC 2 Type II data lineage requirements).
