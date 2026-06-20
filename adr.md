# ADR 0001: Reproducibility strategy for NorthStar models

## Context

NorthStar's ML team currently stores models in S3 with ad-hoc names such as `eta_v2_FINAL.onnx`, with no registry, no dataset versioning, and no record of which code commit, data snapshot, or library versions produced a given artifact. This means any model failure or compliance audit is effectively unresolvable — the team cannot reconstruct the exact conditions that produced a model in production.

## Decision

**Environment layer.** All training jobs run inside a Docker image built from a pinned `Dockerfile` committed to the monorepo. The image is tagged with its SHA-256 digest (e.g. `northstar/training:sha256-abc123`) and pushed to ECR before any run begins. `requirements.txt` is locked via `pip-compile` (pip-tools) so every transitive dependency has an exact version. The MLflow run record stores the full image digest as `training_image` — no run is logged without it.

**Data layer.** Raw delivery logs are ingested daily into S3. Each feature-engineering job writes a versioned Parquet snapshot under a date-partitioned prefix and computes a `sha256` hash of the output file, stored as S3 object metadata and logged to MLflow as `dataset_hash`. The frozen evaluation set (2,000 held-out deliveries) is a named, immutable S3 object (`eval/eta-frozen-v1.parquet`) that is never overwritten — a new frozen set gets a new versioned name. Training code reads data by `dataset_hash`, not by date prefix.

**Code layer.** Training is only triggered from CI (GitHub Actions), never from a local machine. The pipeline enforces that the working tree is clean and records `git_sha` (the full 40-character commit hash) as an MLflow tag before the run starts. Model artifacts in the registry are linked back to their `git_sha`, making it possible to `git checkout <sha>` and reproduce the exact training script.

**Randomness layer.** A single integer `random_seed` (default: `42`) is passed explicitly to NumPy (`numpy.random.seed`), Python's `random` module, and the model framework's own seed function (e.g. `torch.manual_seed` / `sklearn` `random_state`). The seed is logged to MLflow and stored in the model registry as a required lineage field. Data shuffling uses the same seed via a seeded `numpy.random.default_rng` instance. GPU non-determinism is disabled by setting `CUBLAS_WORKSPACE_CONFIG=:4096:8` and `torch.use_deterministic_algorithms(True)` in the training image entrypoint.

## Alternatives rejected

- **Rely on S3 object timestamps instead of dataset hashing.** Timestamps are silently overwritten by re-runs, backfills, or infrastructure migrations. Two runs with the same timestamp string can have trained on different data with no way to detect it after the fact.

- **Pin dependencies with `requirements.txt` without `pip-compile`.** An unpinned file like `scikit-learn>=1.2` resolves to whatever version PyPI serves at install time. Six months later a rebuild silently pulls `1.4.2` with changed default hyperparameters. `pip-compile` locks every transitive dependency to an exact version so the environment is byte-for-byte reproducible.

- **Allow training to run from developer laptops.** Local environments have untracked OS-level libraries (BLAS, LAPACK), different CUDA driver versions, and no enforcement of the pinned image. One engineer's "quick re-run" becomes an irreproducible artifact that may end up in production.

## Consequences

- Every engineer must build and push a Docker image before running a training job — a one-time setup cost of ~30 minutes per person, and ~5 minutes of build time per dependency change.
- The team must maintain the frozen evaluation set as an immutable artifact. Adding new evaluation data requires creating a new named version, not overwriting the existing file.
- MLflow becomes a hard dependency of the training pipeline. If MLflow is unavailable, training jobs must fail fast rather than proceed without logging lineage fields.

## Revisit if

If the team grows beyond ~15 engineers or comes under SOC 2 / GDPR audit requirements that demand a full data lineage graph (not just a hash), replace the current SHA-256 convention with a dedicated data versioning tool such as DVC or Delta Lake, which provide row-level provenance and audit trails that a flat hash cannot.