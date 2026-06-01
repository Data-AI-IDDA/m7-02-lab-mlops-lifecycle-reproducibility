# ETA model lifecycle

ETA inference: ~200 RPS, p95 150 ms, retrain every 2 weeks. Each arrow is the artifact that moves between steps.

```mermaid
flowchart TD
    subgraph ingest["Data"]
        DL[("Raw delivery events\n(S3)")]
        DS["Frozen training snapshot\n(DVC)"]
    end

    EXP["Experiments\n(MLflow)"]
    TRN["Training job\n(Docker image digest)"]
    EVL["Holdout eval"]

    subgraph registry["Model Registry"]
        STG["Staging"]
        PRD["Production"]
        ARC["Archived"]
    end

    DEP["Inference pods\n(K8s)"]
    MON["Online monitors"]

    DL -->|"dataset hash"| DS
    DS -->|"dataset hash"| EXP
    EXP -->|"run ID"| TRN
    TRN -->|"model URI"| EVL
    EVL -->|"evaluation report"| STG
    STG -.->|"model URI"| PRD
    PRD -->|"deployed version"| DEP
    DEP -->|"prediction logs"| MON
    MON -->|"drift signal"| DS
    PRD -->|"model URI"| ARC
```

Solid arrow = automatic. Dotted arrow = production promotion gate (needs approval).

## Transitions

| Step | Artifact | What fires it | Auto? |
|---|---|---|---|
| Raw → snapshot | dataset hash | DVC push; md5 written to manifest | yes |
| Snapshot → experiment | dataset hash | MLflow run param `dataset_hash` set | yes |
| Experiment → train | run ID | CI picks up the MLflow run | yes |
| Train → eval | model URI | ONNX at `s3://…/{run_id}/model.onnx` | yes |
| Eval → Staging | evaluation report | MAE ≤ 8.5 min; `feature_schema_version` matches ONNX inputs | yes |
| Staging → Production | model URI | **production promotion gate** passes; ML Tech Lead + SRE approve | **no** |
| Production → deploy | deployed version | **canary rollout** 5% / 30 min; p95 ≤ 150 ms, 5xx < 0.1% | yes |
| Deploy → monitors | prediction logs | Inference writes request/response JSON | yes |
| Monitors → snapshot | drift signal | PSI > 0.15 on `distance_km` or live MAE + 1.0 min vs holdout (24 h) | yes |
| Production → Archived | model URI | Replaced in prod for ≥ 14 days | yes |

**Rollback:** if the canary rollout fails any latency or error gate, traffic reverts to the previous production `model URI` — no registry promotion, Staging candidate stays in Staging.
