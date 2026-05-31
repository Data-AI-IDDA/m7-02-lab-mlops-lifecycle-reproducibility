# ETA Model — End-to-End ML Lifecycle

> Scope: ETA arrival-time prediction model. The dispatcher-routing model follows the
> same lifecycle; its model-specific gate values are in `model-registry.yaml`.

```mermaid
flowchart TD
    classDef registry fill:#1e3a5f,color:#fff,stroke:#0d2137
    classDef alert    fill:#7a1a1a,color:#fff,stroke:#500f0f

    subgraph DATA["① Data Preparation"]
        DW[("Data Warehouse\nSnowflake · Feast feature store")]
        DS["Dataset Snapshot\ndataset_hash: sha256:7f3a…d891\nschema_version: v4"]
    end

    subgraph DEV["② Model Development"]
        EXP["MLflow Experiment\nrun_id: abc1234ef5\ngit_sha: d3b07384"]
        TRAIN["Training Pipeline\nMetaflow ETA_Train DAG\nartifact: eta_abc1234ef5.onnx"]
        EVAL["Offline Evaluation\neval_report_abc1234ef5.json\nMAE · P95_err · city slices"]
    end

    subgraph REG["③ Model Registry  (MLflow Tracking Server)"]
        STG["STAGING\nmodels:/eta/candidate\nstage: Staging"]:::registry
        CANARY["Canary Gate\n5% live traffic · 48 hr window\ncanary_report_v42.json"]
        PROD["PRODUCTION\nmodels:/eta/v42\ndeployed_version: v42"]:::registry
        ARCH["ARCHIVED\nmodels:/eta/v{N-k}\nretained: last 10 versions"]:::registry
    end

    subgraph OPS["④ Operations & Monitoring"]
        SRV["Serving Layer\nONNX Runtime · ~200 RPS\nprediction_log_2025-01-15.parquet"]
        MON["Monitoring\nGrafana · Evidently AI\ndrift_report_2025-01-15.json"]
        DRIFT["Drift Detector\ndrift_signal.json\nPSI · MAE degradation"]:::alert
    end

    DW    -->|"feature_snapshot_id · schema_version:v4 — AUTO: hourly Feast job"| DS
    DS    -->|"dataset_hash: sha256:7f3a… — AUTO: CI on new snapshot"| EXP
    EXP   -->|"run_id · hyperparams.json — MANUAL: engineer launches run"| TRAIN
    TRAIN -->|"s3://northstar-models/eta_abc1234ef5.onnx · run_id: abc1234ef5"| EVAL
    EVAL  -->|"eval_report_abc1234ef5.json passes all gates — AUTO: CI promotes"| STG
    STG   -->|"models:/eta/staging — MANUAL: ML lead approves canary"| CANARY
    CANARY-->|"canary_report_v42.json passes gates — MANUAL: ML lead + on-call"| PROD
    PROD  -->|"deployed_version:v42 · model_uri: models:/eta/production"| SRV
    PROD  -->|"superseded_version:v41 tag — AUTO: on new Production stamp"| ARCH
    SRV   -->|"prediction_log_2025-01-15.parquet · feature vectors + raw predictions"| MON
    MON   -->|"drift_report_2025-01-15.json · PSI per feature · MAE on actuals"| DRIFT
    DRIFT -.->|"drift_signal.json — AUTO if PSI > 0.20 or MAE +15% over 7-day window"| DW
```

---

## Transition Reference

| # | From → To | Artifact on Arrow | Mode | Who / What |
|---|-----------|-------------------|------|------------|
| 1 | Data Warehouse → Dataset Snapshot | `feature_snapshot_id`, `schema_version: v4` | **AUTO** | Hourly Feast snapshot job writes Parquet to S3; DVC detects new hash |
| 2 | Dataset Snapshot → MLflow Experiment | `dataset_hash: sha256:7f3a…d891` | **AUTO** | CI pipeline triggered by new `dvc.lock` commit |
| 3 | MLflow Experiment → Training Pipeline | `run_id`, `hyperparams.json` | **MANUAL** | Engineer runs `metaflow run ETA_Train.py` in CI |
| 4 | Training Pipeline → Offline Evaluation | `eta_abc1234ef5.onnx` (S3 URI) | AUTO | Metaflow step completes; artifact uploaded to `s3://northstar-models/` |
| 5 | Offline Evaluation → **STAGING** | `eval_report_abc1234ef5.json` | **AUTO** | `ci/gate_check.py` passes all staging gates; MLflow `MlflowClient.transition_model_version_stage` called |
| 6 | **STAGING** → Canary Gate | `models:/eta/staging` (MLflow URI) | **MANUAL** | ML lead approves canary in Slack `#model-releases`; ops engineer flips LaunchDarkly flag |
| 7 | Canary Gate → **PRODUCTION** | `canary_report_v42.json` | **MANUAL** | ML lead + on-call engineer both sign off after reviewing canary report |
| 8 | **PRODUCTION** → Serving Layer | `deployed_version: v42`, `models:/eta/production` | AUTO | Deployment CI job downloads model URI and hot-reloads ONNX Runtime |
| 9 | **PRODUCTION** → **ARCHIVED** | `superseded_version: v41` tag | **AUTO** | Registry CI transitions previous production version to Archived stage |
| 10 | Serving Layer → Monitoring | `prediction_log_{date}.parquet` | AUTO | Streaming write at ~200 RPS; feature vectors + raw ETA outputs |
| 11 | Monitoring → Drift Detector | `drift_report_{date}.json` | AUTO | Nightly Evidently AI batch job (`monitoring/run_drift_check.py`) |
| 12 | Drift Detector → Data Warehouse | `drift_signal.json` | **AUTO→MANUAL** | PSI > 0.20 triggers new Metaflow pipeline automatically; MAE +15% opens JIRA for engineer review |

---

## Monitoring Loopback — What Signal Feeds What?

```
Serving Layer
  │  prediction_log_{date}.parquet
  │  (input feature vectors, raw ETA output, served_at timestamp)
  ▼
Snowflake: join predictions ← actual delivery timestamps
           (label latency: ~12 hr after prediction time)
  │
  ▼
Evidently AI — nightly batch job: monitoring/run_drift_check.py
  ├── Input drift:   PSI per feature vs training-distribution baseline
  │                  (baseline frozen at last Production promotion)
  ├── Output drift:  KL-divergence on ETA prediction distribution
  └── Label metric:  MAE on matched actuals vs 7-day rolling Production baseline
  │
  ▼
drift_report_{date}.json   ←── written to S3 and rendered in Grafana
  │
  ▼
Drift Detector (ci/drift_gate.py)
  ├── PSI > 0.20 on ANY top-10 feature by SHAP importance
  │     └── AUTO: GitHub Actions workflow dispatch triggers new Metaflow run
  │              with a freshly-snapshotted dataset_hash
  └── MAE degrades ≥ 15% over trailing 7-day window
        └── AUTO: opens JIRA ticket (MLOPS project) + posts to Slack #ml-monitoring
             └── MANUAL: on-call engineer decides whether to retrain or investigate
```

**What the loopback feeds:** The `drift_signal.json` is consumed by the hourly Feast snapshot job, which flags the next snapshot as a `retrain_trigger` snapshot. This causes the CI pipeline (transition 2) to kick off with a fresh `dataset_hash` that incorporates the distribution that caused the drift — closing the loop at box ①.
