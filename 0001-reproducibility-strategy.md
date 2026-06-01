# ADR 0001: Reproducibility strategy for NorthStar models

## Context
NorthStar Logistics currently stores models as opaque S3 filenames like `eta_v2_FINAL.onnx`, with no registry, no dataset snapshot versioning, and no formal audit of training runs. This means the team cannot reliably recreate a past model or prove that a production model matches its training metadata.

## Decision
We will guarantee reproducibility by pinning the four layers explicitly and recording immutable metadata for every training run.

- Environment: every training and evaluation pipeline will be built from a locked environment definition. We will store a Dockerfile plus a generated `requirements.lock.txt` (via `pip-tools` or `pip freeze` from the build container) and record the base image digest. The registry metadata will include `environment.hash`, `python_version`, and `docker_image_digest` so the exact runtime environment can be rebuilt.

- Data: all training datasets will be versioned by content hash and immutable S3 snapshot path, e.g. `s3://northstar-data/eta-training/v2024-06-01-9c3b1d/`. We will use DVC or LakeFS-style snapshot manifests to create a dataset snapshot artifact and store `dataset_hash` in both model and registry metadata. Production feature snapshots and evaluation holdout snapshots are also pinned with `feature_snapshot_hash`.

- Code: model, feature, and deployment code will be stored in Git and every training/evaluation run will record the exact `git_sha` of the checked-out commit. Configuration files for the run are captured in a `run-config.yaml` artifact, and all infra-as-code changes are tracked in the same repo so a single commit identifies the full codebase.

- Randomness: training and evaluation code will accept explicit RNG seeds for all pseudo-random sources. Each run will log `random_seed`, PRNG algorithm, and any non-deterministic platform details (CPU/GPU type, library versions). If a truly non-deterministic step is required, the metadata will document it so reruns are understood.

## Alternatives rejected

- Relying on S3 filenames and timestamps: rejected because filenames like `eta_v2_FINAL.onnx` do not capture dataset content, code version, or training configuration.
- Using only `requirements.txt` without lockfiles: rejected because transitive dependency upgrades can change behavior and break reruns.
- Tracking experiments informally in Slack or spreadsheets: rejected because it cannot provide the immutable metadata needed for audit and rerun.

## Consequences

- The team must maintain locked environment artifacts and update them through a controlled process.
- Every model promotion requires complete metadata: `git_sha`, `dataset_hash`, `training_run_id`, `model_uri`, and `evaluation_report_uri`.
- Data snapshotting and immutable S3 paths become operational requirements for retraining and audit.

## Revisit if

- The model portfolio grows beyond 20 active production models or compliance requirements force adoption of a full-featured data catalog / model governance platform.
