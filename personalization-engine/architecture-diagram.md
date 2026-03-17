# Personalization Engine — Architecture Diagram

## Preferred Answer Matching Flow

```mermaid
flowchart TB
    subgraph Input
        Q[User Question]
        PA_DB[(Preferred Answers)]
    end

    subgraph Matching
        SIM[Semantic Similarity]
        EXACT[Exact/Keyword Match]
        SCORE[Match Score]
        THRESH{Score >= 0.8?}
    end

    subgraph Output
        USE[Use Preferred Answer]
        FALLBACK[Fallback to RAG/LLM]
    end

    Q --> SIM
    PA_DB --> SIM
    Q --> EXACT
    PA_DB --> EXACT
    SIM --> SCORE
    EXACT --> SCORE
    SCORE --> THRESH
    THRESH -->|Yes| USE
    THRESH -->|No| FALLBACK
```

## Personality Config Influence

```mermaid
flowchart TB
    subgraph PersonalityConfig
        NAME[Bot Name]
        TONE[Tone: friendly, professional, etc.]
        THRESH[Confidence Threshold]
        GREETING[Greeting Message]
        FALLBACK[Fallback Message]
    end

    subgraph SystemPrompt
        SYS[System Prompt Builder]
    end

    subgraph Confidence
        CONF[Confidence Service]
    end

    subgraph Response
        RESP[Final Response]
    end

    NAME --> SYS
    TONE --> SYS
    GREETING --> SYS
    FALLBACK --> SYS
    THRESH --> CONF
    SYS --> RESP
    CONF --> RESP
```

## Knowledge Base + Preferred Answers Priority

```mermaid
flowchart LR
    Q[User Question] --> PA{Preferred Answer Match?}
    PA -->|Yes| PA_RESP[Return PA]
    PA -->|No| RETRIEVE[Retrieve from KB]
    RETRIEVE --> LLM[LLM Generate]
    LLM --> CONF[Confidence Check]
    CONF --> RESP[Return Response]
    PA_RESP --> HIGH_CONF[High Confidence 0.97]
```

## Preferred Answer CRUD Flow

```mermaid
flowchart TB
    subgraph Create
        C_Q[Question]
        C_A[Answer]
        C_S[Sources]
        INSERT[Insert to DB]
    end

    subgraph Match
        M_Q[Incoming Question]
        EMBED[Embed Both]
        COSINE[Cosine Similarity]
        MATCH{Match?}
    end

    C_Q --> INSERT
    C_A --> INSERT
    C_S --> INSERT
    M_Q --> EMBED
    INSERT --> EMBED
    EMBED --> COSINE
    COSINE --> MATCH
```
