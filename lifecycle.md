# ETA Model Lifecycle

```mermaid
flowchart LR
  subgraph data_flow [Data & experimentation]
    A[Raw delivery logs
(dataset snapshot hash: 8d4b2f)] -->|ETL job `etl-2024-06-01`
output: `dataset://northstar/eta-training@hash=9c3b1d`| B[Training dataset snapshot]
    B -->|Experiment record created
experiment_id: `exp-eta-20240601`
features: route, weather, courier_status| C[Experiment metadata]
  end

  subgraph train_eval [Training & evaluation]
    C -->|Training run id: `run-eta-20240601-1`
model_uri: `s3://northstar-models/eta/eta-20240601-1.onnx`| D[Trained model artifact]
    D -->|Evaluation report uri:
`artifact://eval/eta/eta-20240601-1.json`| E[Evaluation artifact]
  end

  subgraph registry [Model registry]
    F[Staging stage]
    G[Production stage]
    K[Archived stage]
  end

  subgraph deploy [Deployment & monitoring]
    H[Deployed version
`eta-v20240601-1`]
    I[Online inference service]
    J[Monitoring alerting]
  end

  B -->|automatic validation: dataset completeness, schema checks| C
  C -->|training config uri: `config://eta/2024-06-01.yaml`
training_inputs recorded| D
  D -->|automatic evaluation gate:
- p95 ≤ 150 ms on frozen validation set
- MAE ≤ 2.3 min overall
- per-region MAE ≤ 3.0 on bottom 3 cities| E
  E -->|automatic promotion trigger
model candidate ready for staging| F
  F -->|manual approval required
approvers: ML Engineer, SRE| G
  G -->|manual deployment approval
canary rollout and business sign-off| H
  H -->|online inference object
model uri + deployed version| I
  I -->|monitoring signals:
- latency p95
- prediction distribution drift
- SLA error rate| J
  J -->|automatic drift signal or manual review| B
  F -->|auto archive after 90 days or upgrade| K
  G -->|auto archive after 180 days or replaced by new prod version| K

  E -->|registry entry created
model_uri + evaluation_report_uri + lineage metadata| F
  H -->|deployed version recorded
deployed_version: `eta-v20240601-1`| G
  J -->|drift signal sent to data quality job
signal: feature KS > 0.05, latency spike, SLA breach| B
```