# ETA Model — MLOps Lifecycle

```mermaid
flowchart TD

    %% ── Data Layer ──────────────────────────────────────────
    RAW[(Raw GPS & delivery logs)]
    FE[Feature engineering]
    DS[(Dataset snapshot\ndataset_hash: sha256)]

    RAW -->|daily ingestion| FE
    FE -->|versioned parquet| DS

    %% ── Experimentation ─────────────────────────────────────
    EXP[Experiment tracking\nMLflow run_id]

    DS -->|"dataset_hash + split config"| EXP

    %% ── Training ────────────────────────────────────────────
    TR[Training job\ngit_sha + run_id]

    EXP -->|"best config (auto)"| TR

    %% ── Evaluation ───────────────────────────────────────────
    EVAL[Evaluation\nmetrics.json]

    TR -->|"model.onnx + run_id"| EVAL

    %% ── Registry Stages ─────────────────────────────────────
    STG[["STAGING\neta:v3.2.1-rc"]]
    PROD[["PRODUCTION\neta:v3.2.1"]]
    ARCH[["ARCHIVED\neta:v3.1.x"]]

    EVAL -->|"auto: MAE ≤ 4 min, RMSE ≤ 6 min\nper-city MAE ≤ 6 min (bottom 3)"| STG
    STG -->|"manual approval:\nML Lead + QA Engineer\ncanary 5% traffic OK"| PROD
    PROD -->|"auto: new PROD version\nor >90 days inactive"| ARCH

    %% ── Deployment ───────────────────────────────────────────
    DEP[Deployment\ndeployed_version: v3.2.1\n~200 RPS, p95 ≤ 150 ms]

    PROD -->|"auto: CI/CD pipeline\nmodel URI → container"| DEP

    %% ── Monitoring ───────────────────────────────────────────
    MON[Monitoring\ndrift_signal + latency_alert]
    RETRAIN{Drift or\nperformance\ndegradation?}

    DEP -->|live predictions| MON
    MON -->|"PSI > 0.2 or MAE +15%\nor p95 > 150 ms"| RETRAIN

    %% ── Loopback ─────────────────────────────────────────────
    RETRAIN -->|"YES — auto trigger\nretraining pipeline"| DS
    RETRAIN -->|"NO — continue\nscheduled 2-week cycle"| MON

    %% ── Styling ──────────────────────────────────────────────
    classDef registry fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,font-weight:bold
    classDef auto     fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef manual   fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef store    fill:#f3f4f6,stroke:#6b7280,color:#111827

    class STG,PROD,ARCH registry
    class RAW,DS store
```

## Artifact glossary

| Artifact | Format | Produced by |
|---|---|---|
| `dataset_hash` | sha256 of parquet snapshot | Feature engineering |
| `run_id` | MLflow UUID | Experiment tracking |
| `model.onnx` | ONNX binary | Training job |
| `metrics.json` | MAE, RMSE, per-city breakdown | Evaluation |
| `model URI` | `eta:v{major}.{minor}.{patch}` | Registry (staging) |
| `deployed_version` | semver tag pinned in CD config | Deployment |
| `drift_signal` | PSI score + MAE delta + p95 latency | Monitoring |

## Transition legend

| Symbol | Meaning |
|---|---|
| 🟢 Green border | Automatic transition |
| 🟡 Yellow border | Requires manual approval |
| 🔵 Blue border | Registry stage |
```