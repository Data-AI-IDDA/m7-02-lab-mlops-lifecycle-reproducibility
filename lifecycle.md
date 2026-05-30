# ETA Model Lifecycle Diagram

```mermaid
flowchart TD
    A[(Raw Data\nS3 bucket)]
    B[Data Validation\n& Versioning - DVC]
    C[(Versioned Dataset\ndataset_hash SHA-256)]
    D[Experimentation\nMLflow Tracking]
    E[(Experiment Runs\nrun_id params metrics git_sha)]
    F[Training Pipeline\nCI / Docker ECR image digest]
    G[(Trained Artifact\nmodel.onnx + lineage JSON)]
    H[Evaluation\nFrozen eval set SHA-256 locked]
    I{Metric Gates\nPassed?}
    J[(STAGING\nmodel_uri v-staging)]
    K[Canary Rollout\n10 pct traffic 48 h window]
    L{Canary OK?\n+ Human Approval}
    M[(PRODUCTION\nmodel_uri v-production)]
    N[Rejected\nback to experiment]
    O[Online Monitoring\nlatency drift accuracy]
    P[(Monitoring Signals\ndrift_score p95_latency accuracy_delta)]
    Q[(ARCHIVED\nmodel_uri v-archived 90-day grace)]

    A -->|dataset_hash| B --> C --> D --> E --> F --> G --> H --> I
    I -->|AUTO - all gates pass| J
    I -->|FAIL| N --> D
    J --> K --> L
    L -->|MANUAL - ML Lead + SRE| M
    L -->|rollback signal| J
    M -->|deployed_version| O --> P
    P -->|AUTO - drift > 0.15 OR accuracy drop > 5 pct| A
    P -->|AUTO - new version promoted| Q

    style J fill:#f0a500,color:#000
    style M fill:#2ecc71,color:#fff
    style Q fill:#95a5a6,color:#fff
    style N fill:#e74c3c,color:#fff
```

## Artifact Glossary

| Artifact | Format | Owner |
|---|---|---|
| `dataset_hash` | SHA-256 of frozen training split | Data Engineer |
| `eval_dataset_hash` | SHA-256 of frozen eval split (S3 Object Lock) | Data Engineer |
| `run_id` | MLflow UUID | ML Engineer |
| `git_sha` | Exact HEAD commit hash | ML Engineer |
| `model_uri` | s3://northstar-models/eta/v{N}/model.onnx | ML Platform |
| `base_image_digest` | Docker ECR image sha256 | ML Platform |
| `deployed_version` | Semantic version vMAJOR.MINOR | SRE |
| `drift_score` | PSI or KS stat on feature distributions | Monitoring |
| `accuracy_delta` | Delta RMSE vs. production baseline 24 h | Monitoring |
