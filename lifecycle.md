# ETA Model — MLOps Lifecycle

```mermaid
flowchart TD
    A["Raw Data Sources\ngps_events · delivery_history · traffic_feeds"]
    B["Feature Engineering\nlag features · distance matrix · time-of-day buckets"]
    C[("Frozen Eval Set\neta_eval_frozen_v1.parquet\nDVC sha256:f3a7 — written once, never updated")]
    D["MLflow Experiment\ngit_sha · dataset_hash · hyperparams logged as params"]
    E["Training Run\nproduces model.onnx + model_signature.json"]
    F["Automated Evaluation\nMAE · MAPE · P95 error vs frozen eval set"]
    M["Discarded Run\nrun_id logged in MLflow only\nnever enters registry"]

    subgraph REG ["Model Registry — northstar-models"]
        G["STAGING\nmodels:/eta/staging/{N}"]
        I["PRODUCTION\nmodels:/eta/production/{N}"]
        L["ARCHIVED\nmodels:/eta/archived/{N}"]
    end

    H["Canary Deployment\n10% traffic split · 24h window"]
    J["Production Serving\n~200 RPS · p95 SLA 150ms"]
    K["Monitoring\nEvidentlyAI: feature drift · live outcome MAE"]

    A -->|"raw_events_{date}.parquet"| B
    B -->|"eta_train_{date}.parquet — DVC sha256:9b2c"| D
    B -->|"eta_eval_frozen_v1.parquet — DVC sha256:f3a7"| C
    C -->|"frozen reference split"| F
    D -->|"run_id: {uuid} · git_sha: a1b2c · dataset_hash: 9b2c"| E
    E -->|"s3://northstar-mlflow/eta/run-{uuid}/model.onnx"| F
    F -->|"AUTO — MAE under 8min, MAPE under 12%, P95 under 20min\neval_report_{uuid}.json"| G
    F -->|"AUTO — thresholds not met"| M
    G -->|"MANUAL — ML engineer approval\ncanary_config_v{N}.yaml"| H
    H -->|"MANUAL — ML lead + platform eng\ncanary_report: p99 under 150ms, error_rate under 0.1%, MAE delta under 5%"| I
    H -->|"AUTO — canary failed"| L
    I -->|"AUTO — superseded on next production promotion"| L
    I -->|"models:/eta/production/{N} · k8s/eta-deployment-v{N}.yaml"| J
    J -->|"predictions + delivery_actuals stream · eta_serving_logs_{date}.jsonl"| K
    K -->|"AUTO TRIGGER — PSI over 0.2 on input features OR live MAE degraded over 15%\ndrift_signal_{date}.json"| A
    K -->|"SLA ALERT — p95 over 150ms\non-call identifies rollback candidate"| L
    L -->|"MANUAL — emergency rollback"| I
```