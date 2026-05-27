# ETA Model MLOps Lifecycle

This diagram shows the end-to-end lifecycle for the NorthStar Logistics ETA model, from data collection to production monitoring and retraining.

```mermaid
flowchart TB
    DataSources["Data Sources<br/>delivery events, route data, courier GPS, traffic/weather"]
    FeaturePipeline["Feature Pipeline<br/>validation + feature generation"]
    DatasetSnapshot["Versioned Dataset Snapshot<br/>immutable training/eval data"]
    ExperimentTracking["Experiment Tracking<br/>MLflow run"]
    Training["Training Pipeline<br/>ETA model training"]
    Evaluation["Evaluation Pipeline<br/>offline metrics + load test"]

    Staging["Registry: Staging<br/>candidate model"]
    Production["Registry: Production<br/>approved model"]
    Archived["Registry: Archived<br/>old or rejected versions"]

    Deployment["Online ETA Inference Service<br/>~200 RPS, p95 <= 150 ms"]
    Monitoring["Monitoring<br/>latency, errors, drift, ETA accuracy"]
    RetrainingTrigger["Retraining Trigger<br/>scheduled or drift-based"]

    DataSources -->|"raw_events_uri + schema_version"| FeaturePipeline
    FeaturePipeline -->|"dataset_hash + feature_schema_version"| DatasetSnapshot
    DatasetSnapshot -->|"dataset_hash + split_manifest_uri"| ExperimentTracking
    ExperimentTracking -->|"run_id + git_sha + config_uri"| Training
    Training -->|"model_uri + run_id + environment_image_digest"| Evaluation

    Evaluation -->|"candidate_version + metrics_report_uri<br/>automatic if offline gates pass"| Staging

    Staging -->|"approval_ticket + canary_plan<br/>manual approval by ML lead + product owner"| Production

    Production -->|"deployed_version + model_uri"| Deployment

    Production -->|"previous_version + retirement_reason<br/>automatic after replacement"| Archived
    Staging -->|"failed_gate_report<br/>automatic if gates fail"| Archived

    Deployment -->|"prediction_logs + deployed_version"| Monitoring
    Monitoring -->|"drift_signal + latency_sla_report + delayed_eta_labels"| RetrainingTrigger
    RetrainingTrigger -->|"retrain_request + trigger_reason"| FeaturePipeline
```

## Transition Rules

- **Feature pipeline to dataset snapshot:** automatic after schema validation passes.
- **Evaluation to Staging:** automatic only if the candidate model passes offline metric gates and load-test checks.
- **Staging to Production:** manual approval is required from the ML lead and product owner after reviewing metrics and the canary plan.
- **Production to Archived:** automatic when a newer model replaces the current version, or manual if rollback/removal is needed.
- **Monitoring back to retraining:** automatic trigger when drift or SLA alerts exceed thresholds, and scheduled trigger every two weeks for the ETA model.