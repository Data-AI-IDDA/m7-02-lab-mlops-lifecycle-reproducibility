# ETA Model — MLOps Lifecycle

```mermaid
flowchart TD
    %% ── DATA LAYER ──────────────────────────────────────────────────
    RAW["📦 Raw Telemetry\n(S3: raw/events/YYYY-MM-DD/)"]
    FEAT["🗄️ Feature Store Snapshot\ndataset_hash: sha256\npartition: ISO-8601 week"]

    %% ── EXPERIMENTATION ─────────────────────────────────────────────
    EXP["🔬 Experiment Run\nMLflow run_id\ngit_sha + params YAML"]

    %% ── TRAINING ────────────────────────────────────────────────────
    TRAIN["⚙️ Training Job\nKubeflow Pipeline run_id\ndocker_image_digest"]
    CKPT["💾 Model Checkpoint\nS3: runs/{run_id}/model.onnx\nrun_id + dataset_hash logged"]

    %% ── EVALUATION ──────────────────────────────────────────────────
    EVAL["📊 Evaluation Harness\nFrozen eval set: eval_set_hash\nSlice metrics per city"]
    EVAL_REPORT["📄 Eval Report\neval_results_{run_id}.json\nmacro-MAE, P95 latency, per-city MAE"]

    %% ── REGISTRY STAGES ─────────────────────────────────────────────
    STAGING["🟡 Registry: STAGING\nmodel URI: models/eta/{version}\nartifacts: eval_report, lineage manifest"]
    PROD["🟢 Registry: PRODUCTION\nmodel URI: models/eta/{version}\ncanary_run_id, approver, timestamp"]
    ARCH["🔴 Registry: ARCHIVED\nmodel URI: models/eta/{version}\narchival_reason logged"]

    %% ── DEPLOYMENT ──────────────────────────────────────────────────
    CANARY["🚀 Canary Deployment\n10 % traffic slice\ndeployed_version + shadow_version"]
    FULLPROD["✅ Full Production\n100 % traffic\ndeployed_version tag"]

    %% ── MONITORING ──────────────────────────────────────────────────
    MON["📡 Monitoring\nP95 latency, MAE on actuals\nPSI feature drift score"]
    DRIFT["⚠️ Drift / Degradation Signal\ndrift_report_{date}.json\nPSI > 0.2 OR MAE Δ > 10 %"]

    %% ── FLOWS ───────────────────────────────────────────────────────

    RAW -->|"ETL job → dataset_hash\n🤖 automatic"| FEAT
    FEAT -->|"dataset URI passed to run config\n🤖 automatic"| EXP
    EXP -->|"run_id + git_sha + dataset_hash\n🤖 automatic (git hook)"| TRAIN
    TRAIN -->|"model.onnx + lineage manifest\n🤖 automatic"| CKPT
    CKPT -->|"model URI + eval_set_hash\n🤖 automatic (CI trigger)"| EVAL
    EVAL -->|"eval_results_{run_id}.json\n🤖 automatic"| EVAL_REPORT

    EVAL_REPORT -->|"Gate: macro-MAE ≤ 4.2 min\nP95 latency ≤ 150 ms\nper-city MAE ≤ 6.0 min bottom-3\n🤖 automatic if all pass"| STAGING

    STAGING -->|"Gate: slice metrics + canary approval\n👤 ML Lead approves promotion"| PROD
    STAGING -->|"Superseded by newer staging version\n🤖 automatic"| ARCH

    PROD -->|"Canary: 10 % traffic, 30 min\n🤖 automatic rollout"| CANARY
    CANARY -->|"Gate: P95 latency ≤ 150 ms on live traffic\nerror rate Δ < 0.5 %\n👤 SRE + ML Lead sign-off"| FULLPROD
    CANARY -->|"Rollback: gate failed\n🤖 automatic rollback → previous PROD"| PROD

    FULLPROD -->|"live traffic → actuals log\n🤖 continuous"| MON
    MON -->|"drift_report_{date}.json\n🤖 nightly batch"| DRIFT

    DRIFT -->|"PSI > 0.2 OR MAE degrades ≥ 10 %\n→ triggers retraining pipeline\n🤖 automatic webhook"| FEAT

    PROD -->|"New version promoted to PROD\n→ old PROD moves to ARCHIVED\n🤖 automatic"| ARCH

    %% ── STYLES ──────────────────────────────────────────────────────
    classDef data       fill:#1e3a5f,color:#cce,stroke:#4488cc
    classDef compute    fill:#1e3a2f,color:#cec,stroke:#44cc88
    classDef artifact   fill:#3a1e1e,color:#ecc,stroke:#cc8844
    classDef staging    fill:#5a4a00,color:#ffe,stroke:#ccaa00
    classDef production fill:#0a4a0a,color:#efe,stroke:#00cc44
    classDef archived   fill:#3a0a0a,color:#fee,stroke:#cc2222
    classDef monitoring fill:#1a1a4a,color:#ccf,stroke:#6666cc

    class RAW,FEAT data
    class EXP,TRAIN compute
    class CKPT,EVAL_REPORT artifact
    class EVAL compute
    class STAGING staging
    class PROD,CANARY,FULLPROD production
    class ARCH archived
    class MON,DRIFT monitoring
```

## Legend

| Symbol | Meaning |
|--------|---------|
| 🤖 automatic | Triggered by CI/CD or scheduler; no human required |
| 👤 manual approval | Requires explicit sign-off in the registry UI / PR comment |

## Artifact Glossary

| Artifact | Format | Carries |
|----------|--------|---------|
| `dataset_hash` | SHA-256 of Parquet manifest | Exact data identity |
| `run_id` | MLflow UUID | Links params, metrics, git_sha |
| `eval_results_{run_id}.json` | JSON | All gate metrics + timestamps |
| `model URI` | `models/eta/{semver}` | Points to ONNX in S3 |
| `lineage manifest` | YAML | git_sha, dataset_hash, docker_image_digest, env_hash |
| `deployed_version` | semver tag | What's live in prod |
| `drift_report_{date}.json` | JSON | PSI per feature, MAE delta |
| `canary_run_id` | UUID | Links canary metrics back to registry version |
