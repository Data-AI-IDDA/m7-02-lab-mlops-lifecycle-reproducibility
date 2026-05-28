# ETA Model — MLOps Lifecycle Diagram

```mermaid
flowchart TD
    %% ────────────────────────────────────────────
    %% DATA LAYER
    %% ────────────────────────────────────────────
    A([📦 Raw Data\nS3: northstar-data/raw/])
    B([🔀 Feature Store Snapshot\nArtifact: dataset_hash = sha256\nFormat: Parquet + metadata.json])

    A -->|"DVC pipeline pull\n→ dataset_hash: abc123f"| B

    %% ────────────────────────────────────────────
    %% EXPERIMENTATION
    %% ────────────────────────────────────────────
    C([🧪 Experiment Runs\nMLflow Run ID: run_id\nLogged: params, metrics, artifacts])

    B -->|"dataset_hash attached to run\n[AUTOMATIC]"| C

    %% ────────────────────────────────────────────
    %% TRAINING
    %% ────────────────────────────────────────────
    D([🏋️ Training Job\nArtifact: model.onnx\ngit_sha + run_id + dataset_hash\nDocker image SHA pinned])

    C -->|"Best run selected\n→ training config YAML\n[MANUAL: ML Engineer]"| D

    %% ────────────────────────────────────────────
    %% EVALUATION
    %% ────────────────────────────────────────────
    E([📊 Evaluation Report\nArtifact: eval_report.json\nFrozen eval set hash: eval_abc456\nMetrics: MAE, RMSE, per-city p95])

    D -->|"model.onnx + frozen eval dataset\n[AUTOMATIC via CI]"| E

    %% ────────────────────────────────────────────
    %% GATE CHECK
    %% ────────────────────────────────────────────
    GATE{{"🔒 Evaluation Gate\nMAE ≤ 4.5 min?\nPer-city p95 ≤ 9 min?\nNo data drift flag?"}}

    E -->|"eval_report.json\n[AUTOMATIC check]"| GATE

    GATE -->|"❌ FAIL → back to experiments"| C
    GATE -->|"✅ PASS → push to registry"| F

    %% ────────────────────────────────────────────
    %% REGISTRY STAGES
    %% ────────────────────────────────────────────
    F(["🗂️ REGISTRY: STAGING\nModel URI: models:/eta/staging\nVersion tag: v{N}\nLineage: git_sha, dataset_hash,\nrun_id, docker_image_sha, eval_hash"])

    G(["🚀 REGISTRY: PRODUCTION\nModel URI: models:/eta/production\nVersion tag: v{N} → alias: prod\nCanary weight: 10% → 100%"])

    H(["🗄️ REGISTRY: ARCHIVED\nModel URI: models:/eta/archived\nRetention: last 10 versions\nReason tag: superseded | rollback"])

    F -->|"Canary 10% rollout\np95 latency ≤ 150ms?\nError rate ≤ 0.1%?\n[MANUAL: ML Lead + Ops Lead]"| G

    G -->|"New prod version promoted\nOR manual deprecation\n[AUTOMATIC after new prod]"| H

    %% ────────────────────────────────────────────
    %% DEPLOYMENT
    %% ────────────────────────────────────────────
    I([⚙️ Serving Layer\nKubernetes Deployment\nImage: model-server:{docker_sha}\nEnv: MODEL_URI=models:/eta/production])

    G -->|"CD pipeline reads prod alias\nRolling deploy\n[AUTOMATIC via ArgoCD]"| I

    %% ────────────────────────────────────────────
    %% MONITORING
    %% ────────────────────────────────────────────
    J([📡 Online Monitoring\nArtifact: drift_report_{date}.json\nSignals: PSI score, MAE on actuals,\np95 latency, error rate])

    K{{"⚠️ Alert Threshold\nPSI > 0.2?\nMAE degraded > 15%?\nLatency p95 > 150ms?"}}

    I -->|"Prediction logs → BigQuery\n[AUTOMATIC, real-time]"| J
    J -->|"Nightly batch evaluation\n[AUTOMATIC]"| K

    K -->|"✅ Healthy → continue serving"| I
    K -->|"🔁 Drift detected\n→ trigger retraining\ndrift_signal: {feature, PSI_score}"| B

    %% ────────────────────────────────────────────
    %% ROLLBACK PATH
    %% ────────────────────────────────────────────
    ROLLBACK([🔄 Rollback\nRe-alias prod → prev version\nModel URI: models:/eta/v{N-1}])

    K -->|"🚨 Critical failure\n[MANUAL: On-call Eng]"| ROLLBACK
    ROLLBACK --> I

    %% ────────────────────────────────────────────
    %% STYLES
    %% ────────────────────────────────────────────
    style F fill:#f0c040,stroke:#b8860b,color:#000
    style G fill:#4caf50,stroke:#2e7d32,color:#fff
    style H fill:#9e9e9e,stroke:#616161,color:#fff
    style GATE fill:#ff7043,stroke:#bf360c,color:#fff
    style K fill:#ff7043,stroke:#bf360c,color:#fff
    style ROLLBACK fill:#e91e63,stroke:#880e4f,color:#fff
```

## Legend

| Symbol | Meaning |
|--------|---------|
| 🔒 | Gate check — blocks promotion if fails |
| `[AUTOMATIC]` | CI/CD pipeline triggers without human approval |
| `[MANUAL: Role]` | Named human must approve before transition |
| `Model URI` | MLflow model registry path used by all consumers |
| `dataset_hash` | SHA-256 of the versioned DVC dataset snapshot |
| `git_sha` | Commit hash of training code at time of run |
| `docker_image_sha` | Pinned base image digest for environment reproducibility |
| `eval_hash` | Hash of the frozen held-out evaluation dataset |
| `PSI` | Population Stability Index — feature distribution drift metric |

## Artifact Glossary

| Artifact | Where stored | Who produces |
|----------|-------------|--------------|
| `dataset_hash` | DVC remote (S3) | Data pipeline (Airflow) |
| `run_id` | MLflow tracking server | Training job |
| `eval_report.json` | MLflow artifacts | CI evaluation job |
| `model.onnx` | MLflow model store | Training job |
| `Model URI` | MLflow registry | Registry promotion script |
| `drift_report_{date}.json` | S3 monitoring bucket | Nightly monitoring job |
| `drift_signal` | PagerDuty + Slack alert | Monitoring job |
