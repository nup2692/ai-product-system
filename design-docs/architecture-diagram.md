# Design Docs — Architecture Diagram

## System Overview

```mermaid
flowchart TB
    subgraph Clients
        WEB[Web Widget]
        API[API Clients]
        DASH[Dashboard]
    end

    subgraph Gateway
        AUTH[Auth]
        RATE[Rate Limiter]
        ROUTER[Router]
    end

    subgraph CoreServices
        CHAT[Chat Service]
        KNOW[Knowledge Service]
        CONF[Confidence Service]
        ESC[Escalation Service]
        GUARD[Guardrails]
        PA[Preferred Answers]
    end

    subgraph DataLayer
        DB[(PostgreSQL)]
        CACHE[(Redis)]
        QUEUE[Job Queue]
    end

    subgraph External
        LLM[LLM API]
        EMAIL[Email]
        SLACK[Slack]
    end

    WEB --> Gateway
    API --> Gateway
    DASH --> Gateway
    Gateway --> CHAT
    Gateway --> KNOW
    CHAT --> CONF
    CHAT --> ESC
    CHAT --> GUARD
    CHAT --> PA
    CHAT --> KNOW
    CHAT --> LLM
    CHAT --> DB
    CHAT --> CACHE
    ESC --> EMAIL
    ESC --> SLACK
    KNOW --> DB
    QUEUE --> CoreServices
```

## Request Flow (Chat)

```mermaid
sequenceDiagram
    participant U as User
    participant W as Widget
    participant G as Gateway
    participant C as Chat Service
    participant PA as Preferred Answers
    participant K as Knowledge
    participant L as LLM
    participant Conf as Confidence

    U->>W: Message
    W->>G: POST /chat
    G->>G: Auth, Rate Limit
    G->>C: Process
    C->>C: Idempotency Check
    C->>C: Guardrails (truncate memory)
    C->>PA: Match?
    alt PA Match
        PA-->>C: Answer
        C->>Conf: Score 0.97
    else No PA
        C->>K: Retrieve
        K-->>C: Context
        C->>L: Generate
        L-->>C: Response
        C->>C: Add Citations
        C->>Conf: Calculate Confidence
    end
    C->>C: Escalation Check
    C-->>W: Response
    W-->>U: Display
```

## Module Dependencies

```mermaid
flowchart LR
    CHAT[Chat Service]
    EVAL[Evaluation]
    SAFETY[Safety]
    CONT[Decision Continuity]
    PERS[Personalization]

    CHAT --> EVAL
    CHAT --> SAFETY
    CHAT --> CONT
    CHAT --> PERS
    EVAL --> PERS
    SAFETY --> CONT
```

## Data Flow

```mermaid
flowchart TB
    subgraph Ingestion
        MSG[User Message]
        RESP[AI Response]
    end

    subgraph Processing
        CONF[Confidence Score]
        CITE[Citations]
        ESC[Escalation Flag]
    end

    subgraph Storage
        MSGS[(Messages)]
        CONV[(Conversations)]
        SNAP[(Analytics Snapshots)]
    end

    subgraph Output
        USER[User]
        TICKET[Support Ticket]
        DASH[Dashboard]
    end

    MSG --> MSGS
    RESP --> MSGS
    CONF --> MSGS
    CITE --> MSGS
    ESC --> CONV
    MSGS --> SNAP
    MSGS --> USER
    CONV --> TICKET
    SNAP --> DASH
```
