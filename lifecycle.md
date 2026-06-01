# ETA Model MLOps Lifecycle Diagram

```mermaid
flowchart TD
    A([Raw Delivery Data\nSource Systems]) -->|"raw_snapshot_YYYYMMDD.parquet\n(automatic ingestion)"| B[Data Validation\n& Feature Engineering]

    B -->|"dataset_hash: sha256-abc123\nfeature_store_version: v42\n(automatic)"| C[(Versioned Dataset\nfeature_store:eta:v42)]

    C -->|"dataset_hash + config.yaml\n(automatic trigger)"| D[Experimentation\nMLflow Tracking Server]

    D -->|"run_id: mlflow://eta/run/7f3a\ngit_sha: a1b2c3d\nhyperparams logged\n(engineer initiates)"| E[Training Job\nSageMaker / Spark]

    E -->|"model artifact: s3://northstar-models/eta/run_id=7f3a/model.onnx\ntraining_metrics.json\n(automatic)"| F[Automated Evaluation\nFrozen Eval Set]

    F -->|"eval_report.json:\nMAE, p95 latency, per-city breakdown\n(automatic)"| G{Gates Passed?}

    G -->|"NO: gate_failure_reason logged\nrun archived\n(automatic)"| Z([Rejected Run\nMLflow: FAILED])

    G -->|"YES: model_uri + eval_report\n(automatic promotion)"| H

    subgraph REGISTRY ["Model Registry — northstar-models"]
        direction TB
        H[Staging\nmodel_uri: models:/eta/Staging\nversion: 23]
        I[Production\nmodel_uri: models:/eta/Production\nversion: 22]
        J[Archived\nmodel_uri: models:/eta/Archived\nversions: 1–21]

        H -->|"canary_report.json + ML Lead approval\n(MANUAL — ML Lead + Ops Lead sign off)"| I
        I -->|"superseded by newer Production version\n(automatic archival after 30 days)"| J
    end

    H -->|"canary: 5% traffic slice\ndeployment_id: deploy-eta-23\n(automatic canary deploy)"| K[Canary Deployment\nKubernetes — 5% traffic]

    K -->|"canary_metrics.json:\np95 latency, error rate, MAE on live traffic\n(automatic monitoring)"| L[Canary Evaluation\n24-hour window]

    L -->|"canary_report.json\n(ML Lead reviews)"| H

    I -->|"full rollout\ndeployment_id: deploy-eta-22-prod\n(automatic after approval)"| M[Production Deployment\nKubernetes — 100% traffic\n~200 RPS]

    M -->|"live_metrics_stream:\np95 latency ms, MAE, error_rate\n(automatic, continuous)"| N[Monitoring\nPrometheus + Grafana\nEvidentlyAI Drift Detection]

    N -->|"drift_signal.json:\nPSI > 0.2 on feature distributions\nMAE degradation > 10%\n(automatic alert)"| O{Drift or\nDegradation?}

    O -->|"NO: metrics nominal\n(continuous loop)"| N
    O -->|"YES: retraining_trigger.json\n(automatic ticket creation)"| A

    style REGISTRY fill:#e8f4f8,stroke:#2196F3,stroke-width:2px
    style H fill:#fff9c4,stroke:#f9a825,stroke-width:2px
    style I fill:#c8e6c9,stroke:#388e3c,stroke-width:2px
    style J fill:#f5f5f5,stroke:#9e9e9e,stroke-width:2px
    style G fill:#fce4ec,stroke:#c62828,stroke-width:1px
    style O fill:#fce4ec,stroke:#c62828,stroke-width:1px
    style Z fill:#f5f5f5,stroke:#9e9e9e,stroke-width:1px
```

## Artifact Reference Table

| Arrow / Transition | Artifact Name | Automatic or Manual |
|---|---|---|
| Raw Data → Validation | `raw_snapshot_YYYYMMDD.parquet` | Automatic (scheduled ingestion) |
| Validation → Dataset | `dataset_hash: sha256-abc123`, `feature_store_version: v42` | Automatic |
| Dataset → Experimentation | `config.yaml` + `dataset_hash` | Automatic trigger on new dataset version |
| Experimentation → Training | `run_id: mlflow://eta/run/7f3a`, `git_sha`, hyperparameters | Engineer initiates experiment |
| Training → Evaluation | `model.onnx` at `s3://northstar-models/eta/run_id=7f3a/model.onnx`, `training_metrics.json` | Automatic |
| Evaluation → Staging | `eval_report.json` (MAE, latency, per-city F1) | Automatic if gates pass |
| Staging → Canary Deploy | `deployment_id: deploy-eta-23`, 5% traffic slice | Automatic |
| Canary → Canary Evaluation | `canary_metrics.json` (p95 latency, error rate, MAE on live traffic) | Automatic (24-hour window) |
| Staging → Production | `canary_report.json` + manual sign-off | **MANUAL** — ML Lead + Ops Lead |
| Production → Archived | superseded version after 30 days | Automatic |
| Production → Monitoring | `live_metrics_stream` (p95 latency, MAE, error rate) | Automatic, continuous |
| Monitoring → Retraining | `drift_signal.json` (PSI > 0.2, MAE degradation > 10%) | Automatic alert, triggers retraining cycle |

## Registry Stages

- **Staging**: Model passed automated evaluation gates. Deployed to canary (5% traffic). Awaiting human review of canary metrics before promotion.
- **Production**: Approved by ML Lead and Ops Lead. Serving 100% of live traffic (~200 RPS).
- **Archived**: Superseded by a newer Production version. Retained for rollback and audit. Automatically archived after 30 days in Production when a newer version takes over.

## Monitoring Loopback

The monitoring system (Prometheus + Grafana + EvidentlyAI) continuously measures:
- **p95 inference latency** against the 150 ms SLA
- **MAE on live predictions** vs. ground truth arrival times (collected post-delivery)
- **Feature distribution drift** using Population Stability Index (PSI) on key input features (distance, time-of-day, region)

When PSI > 0.2 on any top-3 feature, or MAE degrades more than 10% relative to the Production baseline, a `drift_signal.json` artifact is automatically generated and a retraining ticket is created. This feeds back into the **Raw Data** stage, starting a new training cycle with the most recent data snapshot.
