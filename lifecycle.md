```mermaid
graph TD
    %% Data & Training Phase
    A[(Raw Logistics Data)] -->|1. Data Pipeline | B(Feature Store / DVC)
    B -->|Artifact: Dataset Hash & Feature Snapshot| C(Training Run - MLflow)
    
    %% Experimentation & Evaluation
    C -->|Artifact: Run ID & Experiment Metrics| D{Automated Evaluation}
    
    %% Model Registry Stages
    D -->|Passes Gate 1: Model URI & ONNX Artifact| E[Model Registry: Staging]
    D -->|Fails Gate 1| P[(Archived / Failed Runs)]
    
    E -->|2. Integration & Shadow Testing| F{Manual Gate 2: Code Review & Business Sign-off}
    F -->|Approved by Lead ML / Product Owner| G[Model Registry: Production]
    F -->|Rejected| P
    
    %% Deployment & Infrastructure
    G -->|Artifact: Docker Image URI & Model Version| H(Inference Service: KServe / Triton)
    
    %% Monitoring & Loopback
    H -->|3. Real-time Inference: 200 RPS| I(Online Traffic)
    I -->|Artifact: Prediction & Ground Truth Logs| J(Monitoring System: Evidently AI / Prometheus)
    
    %% Feedback Loop
    J -->|Artifact: Data Drift Signal / Performance Drop| K{Retrain Trigger?}
    K -->|Yes: Automated Trigger every 2 weeks or on Drift| A
    
    %% Design Styles (Futuristic Dark Mode)
    style A fill:#111726,stroke:#00a3ff,stroke-width:2px,color:#fff
    style B fill:#111726,stroke:#00a3ff,stroke-width:2px,color:#fff
    style C fill:#111726,stroke:#00a3ff,stroke-width:2px,color:#fff
    style D fill:#1b263b,stroke:#ffb703,stroke-width:2px,color:#fff
    style E fill:#111726,stroke:#00f5d4,stroke-width:2px,color:#fff
    style G fill:#111726,stroke:#70e000,stroke-width:2px,color:#fff
    style H fill:#111726,stroke:#00a3ff,stroke-width:2px,color:#fff
    style J fill:#111726,stroke:#9d4edd,stroke-width:2px,color:#fff
    style P fill:#212529,stroke:#6c757d,stroke-width:2px,color:#6c757d