# ADR 0001: Reproducibility strategy for NorthStar models

## Context

Models live in S3 as `eta_v2_FINAL.onnx` with no registry, no dataset hash, and no pinned training image. We cannot tie a production `model URI` back to the code, data, or container that built it.

## Decision

We log seven fields on every MLflow run and block Staging promotion if any are missing. Production still goes through the manual **production promotion gate**; reproducibility is about being able to replay a run, not skipping review.

**Environment.** Training runs in a CI-built Docker image. We store the **Docker image digest** (`ghcr.io/northstar/ml-train@sha256:…`) in MLflow params and registry lineage — never `:latest`. Eval uses the same digest.

**Data.** Training snapshots are DVC-tracked under `s3://northstar-ml-datasets/{model}/`. Each run logs a **dataset hash** (DVC md5). Retrains pull by hash, not by "whatever is in the folder today."

**Code.** One repo (`northstar-ml-train`). Every run logs `git_sha` (40 chars). Prod-bound runs also get a semver tag at merge (e.g. `eta-train-v1.4.0`). CI rejects dirty checkouts.

**Randomness.** We pass a fixed `random_seed` into split, init, and sampling steps and log it on the run. Replay jobs reuse seed + Docker image digest + dataset hash + git_sha. If replay MAE drifts > ±0.2 min (ETA) or macro-F1 > ±0.005 (dispatch), CI fails.

**Registry.** MLflow Tracking holds metrics and artifacts per **run ID**. MLflow Model Registry tracks Staging / Production / Archived aliases. **`feature_schema_version`** (semver) must match the ONNX input schema before Staging. **`model URI`** format: `s3://northstar-ml-artifacts/{model}/{run_id}/model.onnx`.

**Deploy.** New prod versions ship via **canary rollout** (see `model-registry.yaml`). On failure, **rollback** swaps the deployment back to the last good production **model URI** without touching registry stage.

## Alternatives rejected

- **S3 folder names and `_FINAL` suffixes** — no link to dataset hash or run ID; we already lost track once.
- **requirements.txt on a shared VM** — libc and CUDA differ; two engineers, two results.
- **Feast/Tecton on day one** — four engineers, batch features only; DVC + **feature_schema_version** is enough for now.

## Consequences

- No Staging entry without full lineage; replay is a CI job, not a guess.
- Every dataset change means a new DVC snapshot and dataset hash.
- Failed canary rollout triggers rollback, not a half-promoted prod model.

## Revisit if

- Features move to real-time streams (need point-in-time joins), or audit wants sub-hour lineage we cannot get from batch snapshots.
