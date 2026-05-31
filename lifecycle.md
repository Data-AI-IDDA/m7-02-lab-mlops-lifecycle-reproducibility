# ETA Model — MLOps Lifecycle

```mermaid
flowchart TD
    RAW["🗄️ Raw Data\n(S3 / data lake)"]
    SNAP["📦 Versioned Dataset Snapshot\nartifact: dataset_hash (SHA-256)\nstored in: feature store + DVC"]
    EXP["🔬 Experimentation\n(MLflow tracking server)"]
    RUN["📋 Training Run\nartifact: run_id, params.yaml,\nmetrics.json, requirements.txt,\ngit_sha"]
    EVAL["✅ Evaluation\nartifact: eval_report.json\n(hold-out set, frozen)"]
    STAGING["🟡 Registry — STAGING\nartifact: model_uri\ne.g. models:/eta/staging"]
    PROD["🟢 Registry — PRODUCTION\nartifact: model_uri\ne.g. models:/eta/1"]
    ARCH["🔴 Registry — ARCHIVED\nartifact: model_uri\ne.g. models:/eta/archived"]
    SHADOW["👻 Shadow Deployment\nartifact: shadow_traffic_report.json"]
    CANARY["🐤 Canary Deployment (10% traffic)\nartifact: canary_metrics.json\ndeployed_version tag"]
    FULLPROD["🚀 Full Production\n~200 RPS online inference\nartifact: deployed_version tag"]
    MONITOR["📊 Production Monitoring\nartifact: drift_signal.json\n(PSI, p95 latency, prediction dist)"]

    %% Data preparation
    RAW -->|"scheduled snapshot + hash\n[automatic]"| SNAP
    SNAP -->|"dataset_hash registered\n[automatic]"| EXP

    %% Experimentation → Training
    EXP -->|"experiment branch, HPO runs\n[automatic]"| RUN

    %% Training → Evaluation
    RUN -->|"run_id + model artifact\n[automatic]"| EVAL

    %% Evaluation → Staging
    EVAL -->|"eval_report.json passes gates\n[automatic if metrics ≥ threshold]"| STAGING

    %% Staging → Production path
    STAGING -->|"shadow traffic comparison\n[automatic]"| SHADOW
    SHADOW -->|"shadow report reviewed\n[manual: ML Engineer approval]"| CANARY
    CANARY -->|"canary metrics reviewed\n[manual: ML Lead + SRE approval]"| PROD

    %% Production → Full deployment
    PROD -->|"deployed_version tag set\n[automatic rollout via CI/CD]"| FULLPROD

    %% Archival paths
    PROD -->|"superseded by newer version\n[automatic after N+2 versions]"| ARCH
    STAGING -->|"failed shadow or canary\n[automatic rejection]"| ARCH

    %% Monitoring loopback — the core feedback cycle
    FULLPROD -->|"live predictions logged\n[continuous, automatic]"| MONITOR
    MONITOR -->|"drift_signal: PSI > 0.2\nor p95 latency > 150ms\n[automatic alert → triggers retraining]"| RAW

    %% Annotations
    style STAGING fill:#ffe066,stroke:#b8860b,color:#000
    style PROD fill:#90ee90,stroke:#228b22,color:#000
    style ARCH fill:#ffb3b3,stroke:#cc0000,color:#000
    style MONITOR fill:#cce0ff,stroke:#0066cc,color:#000
```

## Transition Legend

| Arrow | Trigger | Who |
|---|---|---|
| Raw → Snapshot | Nightly cron / pipeline trigger | Automatic |
| Snapshot → Experimentation | dataset_hash registered in DVC | Automatic |
| Run → Evaluation | Training job completes | Automatic |
| Evaluation → Staging | All eval gates pass | Automatic |
| Staging → Shadow | Model registered in staging | Automatic |
| Shadow → Canary | Shadow report approved | ML Engineer (manual) |
| Canary → Production | Canary metrics approved | ML Lead + SRE (manual) |
| Production → Full rollout | Registry tag set | Automatic (CI/CD) |
| Monitoring → Retrain | Drift signal exceeds threshold | Automatic alert → human decides to trigger |
| Production → Archived | N+2 versions shipped | Automatic |
| Staging reject → Archived | Shadow/canary failure | Automatic |

## Artifact Glossary

| Artifact | Format | Owner |
|---|---|---|
| `dataset_hash` | SHA-256 hex string | DVC + feature store |
| `run_id` | UUID (MLflow) | MLflow tracking server |
| `params.yaml` | YAML | MLflow artifact store |
| `metrics.json` | JSON | MLflow artifact store |
| `git_sha` | 40-char hex | Git / GitHub |
| `eval_report.json` | JSON (metrics per slice) | CI evaluation job |
| `model_uri` | `models:/eta/<stage>` | MLflow Model Registry |
| `shadow_traffic_report.json` | JSON | Monitoring service |
| `canary_metrics.json` | JSON | Monitoring service |
| `deployed_version` | Semver tag | Kubernetes deployment |
| `drift_signal.json` | JSON (PSI, latency, dist) | Evidently / custom monitor |
