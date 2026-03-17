# Decision Continuity — Architecture Diagram

## Conversation State Model

```mermaid
flowchart TB
    subgraph Conversation
        CONV[(Conversation)]
        SESSION[Session ID]
        VISITOR[Visitor ID]
        CHATBOT[Chatbot ID]
    end

    subgraph Messages
        M1[User Message 1]
        M2[AI Response 1]
        M3[User Message 2]
        M4[AI Response 2]
        MN[...]
    end

    subgraph State
        ACTIVE[Active]
        ESCALATED[Escalated]
        RESOLVED[Resolved]
        TIMEOUT[Timeout]
    end

    CONV --> SESSION
    CONV --> VISITOR
    CONV --> CHATBOT
    CONV --> Messages
    CONV --> State
```

## Memory Truncation Flow

```mermaid
flowchart LR
    subgraph FullHistory
        SYS[System Prompt]
        U1[A1]
        U2[A2]
        U3[A3]
        U4[A4]
        U5[A5]
    end

    subgraph Truncated["Truncated (e.g., 2 turns)"]
        SYS2[System Prompt]
        U4T[A4]
        U5T[A5]
    end

    FullHistory -->|Plan: Free, 1 turn| Truncated
```

## Human Handoff Context Transfer

```mermaid
flowchart TB
    subgraph BeforeHandoff
        CONV[Conversation]
        MSGS[Messages]
        CONF[Confidence Scores]
        INTENT[Detected Intents]
    end

    subgraph HandoffPayload
        SUMMARY[Conversation Summary]
        CONTEXT[Key Context]
        TRIGGER[Escalation Trigger]
        HISTORY[Full Message History]
    end

    subgraph AfterHandoff
        TICKET[Support Ticket]
        EMAIL[Email Thread]
        SLACK[Slack Channel]
    end

    CONV --> SUMMARY
    MSGS --> HISTORY
    CONF --> CONTEXT
    INTENT --> TRIGGER
    SUMMARY --> TICKET
    CONTEXT --> TICKET
    TRIGGER --> TICKET
    HISTORY --> TICKET
    TICKET --> EMAIL
    TICKET --> SLACK
```

## Conversation Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: New message
    Active --> Active: Continue chat
    Active --> Escalated: Human handoff
    Active --> Timeout: Inactivity
    Escalated --> Active: Human returns to bot
    Escalated --> Resolved: Issue closed
    Timeout --> Active: New message
    Resolved --> [*]
```

## Idempotency for Duplicate Prevention

```mermaid
flowchart LR
    REQ[Request]
    KEY[Idempotency Key: chatbotId + sessionId + message]
    CACHE[(Cache/DB)]
    DUP{Duplicate?}
    REQ --> KEY
    KEY --> CACHE
    CACHE --> DUP
    DUP -->|Yes| RETURN[Return cached response]
    DUP -->|No| PROCESS[Process new]
```
