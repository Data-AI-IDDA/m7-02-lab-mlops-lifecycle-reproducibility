# ADR 0001: Reproducibility strategy for NorthStar models

## Context
The current Machine Learning workflow at NorthStar Logistics lacks any formal tracking or reproducibility mechanisms. Models are saved manually to AWS S3 without recording the code state, the exact training dataset, or the environment configurations.

## Decision
To achieve absolute reproducibility across all deployments, we will strictly pin and version the following four layers:

1. **Environment Layer:** We will use **Docker** for containerization. Every training run will use a base image pinned to a specific SHA256 digest. Python packages will be strictly locked using **Poetry** (`poetry.lock`).
2. **Data Layer:** We will implement **DVC (Data Version Control)**. Every dataset snapshot will be tracked via a `.dvc` file containing a unique content hash, ensuring Git commits point to the exact data version.
3. **Code Layer:** No model will be accepted into the registry unless it is built from a clean Git commit. The **Git Commit SHA** will be automatically injected into the model registry metadata.
4. **Randomness Layer:** All pseudo-random number generators (NumPy, Scikit-Learn) must be initialized with a strictly defined configuration seed (`RANDOM_SEED = 42`).

## Alternatives rejected
* **No dataset versioning, relying on S3 timestamps:** Rejected because logistics data is mutable and backfilled data can alter previous snapshots.
* **Using requirements.txt with loose versions:** Rejected because sub-dependencies can update silently and break the training pipeline.

## Consequences
* **Operational Overhead:** Every experiment requires a DVC commit and pushing artifacts to S3.
* **Rigid Pipelines:** Local, uncommitted code changes cannot be used in formal training; code must be committed to get a SHA.

## Revisit if
* We transition to ultra-large scale deep learning where individual DVC hashing becomes cost-prohibitive compared to Delta Lake time-travel.