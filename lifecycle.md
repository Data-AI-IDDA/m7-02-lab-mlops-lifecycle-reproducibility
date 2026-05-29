# ETA Model Lifecycle

```mermaid
flowchart LR

A[Raw Delivery Data] -->|daily ingestion| B[Feature Dataset]

B -->|dataset_hash + schema_version| C[Experiment Tracking]

C -->|run_id + git_sha + params| D[Training Pipeline]

D -->|model_artifact_uri| E[Evaluation Pipeline]

E -->|metrics_report.json| F[Registry - Staging]

subgraph Registry
F
G[Registry - Production]
H[Registry - Archived]
end

F -->|automatic promotion if gates pass| G

G -->|manual approval by ML Lead + Platform Engineer| I[Deployment Pipeline]

I -->|deployed_version + endpoint_uri| J[Online Inference Service]

J -->|latency metrics + prediction logs| K[Monitoring]

K -->|drift_signal + SLA violations| L[Retraining Trigger]

L -->|new training request| B

G -->|deprecated model versions| H
```
