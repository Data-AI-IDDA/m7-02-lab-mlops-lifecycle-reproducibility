# ADR 0001: Reproducibility Strategy for NorthStar Models

**Status:** Accepted  
**Date:** 2025-06  
**Deciders:** ML Lead, Ops Lead, ML Platform Team  
**Affected models:** `eta`, `dispatcher-routing`

---

## Context

The ML team currently stores trained models as S3 objects with informal names
(`eta_v2_FINAL.onnx`). There is no dataset versioning, no pinned training
environment, no experiment tracking, and no convention for fixing random seeds.
When a model degrades in production, the team cannot identify which data,
code version, or environment produced it — making debugging and retraining from
a known-good state impossible. Regulatory pressure from logistics customers
requires that any model affecting delivery SLAs be auditable on demand.

---

## Decision

We adopt a four-layer reproducibility strategy. Every model version registered
in MLflow must satisfy all four layers before staging entry is allowed.

### Layer 1 — Environment

**Tool: Docker with pinned base image digest.**

The training image is defined in `docker/train.Dockerfile`. The `FROM` line
pins the base image by digest, not tag:

```dockerfile
FROM python:3.11-slim@sha256:a3f9c2d1e8b70541...
```

All Python dependencies are locked via `pip-compile` (pip-tools) into a
checked-in `requirements.lock` file. This file is the single source of truth;
the Dockerfile runs `pip install --no-deps -r requirements.lock` with no
version resolution at build time. The Docker image SHA (`docker_image_sha`)
is logged as an MLflow tag by the training job entrypoint and stored as a
required lineage field in the registry.

**Why this is sufficient at our scale:** We run 8–10 training jobs per month.
A full conda environment spec or Nix derivation would cost more to maintain
than it saves. Docker digest pinning + pip-compile gives us bitwise
reproducibility of the Python environment with minimal overhead.

### Layer 2 — Data

**Tool: DVC (Data Version Control) backed by S3.**

The feature engineering pipeline is defined as a `dvc.yaml` DAG. Every
training run pulls a dataset snapshot by its DVC content hash. The hash
(`dataset_hash`, SHA-256 of the Parquet snapshot) is logged as an MLflow
parameter at the start of training. The frozen evaluation dataset is
**never re-sampled**; its hash (`eval_dataset_hash`) is hardcoded in the
CI eval job configuration file (`ci/eval_config.yaml`) and reviewed on
every PR that touches evaluation logic.

Raw data in `s3://northstar-data/raw/` is append-only; historical data is
never mutated. DVC `.dvc` pointer files are committed to Git alongside
training code, so every Git commit references an exact data state.

### Layer 3 — Code

**Tool: Git (GitHub) with enforced main-branch commits.**

The `git_sha` (full 40-character commit hash) is logged as an MLflow tag
and required as a lineage field. The promotion script calls the GitHub API
to verify the SHA belongs to a commit on `main` before allowing staging
entry — preventing staging of models trained on feature branches or
uncommitted local changes.

MLflow `mlflow_run_id` provides a second pointer into the experiment
tracking server, where the full training configuration YAML (hyperparams,
feature list, model architecture) is stored as an artifact alongside the
model. Together, `git_sha` + `mlflow_run_id` let any engineer check out
the exact code and configuration that produced any registered model version.

### Layer 4 — Randomness

**Tool: Explicit seed logging via MLflow params.**

Every training script accepts a `--seed` CLI argument (default: `42`).
The seed is applied to:
- `numpy.random.seed(seed)`
- `torch.manual_seed(seed)` (if applicable)
- `torch.cuda.manual_seed_all(seed)` (if GPU training)
- `sklearn` estimator `random_state=seed`
- Python `random.seed(seed)`

The seed value is logged as an MLflow parameter (`random_seed`) and stored
as a required lineage field. For retraining runs, the seed is deliberately
varied (incremented by 1) and the variance across 3 seeds is reported in the
eval report to confirm the model is not seed-sensitive.

**Note:** Full determinism on GPU hardware is not guaranteed due to
non-deterministic CUDA kernels. We do not claim bitwise GPU reproducibility;
we claim that results are stable within the evaluation gate thresholds across
seeds, which is the operationally meaningful guarantee.

---

## Alternatives Rejected

- **Rely on S3 `LastModified` timestamps for dataset versioning.**  
  S3 timestamps are mutable (object replacement does not change the key path)
  and do not survive bucket replication or manual copies. A `LastModified`
  pointer cannot prove what data was in the file at training time. Rejected
  in favour of DVC content hashes, which are immutable by construction.

- **Use conda `environment.yml` instead of Docker + pip-compile.**  
  Conda environment files without pinned build strings do not reproduce the
  same binary packages across platforms. `environment.yml` with `name: base`
  is routinely broken by solver updates. Docker with a pinned base digest and
  a locked requirements file gives stronger guarantees with less maintenance
  cost for a team of four. Rejected.

- **No experiment tracking — log params in a README or spreadsheet.**  
  Manual documentation diverges from actual runs within one sprint. There is
  no mechanism to link a deployed ONNX file to the spreadsheet row that claims
  to describe it. MLflow is already available in our cloud account and costs
  nothing to operate at our run volume. Rejected.

---

## Consequences

- **Every training job must be run inside the pinned Docker image.** Local
  ad-hoc training with a personal conda environment is no longer a valid path
  to a registered model. Engineers who want to experiment locally may do so,
  but the model cannot be registered without going through CI.

- **The DVC remote (S3) becomes a critical dependency.** If `s3://northstar-dvc-cache`
  is unavailable, training jobs cannot pull datasets. We must include this
  bucket in the infrastructure DR plan and ensure it has versioning and
  cross-region replication enabled.

- **Lineage validation adds ~2 minutes to the promotion pipeline.** The
  GitHub API call, hash verification, and schema compatibility check run
  sequentially before staging entry. This is acceptable given the 2-week
  retraining cadence; it would need to be parallelised if cadence drops
  below 48 hours.

---

## Revisit If

- The team moves to continuous retraining (daily or faster), at which point
  DVC snapshot-per-run becomes expensive in S3 storage costs and the lineage
  validation latency becomes a bottleneck — warranting migration to a
  purpose-built feature store (e.g. Feast or Tecton) with built-in versioning
  and lazy materialisation.

- A customer or regulator requires **bitwise reproducibility on GPU hardware**,
  which would force us to pin CUDA toolkit versions, enable
  `torch.use_deterministic_algorithms(True)`, and accept the associated
  training throughput penalty (~15–30% slower on our current workload).
