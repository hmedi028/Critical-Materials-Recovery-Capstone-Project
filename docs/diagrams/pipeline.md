# CMR pipeline flowchart

End-to-end flow for the Critical Materials Recovery prototype: PUB LOG ingest → curated benchmark → deterministic recommendation → Streamlit presentation.

Keyword matches from ingest are **candidate evidence**, not confirmed composition. The live demo loads `data/synthetic/test_cases.json`; it does not read gitignored `data/processed/*.csv` at runtime.

```mermaid
flowchart TD
  subgraph sources["Source data"]
    PUB["DLA PUB LOG extracts<br/>P_FLIS_NSN, CHARACTERISTICS,<br/>IDENTIFICATION, H2/H6"]
    USGS["USGS 2025 Critical Minerals<br/>data/static/usgs/"]
    SYN["Synthetic lifecycle / BOM seeds<br/>CC0 demonstration records"]
  end

  subgraph ingest["Ingest funnel local / gitignored outputs"]
    S1["Stage 1 — ingest_publog<br/>Candidate NIINs in FSC 5960, 5998, 6140, 2840"]
    S2["Stage 2 — ingest_characteristics<br/>Scan characteristics for mineral / discovery terms"]
    S3["Stage 3 — ingest_selected<br/>Items + identification codes for selected NIINs"]
    S4["Priority 4 — ingest_classifications<br/>FSC / FSG / INC titles"]
    S1 --> S2 --> S3 --> S4
  end

  subgraph contracts["Domain contracts"]
    BENCH["9-case benchmark<br/>data/synthetic/test_cases.json<br/>7 PUB LOG profiles + 2 synthetic"]
    MODELS["12 Pydantic entities<br/>src/cmr/models/ → data/schemas/"]
    BENCH --- MODELS
  end

  subgraph engine["Recommendation engine — recommend.py"]
    R00["RULE-00 Validate inputs"]
    R01["RULE-01 Uncertainty / safety<br/>→ manual_review"]
    R02["RULE-02 Serviceable<br/>→ retain"]
    R03["RULE-03 Confirmed USGS + reclaim signal<br/>→ reclaim"]
    R04["RULE-04 Confirmed USGS, no reclaim path<br/>→ recycle"]
    R05["RULE-05 No confirmed critical match<br/>→ dispose"]
    R00 --> R01 --> R02 --> R03 --> R04 --> R05
  end

  subgraph present["Presentation"]
    REP["reporting.py<br/>RecommendationReport + DashboardSummary"]
    DEMO["demo_app.py Streamlit<br/>Summary + Detailed Analytics"]
    REVIEW["Human-review simulator<br/>ReviewDecision + AuditEvent"]
    REP --> DEMO --> REVIEW
  end

  PUB --> S1
  S4 --> BENCH
  SYN --> BENCH
  USGS --> engine
  BENCH --> engine
  MODELS --> engine
  engine --> REP
  engine -->|"Recommendation + AuditEvent"| REP
```

## Engine gate detail

First matching gate wins. The engine never reads `expected_recommendation` (benchmark oracle only).

```mermaid
flowchart TD
  A[Item + LifecycleEvent + CompositionEvidence<br/>+ USGS map + optional RecoveryMethod] --> B{RULE-00<br/>Inputs valid?}
  B -->|No| MR[manual_review]
  B -->|Yes| C{RULE-01<br/>Inferred / incomplete / conflicting<br/>INC 77777 / HMIC=P?}
  C -->|Yes| MR
  C -->|No| D{RULE-02<br/>Serviceable?}
  D -->|Yes| RET[retain]
  D -->|No| E{Confirmed USGS materials?<br/>quality=confirmed and not inferred}
  E -->|Yes + reclaim signal| REC[reclaim]
  E -->|Yes, no reclaim signal| RCY[recycle]
  E -->|No| DIS[dispose]
```

## Related files

| Step | Module / path |
| :--- | :--- |
| Stage 1–3 / Priority 4 | `src/cmr/ingest_*.py` |
| Benchmark loader | `src/cmr/test_cases.py` |
| Engine | `src/cmr/recommend.py` |
| Presentation DTOs | `src/cmr/reporting.py` |
| Streamlit demo | `src/cmr/demo_app.py` |
| Entity table | [`data/README.md`](../../data/README.md) |
| Benchmark scenarios | [`data/synthetic/README.md`](../../data/synthetic/README.md) |
