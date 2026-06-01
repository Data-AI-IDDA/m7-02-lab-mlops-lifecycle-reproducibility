# ADR 0001: Reproducibility strategy for NorthStar models

## Context
Currently, NorthStar Logistics has no model registry, leading to models being stored directly in S3 with names like `eta_v2_FINAL.onnx`. There is no dataset versioning or environment pinning, which makes reproducing training runs and auditing model ancestry impossible.

## Decision
We will establish a reproducibility framework across four distinct layers using the following tools and conventions:
- **Environment**: We will build and version Docker container images using Python 3.10-slim, managing packages and locking exact transitive dependencies with Poetry (`poetry.lock`). Every training job will run within this Docker image, which is tagged by its registry digest in AWS ECR.
- **Data**: We will track datasets using DVC (Data Version Control) with AWS S3 as the remote cache storage backend. Each training run will read from a checked-in `.dvc` file that maps to a specific, immutable dataset hash representing the exact Parquet partition used.
- **Code**: We will require all training code to be executed from a clean Git working directory. The execution pipeline will automatically log the Git Commit SHA to our MLflow server, and the model artifact metadata will have this Git SHA embedded.
- **Randomness**: We will configure a centralized seed setting utility at the beginning of all training scripts. The utility will lock the seeds for standard libraries (`random.seed(x)`, `np.random.seed(x)`) and framework-specific seeds (e.g., `scikit-learn` estimators will have their `random_state` set through a single parameter defined in a Hydra configuration file).

## Alternatives rejected
- **No dataset versioning, relying on S3 timestamps**: Rejected because S3 objects are mutable and can be accidentally deleted, overwritten, or modified, which breaks reproducibility of past training data splits.
- **Using requirements.txt with loose version bounds**: Rejected because it does not lock sub-dependencies, which can change silently on subsequent installations, and it ignores system-level packages that can alter model performance (e.g., dynamic link libraries).
- **Allowing training runs from dirty Git workspaces**: Rejected because any local modifications not pushed to the repository would prevent reproducing the model's exact codebase.

## Consequences
- Every team member must run data ingestion pipelines that write to DVC and push to S3, introducing a data-tracking step to the daily workflow.
- Training scripts must import the team's standard seed initialization helper, and any code lacking this check will fail unit testing.
- Training run execution scripts will block automatically if local modifications exist in Git.

## Revisit if
We will revisit this strategy if training data scales to a level (e.g., petabyte scale or multi-billion row stream ingestions) where tracking files via DVC becomes a bottleneck, forcing us to move to a lakehouse architecture like Delta Lake or Apache Iceberg with time-travel queries.
