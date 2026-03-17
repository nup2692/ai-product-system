# Case Studies — Architecture Diagram

## AccuChats High-Level Architecture

```mermaid
flowchart TB
    subgraph Frontend
        WIDGET[Embedded Widget]
        DASH[Dashboard]
        PLAY[Playground]
    end

    subgraph Backend
        CHAT[Chat Service]
        KNOW[Knowledge Service]
        CONF[Confidence Service]
        ESC[Escalation Service]
        GUARD[Message Guardrails]
    end

    subgraph Data
        KB[(Knowledge Base)]
        MSGS[(Messages)]
        PA[(Preferred Answers)]
    end

    subgraph External
        LLM[OpenAI API]
        SCRAPE[Scraper]
    end

    WIDGET --> CHAT
    DASH --> KNOW
    PLAY --> CHAT
    CHAT --> CONF
    CHAT --> ESC
    CHAT --> GUARD
    CHAT --> KNOW
    CHAT --> LLM
    KNOW --> KB
    CHAT --> PA
    SCRAPE --> KB
```

## Knowledge Compression vs Vector DB

```mermaid
flowchart TB
    subgraph VectorDB["Traditional RAG (Vector DB)"]
        DOC1[Document]
        CHUNK[Chunk]
        EMBED[Embed]
        VEC[(Vector Store)]
        RETRIEVE[Retrieve Top-K]
        FRAG[Context Fragmentation]
    end

    subgraph KnowledgeCompression["Knowledge Compression (AccuChats)"]
        DOC2[Document]
        HIER[Hierarchical Summary]
        STRUCT[Structured: business, products, FAQs]
        COMPRESS[(Compressed KB)]
        RETRIEVE2[Retrieve Relevant Sections]
        COHERENT[Coherent Context]
    end

    DOC1 --> CHUNK
    CHUNK --> EMBED
    EMBED --> VEC
    VEC --> RETRIEVE
    RETRIEVE --> FRAG

    DOC2 --> HIER
    HIER --> STRUCT
    STRUCT --> COMPRESS
    COMPRESS --> RETRIEVE2
    RETRIEVE2 --> COHERENT
```

## Citation Flow

```mermaid
flowchart LR
    Q[User Question] --> RETRIEVE[Retrieve Sources]
    RETRIEVE --> LLM[LLM Generate with Sources]
    LLM --> CITE[Citation Service]
    CITE --> MARKUP[Add [1], [2] Markers]
    MARKUP --> RENDER[Render with Source Links]
    RENDER --> USER[User Sees Answer + Sources]
```

## End-to-End Chat Flow (AccuChats)

```mermaid
flowchart TB
    MSG[User Message] --> IDEMPOTENT{Idempotent?}
    IDEMPOTENT -->|Yes| CACHE[Return Cached]
    IDEMPOTENT -->|No| GUARD[Apply Guardrails]
    GUARD --> PA_MATCH{Preferred Answer?}
    PA_MATCH -->|Yes| PA_RESP[Return PA]
    PA_MATCH -->|No| RETRIEVE[Retrieve from KB]
    RETRIEVE --> LLM[LLM Generate]
    LLM --> CITE[Add Citations]
    CITE --> CONF[Confidence Check]
    CONF --> ESC{Escalate?}
    ESC -->|Yes| HANDOFF[Human Handoff]
    ESC -->|No| THRESH{Below Threshold?}
    THRESH -->|Yes| DISCLAIMER[Add Disclaimer or Replace]
    THRESH -->|No| RESP[Return Response]
```
