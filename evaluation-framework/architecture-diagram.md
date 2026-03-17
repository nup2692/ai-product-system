# Evaluation Framework — Architecture Diagram

## High-Level Flow

```mermaid
flowchart TB
    subgraph Input
        UM[User Message]
        AI[AI Response]
        SRC[Retrieved Sources]
        KB[(Knowledge Base)]
        HIST[Conversation History]
    end

    subgraph FastPaths["Fast Paths (No LLM Judge)"]
        CONV{Conversational?}
        PA{Preferred Answer?}
        CONV -->|Yes| HIGH[Score: 0.92]
        PA -->|Yes| VERYHIGH[Score: 0.97]
    end

    subgraph LLMJudge["LLM-as-Judge (gpt-4o-mini)"]
        EXTRACT[Extract Compact KB Context]
        JUDGE[Judge: Grounded, Complete, Hallucinated]
        BLEND[Blend 85% Judge + 15% Consistency]
        PENALTY{Hallucinated?}
        PENALTY -->|Yes| CAP[Cap at 0.4]
        PENALTY -->|No| FINAL[Final Score]
    end

    subgraph HeuristicFallback["Heuristic Fallback"]
        COV[Coverage: sources + KB]
        CONS[Consistency: history]
        SELF[Self-Assessment: hedging language]
        RET[Retrieval Certainty]
        WEIGHT[Weighted: 0.3, 0.2, 0.2, 0.3]
    end

    UM --> CONV
    AI --> CONV
    UM --> PA
    AI --> PA

    UM --> EXTRACT
    AI --> EXTRACT
    KB --> EXTRACT
    EXTRACT --> JUDGE
    JUDGE --> BLEND
    HIST --> BLEND
    BLEND --> PENALTY

    SRC --> COV
    KB --> COV
    HIST --> CONS
    AI --> SELF
    SRC --> RET
    KB --> RET
    COV --> WEIGHT
    CONS --> WEIGHT
    SELF --> WEIGHT
    RET --> WEIGHT
```

## Confidence Components

```mermaid
flowchart LR
    subgraph Components["Four Confidence Components"]
        C1[Coverage<br/>Sources + KB presence]
        C2[Consistency<br/>No contradictions in history]
        C3[Self-Assessment<br/>Hedging language detection]
        C4[Retrieval Certainty<br/>Source match strength]
    end

    subgraph Weights
        W1[30%]
        W2[20%]
        W3[20%]
        W4[30%]
    end

    C1 --> W1
    C2 --> W2
    C3 --> W3
    C4 --> W4

    W1 --> SCORE[Final Confidence Score]
    W2 --> SCORE
    W3 --> SCORE
    W4 --> SCORE

    SCORE --> THRESH{Below Threshold?}
    THRESH -->|Yes| LOW[Show disclaimer or replace]
    THRESH -->|No| HIGH[Show as-is]
```

## Graduated Confidence Behavior

```mermaid
flowchart LR
    subgraph ThresholdLogic
        A[score >= threshold] -->|Yes| SHOW[Show response as-is]
        B[score >= threshold - 0.15] -->|Yes| DISCLAIMER[Show WITH disclaimer]
        C[score < threshold - 0.15] -->|Yes| REPLACE[Replace with low-confidence message]
    end

    SCORE[Confidence Score] --> A
    SCORE --> B
    SCORE --> C
```

## Analytics Pipeline (Trust & Accuracy Dashboard)

```mermaid
flowchart TB
    subgraph Ingestion
        MSG[Messages Table]
        CONF[Confidence Scores]
        REV[Revisions]
    end

    subgraph Aggregation["Background Aggregation Job"]
        BUCKET[Time Buckets: Daily/Weekly/Monthly]
        AVG[Avg Confidence]
        LOW[Low Confidence Rate]
        SRC_MATCH[Source Match Rate]
        REV_RATE[Revision Rate]
    end

    subgraph Storage
        SNAP[(Analytics Snapshots)]
        TRUST[(Trust Metrics)]
    end

    subgraph RealTime
        WS[WebSocket Push]
        DASH[Dashboard]
    end

    MSG --> BUCKET
    CONF --> BUCKET
    REV --> BUCKET
    BUCKET --> AVG
    BUCKET --> LOW
    BUCKET --> SRC_MATCH
    BUCKET --> REV_RATE
    AVG --> SNAP
    LOW --> SNAP
    SRC_MATCH --> SNAP
    REV_RATE --> SNAP
    SNAP --> TRUST
    TRUST --> WS
    WS --> DASH
```
