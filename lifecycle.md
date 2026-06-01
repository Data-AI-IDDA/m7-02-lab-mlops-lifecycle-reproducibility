# Task 1: Lifecycle Diagram

```mermaid
graph TD
    classDef automatic fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#ffffff;
    classDef manual fill:#c62828,stroke:#b71c1c,stroke-width:2px,color:#ffffff;
    classDef registry fill:#1565c0,stroke:#0d47a1,stroke-width:2px,color:#ffffff;
    classDef storage fill:#37474f,stroke:#263238,stroke-width:2px,color:#ffffff;

    Data[("Data Storage<br>(S3 & Feature Store)")]:::storage
    Exp["Experimentation<br>(MLflow Tracking)"]
    Train["Training Pipeline<br>(Prefect / Airflow)"]
    Eval["Offline Evaluation Gate"]
    
    subgraph Registry ["Model Registry"]
        Staging["Staging Stage"]:::registry
        Prod["Production Stage"]:::registry
        Archived["Archived Stage"]:::registry
    end
    
    Deploy["Inference Serving<br>(FastAPI / Triton)"]
    Monitor["Monitoring & Drift Detection<br>(Evidently AI & Prometheus)"]

    %% Flow and Artifacts
    Data -->|Dataset Hash| Exp
    Data -->|Dataset Hash| Train
    
    Exp -.->|Git SHA & Run ID| Train
    Train -->|Run ID & Model Metrics| Eval
    
    Eval -->|Model URI & Eval Metrics Artifact| Staging
    style Eval fill:#e8f5e9,stroke:#2e7d32
    
    Staging -->|Validation Report & Compliance Sign-off| Prod
    style Staging fill:#fff9c4,stroke:#fbc02d
    
    Prod -->|Model URI & Container Tag| Deploy
    style Prod fill:#ffe0b2,stroke:#f57c00
    
    Deploy -->|Prediction Payload Logs| Monitor
    
    Monitor -->|Drift Signal & Performance Alert| Train
    
    Prod -->|Archived Version Reference| Archived

    %% Legend / Annotations for transitions
    linkStyle 4 stroke:#2e7d32,stroke-width:3px;   %% Eval to Staging
    linkStyle 5 stroke:#c62828,stroke-width:3px;   %% Staging to Prod
    linkStyle 6 stroke:#2e7d32,stroke-width:3px;   %% Prod to Deploy
    linkStyle 8 stroke:#2e7d32,stroke-width:3px;   %% Monitor to Train
    linkStyle 9 stroke:#2e7d32,stroke-width:3px;   %% Prod to Archived

    subgraph Legend ["Transition Rules"]
        AutoRule["[Green Arrow] Automatic Transition"]:::automatic
        ManualRule["[Red Arrow] Manual Approval Required"]:::manual
    end
```
