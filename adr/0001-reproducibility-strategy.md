# ADR 0001: Reproducibility strategy for NorthStar models

## Context

NorthStar Logistics currently stores trained models in S3 using inconsistent names such as `eta_v2_FINAL.onnx`. There is no registry, no dataset versioning, and no reproducible training standard across the ML team.

## Decision

The team will enforce reproducibility across four layers: environment, data, code, and randomness.

### Environment

All training and evaluation jobs will run inside versioned Docker containers. Container images will be built through CI and referenced using immutable image digests rather than floating tags like `latest`. Python dependencies will be pinned using `requirements.txt` with exact versions.

### Data

Training datasets will be versioned using DVC (Data Version Control) backed by S3 storage. Every training run must record:

* dataset hash
* feature schema version
* data extraction timestamp

Frozen evaluation datasets will be stored separately to ensure benchmark consistency across retraining cycles.

### Code

All experiments must originate from Git-tracked commits in the main repository. Each run will log:

* git SHA
* training parameters
* feature pipeline version

Experiment tracking will use MLflow so runs can be linked directly to model artifacts and deployment history.

### Randomness

All training pipelines must explicitly set deterministic random seeds for:

* Python
* NumPy
* ML frameworks

Training runs must log the seed value as metadata inside MLflow and the model registry.

## Alternatives rejected

* Store models directly in S3 without lineage

  * Rejected because models cannot be reliably traced to training data or code.

* Use floating Docker tags like `latest`

  * Rejected because environments become impossible to reproduce consistently.

* Depend only on experiment naming conventions

  * Rejected because manual conventions fail under team growth and repeated retraining.

## Consequences

* Training runs become fully traceable and reproducible.
* CI/CD complexity increases because container builds and dataset versioning are required.
* Engineers must follow stricter experiment logging standards before promotion to production.

## Revisit if

NorthStar expands into regulated markets requiring formal model governance, audit trails, or cryptographic artifact signing.
