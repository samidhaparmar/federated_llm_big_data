# Project workflow

This diagram follows the [frozen experiment protocol](experiment_protocol.md). **All four weeks are complete.** See the [selection analysis](week3_selection.md) and [final report](final_report.pdf).

```mermaid
flowchart TB
    H["2024 public HMDA loan-level data<br/>five verified lender LEIs"]

    subgraph W1["Week 1 · data and protocol — complete"]
        A["Audit fields and outcomes<br/>apply common California mortgage cohort"]
        D["Freeze target and seven primary inputs<br/>69,262 applications across five lenders"]
        S["Split each lender separately<br/>70% train · 15% selection validation · 15% final test<br/>seeds 17, 29, 43"]
        C["Five logical clients<br/>one lender's records per client"]
        T["Reserve untouched test rows<br/>for final evaluation only"]
        A --> D --> S
        S --> C
        S --> T
    end

    subgraph W2["Week 2 · reference and baseline models — complete"]
        C0["C0 · centralized reference<br/>pooled training rows"]
        F0["F0 · FedAvg baseline<br/>original fields"]
    end

    subgraph W3["Week 3 · local LLM proposals and global selection — complete"]
        P["Each client builds a common prompt<br/>field descriptions + training-only summaries"]
        L["Local LLM proposes expressions and hypotheses<br/>Code derives descriptions and units"]
        V["Validate locally<br/>allowed fields, safe operations, duplicates, missingness"]
        K["Structured feature catalogue<br/>expression · rationale · origin · results"]
        U["Coordinator merges valid candidate definitions<br/>and broadcasts them to all clients"]
        Q["Clients score candidates on their<br/>selection-validation rows"]
        G["Coordinator receives compact scores<br/>ranks cross-lender utility and stability"]
        B["Select five features<br/>broadcast one shared input schema"]
        P --> L --> V --> K --> U --> Q --> G --> B
    end

    subgraph W4["Week 4 · matched comparison and report — complete"]
        F1["F1 · FedAvg + five conventional features"]
        F2["F2 · FedAvg + five globally selected LLM features"]
        F3["F3 · FedAvg + five features<br/>selected by one origin client"]
        SENS["S0 and S2 · omit amount, term and dependent inputs"]
        E["Evaluate C0, F0–F3 and sensitivity models on the same<br/>reserved test rows for each seed"]
        R["Report per-lender and mean AUROC<br/>other metrics · feature consistency<br/>runtime · communication · privacy limits"]
        E --> R
    end

    H --> A
    C -->|pooled training data| C0
    C -->|local training and model updates| F0
    C --> P
    C --> F1
    K -->|one origin client selects; server broadcasts| F3
    B --> F2
    C0 --> E
    F0 --> SENS
    F2 --> SENS
    SENS --> E
    F0 --> E
    F1 --> E
    F2 --> E
    F3 --> E
    T --> E

    classDef done fill:#d8f3dc,stroke:#2d6a4f,color:#173b2b;
    classDef client fill:#e3f2fd,stroke:#27628a,color:#163d59;
    classDef coord fill:#fff0d6,stroke:#ad6d10,color:#5d3904;
    classDef result fill:#eee5ff,stroke:#6f4a9b,color:#3d245e;
    class H,A,D,S,T done;
    class C,P,L,V,Q client;
    class K,U,G,B coord;
    class C0,F0,F1,F2,F3,E,R result;
```

## How to read the diagram

- **C0** is a pooled-data reference used in this research simulation. **F0–F3** use the five-client FedAvg workflow. The same model family and test rows make the comparisons interpretable.
- Client prompts contain **training-only metadata and summaries**. Validated feature definitions and compact validation scores travel to the coordinator. Raw application rows stay within the logical clients during federated runs.
- Every FedAvg client receives the **same selected feature definitions in the same order** before F2 or F3 training. This keeps model input dimensions aligned.
- The final test sets are used only after the baselines, feature rules, and selection are fixed. Results are reported per lender as well as across all five lenders.
- All clients run on one computer. The diagram describes a federated **simulation**, not a privacy guarantee between independent institutions.
