# Lifecycle — ETA Model (NorthStar Logistics)

End-to-end flow from raw data to production serving and back. Online inference, ~200 RPS, retrained every 2 weeks. Every arrow carries a **named artifact**; transitions are marked **[auto]** or **[approval]**.

```mermaid
flowchart TB
    subgraph data[DATA]
        RAW[(Delivery events<br/>data lake)]
        DVC[Versioned dataset<br/>DVC pointer]
    end

    subgraph experiment[EXPERIMENTATION]
        EXP[Notebook / sweep<br/>MLflow experiment]
    end

    subgraph train[TRAINING]
        RUN[Training run<br/>MLflow run]
    end

    subgraph eval[EVALUATION]
        EVAL[Eval harness<br/>frozen eval set]
    end

    subgraph registry[MODEL REGISTRY — northstar-models]
        STG[Staging]
        PROD[Production]
        ARCH[Archived]
    end

    subgraph serve[DEPLOYMENT]
        CANARY[Canary 5%]
        SERVE[ETA serving<br/>online, ~200 RPS]
    end

    subgraph monitor[MONITORING]
        MON[Monitoring<br/>latency, drift, MAE]
    end

    RAW -->|"raw event stream"| DVC
    DVC -->|"dataset_hash = sha256(...)"| EXP
    EXP -->|"chosen config + dataset_hash"| RUN
    RUN -->|"run_id, model artifact, metrics"| EVAL
    EVAL -->|"[auto] register if gates pass<br/>model_uri = models:/eta/N"| STG
    STG -->|"[approval] ML lead + on-call SRE<br/>promote model_uri"| CANARY
    CANARY -->|"[approval] canary healthy 24h<br/>deployed_version"| PROD
    PROD -->|"deploy deployed_version"| SERVE
    SERVE -->|"predictions + features<br/>logged with model_version"| MON

    %% monitoring loopback
    MON -->|"drift_signal (PSI > 0.2)<br/>or MAE breach -> trigger retrain"| RUN
    MON -->|"ground-truth join: actual arrival times<br/>relabels dataset"| RAW
    PROD -.->|"[auto] superseded by newer Production"| ARCH

    %% rollback
    MON -.->|"[auto] SLA / error-rate breach<br/>rollback to prior deployed_version"| PROD
```

## Named artifacts (the contracts on each arrow)

| Stage transition | Artifact carried |
|---|---|
| Lake → Dataset | `dataset_hash` (sha256 of the DVC-tracked snapshot) |
| Experiment → Training | chosen hyperparameter config + `dataset_hash` |
| Training → Evaluation | `run_id` (MLflow), model artifact, training metrics |
| Evaluation → Staging | `model_uri = models:/eta/<version>` |
| Staging → Canary → Production | `deployed_version` (registry version int) |
| Serving → Monitoring | live predictions + feature values tagged with `model_version` |
| Monitoring → Data/Training | `drift_signal` (PSI, MAE-on-labeled), ground-truth actuals |

## Automatic vs. approval

- **[auto]** — registration into **Staging** when eval gates pass; archival of a model superseded by a newer Production version; rollback to the prior `deployed_version` on an SLA/error-rate breach; retrain trigger on drift.
- **[approval]** — promotion **Staging → Canary** (ML lead + on-call SRE) and **Canary → Production** (requires a healthy 24 h canary). Humans own anything that changes what users see.

## Monitoring loopback

1. Serving logs every prediction with its `model_version` and the input features.
2. As real arrival times land, Monitoring **joins ground truth** to compute live MAE and writes relabeled rows back to the lake.
3. Feature drift (Population Stability Index > 0.2) **or** a live-MAE breach against the production baseline emits a `drift_signal` that triggers a new training run — closing the loop without a human in the path until the promotion gate.
