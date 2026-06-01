# ADR 0001: Reproducibility strategy for NorthStar models

## Context
NorthStar Logistics currently lacks any structured model tracking mechanisms. Machine learning models are stored manually in an S3 bucket utilizing chaotic naming conventions like `eta_v2_FINAL.onnx` with no linked dataset versions, environment specifications, or code tracking. This lack of lineage makes debugging production errors impossible and prevents the team from reliably replicating past training runs.

## Decision
We will enforce strict reproducibility requirements across our model pipelines by pinning and locking the following four systemic layers:

1. **Environment Layer:** Every production training run must execute inside an explicitly versioned Docker container base image. Python package dependencies will be pinned using a deterministic `poetry.lock` file built during the image creation.
2. **Data Layer:** We will implement explicit dataset version tracking using light data snapshot manifests. Every training dataset generated out of our S3 logs will have its precise generation timestamp, SQL extraction query, and an absolute SHA256 checksum recorded alongside the model run.
3. **Code Layer:** The training pipeline will automatically extract the execution context's Git SHA block. No model can enter the `staging` phase of the registry unless it was built from a clean, committed master branch with zero local edits.
4. **Randomness Layer:** All stochastic steps within our training notebooks and data splitting routines must explicitly instantiate fixed pseudorandom seeds (`random_state=42`) passed globally down to the underlying runtime engines (NumPy, Scikit-Learn, PyTorch).

## Alternatives rejected

- **Alternative 1: Relying on raw S3 file modification timestamps for data lineage**
  - *Reason for Rejection:* S3 object metadata timestamps are easily altered by file rewrites, bucket migrations, or automated lifecycle storage policies. They fail to represent whether the underlying database content actually shifted between training cycles.
- **Alternative 2: Pinning dependencies loosely via standard `requirements.txt` files**
  - *Reason for Rejection:* Standard text requirements files do not recursively lock sub-dependencies. A fresh installation can quietly pull down updated, breaking sub-libraries, causing silent training behavioral drifts.

## Consequences

- **The Good:**
  - Complete auditable trace for any production bug back to the exact code change and dataset variant that generated it.
  - Zero friction when onboarding new engineers, as development environment configurations are fully isolated via standardized container setups.
  - Consistent model verification runs that evaluate predictably across distinct clusters.
- **The Bad:**
  - Adds a layer of local friction for engineers, who must explicitly commit code and lock down package adjustments before seeing results push past staging.
  - Incremental computational storage costs to permanently preserve frozen training datasets alongside the artifact assets.

## Revisit if
We will reopen this decision if our operational data scale increases to a point where static snapshot data copying becomes too expensive or slow, forcing the team to pivot toward formal Git-for-data tooling layers like DVC or LakeFS.