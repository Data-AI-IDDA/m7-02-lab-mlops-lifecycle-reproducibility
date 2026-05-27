# ADR 0001: Reproducibility Strategy for NorthStar Models

## Context

NorthStar Logistics currently stores model files in S3 with names such as `eta_v2_FINAL.onnx`, without a real model registry or promotion process. There is also no consistent dataset versioning, so it is difficult to know which data, code, environment, and random seed produced a production model.

## Decision

For the **environment** layer, every training and evaluation run will execute inside a Docker image pinned by image digest, not only by tag. Python dependencies will be locked with a `requirements.lock` file, and the Docker image digest will be recorded in MLflow for every run. This prevents two engineers from training the same model with slightly different package versions.

For the **data** layer, training and evaluation datasets will be stored as immutable Parquet snapshots in S3. Each snapshot will have a `dataset_hash`, a `feature_schema_version`, and a `split_manifest_uri` that records exactly which rows were used for training, validation, and evaluation. The team will not train directly from mutable production tables because those tables can change after the run finishes.

For the **code** layer, every training run will record the exact `git_sha`, `config_uri`, and `training_run_id` in MLflow Tracking. Model artifacts will be stored under a structured S3 path such as `s3://northstar-model-artifacts/{model_name}/{run_id}/model.onnx`. The model registry entry must include the model URI, metrics report URI, dataset hash, and git SHA before the model can be promoted to staging.

For the **randomness** layer, every training job must set and log a `random_seed` and `split_seed`. Data splitting, sampling, and model initialization must use these recorded seeds. If a framework supports deterministic execution settings, those settings must be enabled for evaluation and documented in the run metadata.

## Alternatives rejected

- **Continue using S3 filenames like `eta_v2_FINAL.onnx`:** Rejected because file names do not explain which dataset, code commit, environment, or metrics produced the model.
- **Rely on S3 timestamps for dataset versioning:** Rejected because timestamps are not enough to reproduce a dataset exactly, especially when source tables are updated or backfilled.
- **Track experiments only in spreadsheets:** Rejected because spreadsheets are easy to forget, hard to enforce, and not connected directly to model artifacts, metrics, or registry promotion gates.

## Consequences

- Every model version will have enough metadata to trace it back to the exact code, data snapshot, environment, and random seeds that produced it.
- Engineers must spend extra time maintaining Docker images, lockfiles, dataset snapshots, and MLflow metadata, but this reduces production risk and makes rollbacks safer.
- Storage usage will increase because immutable datasets and model artifacts are retained, but the registry can enforce retention limits such as keeping the latest 10 versions per model.

## Revisit if

- Revisit this decision if NorthStar becomes subject to stricter audit or compliance requirements, or if the number of models grows enough that the team needs a dedicated feature store and automated lineage platform instead of lightweight S3, Docker, and MLflow conventions.