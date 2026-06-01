# ETA Model — End-to-End MLOps Lifecycle

```mermaid
flowchart TD
    A["🗄️ Raw Data Sources\n(GPS pings, delivery logs,\ntraffic API)"]
    B["📦 Feature Store Snapshot\nArtifact: dataset_hash=sha256:abc123\n(DVC-tracked, S3 versioned)"]
    C["🔬 Experimentation\n(MLflow tracking server)\nArtifact: run_id=mlf-run-7e3a"]
    D["🏋️ Training Job\n(CI-triggered, Dockerfile pinned)\nArtifact: model.onnx + run_id"]
    E["📊 Offline Evaluation\n(Frozen eval set: eval_hash=sha256:def456)\nArtifacts: metrics.json, slices.json"]
    F{"✅ Auto Gate\nP95 latency ≤ 150ms\nMAE ≤ 4.2 min overall\nPer-city MAE ≤ 6.0 min\n(bottom 3 cities)"}
    G["📋 Staging Registry\nURI: models:/eta/staging/42\nArtifact: model_uri, git_sha, dataset_hash"]
    H["🐦 Canary Deployment\n5% live traffic\nArtifact: canary_report_v42.json"]
    I{"👤 Manual Approval Gate\nML Lead + SRE sign off\nCanary MAE drift < 0.5 min\nError rate < 0.1%"]
    J["🚀 Production Registry\nURI: models:/eta/production/42\nArtifact: promoted_version=42"]
    K["⚙️ Online Inference\n~200 RPS, p95 ≤ 150ms\nArtifact: prediction_logs_daily"]
    L["📡 Monitoring\n(Evidently + Prometheus)\nArtifacts: drift_report.json,\nperformance_dashboard"]
    M{"⚠️ Drift / Degradation\nSignal: PSI > 0.2 on\nfeature distributions\nor MAE 7-day avg > 5.5 min"}
    N["🗃️ Archived\nURI: models:/eta/archived/41\n(previous prod version)"]

    A -->|"DVC pull → dataset_hash=sha256:abc123"| B
    B -->|"dataset_hash passed to run config"| C
    C -->|"run_id=mlf-run-7e3a, hyperparams logged"| D
    D -->|"model.onnx + run_id + git_sha"| E
    E -->|"metrics.json evaluated against thresholds"| F
    F -->|"❌ FAIL → back to experimentation\n(automatic)"| C
    F -->|"✅ PASS (automatic)"| G
    G -->|"deploy canary: model_uri + version tag"| H
    H -->|"canary_report_v42.json reviewed"| I
    I -->|"❌ REJECT → back to staging\n(manual)"| G
    I -->|"✅ APPROVE (manual sign-off)"| J
    J -->|"swap live traffic to v42"| K
    K -->|"prediction_logs → ground-truth join\n(actuals arrive T+1hr)"| L
    L -->|"drift_report.json + alert"| M
    M -->|"🟢 Healthy → continue serving"| K
    M -->|"🔴 Degraded → trigger retraining\n(automatic webhook)"| A
    J -->|"previous prod version auto-archived"| N

    style A fill:#e8f4fd,stroke:#2196F3
    style B fill:#e8f4fd,stroke:#2196F3
    style C fill:#fff9e6,stroke:#FF9800
    style D fill:#fff9e6,stroke:#FF9800
    style E fill:#fff9e6,stroke:#FF9800
    style F fill:#fce4ec,stroke:#E91E63
    style G fill:#e8f5e9,stroke:#4CAF50
    style H fill:#e8f5e9,stroke:#4CAF50
    style I fill:#fce4ec,stroke:#E91E63
    style J fill:#e8f5e9,stroke:#4CAF50
    style K fill:#f3e5f5,stroke:#9C27B0
    style L fill:#f3e5f5,stroke:#9C27B0
    style M fill:#fce4ec,stroke:#E91E63
    style N fill:#f5f5f5,stroke:#9E9E9E
```

## Transition Legend

| Transition | Type | Signal / Artifact |
|---|---|---|
| Raw Data → Feature Store | Automatic (nightly cron) | `dataset_hash=sha256:abc123` |
| Feature Store → Experimentation | Manual (engineer triggers) | `run_id`, hyperparams YAML |
| Training → Evaluation | Automatic (CI pipeline) | `model.onnx`, `git_sha`, `run_id` |
| Evaluation → Staging | **Automatic** (gate passes) | `metrics.json`, `slices.json` |
| Evaluation → Experimentation | **Automatic** (gate fails) | failure reason in `metrics.json` |
| Staging → Canary | Automatic (registry webhook) | `model_uri`, `version=42` |
| Canary → Production | **Manual** (ML Lead + SRE) | `canary_report_v42.json` |
| Production → Archived | Automatic (on new promotion) | previous `model_uri` |
| Monitoring → Retraining | **Automatic** (alert webhook) | `drift_report.json`, PSI score |

## Monitoring Loopback Detail

```
prediction_logs_daily
       ↓ join on delivery_id (T+1hr after delivery)
actual_arrival_times
       ↓ Evidently computes
drift_report.json  →  if PSI(feature) > 0.2 OR 7d-avg MAE > 5.5 min
       ↓
GitHub Actions webhook → triggers new training run with fresh dataset_hash
```
