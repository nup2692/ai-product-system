# Safety Architecture — Architecture Diagram

## Message Guardrails Pipeline

```mermaid
flowchart TB
    subgraph Input
        MSGS[Conversation History]
        PLAN[Plan Tier]
    end

    subgraph Guardrails["Message Guardrails"]
        TRUNC[Memory Truncation]
        TOKENS[Token Cap]
        NOTICE[Upgrade Notices]
    end

    subgraph TruncationLogic
        TURNS{Memory Turns}
        TURNS -->|Free: 1 turn| KEEP1[Keep last 2 msgs]
        TURNS -->|Starter: 5 turns| KEEP5[Keep last 10 msgs]
        TURNS -->|Pro/Enterprise: -1| KEEPALL[Full memory]
    end

    subgraph Output
        TRUNC_MSGS[Truncated Messages]
        MAX_TOK[Max Tokens]
        NOTICES[Notices Array]
    end

    MSGS --> TRUNC
    PLAN --> TRUNC
    TRUNC --> TRUNC_MSGS
    PLAN --> TOKENS
    TOKENS --> MAX_TOK
    TRUNC --> NOTICE
    TOKENS --> NOTICE
    NOTICE --> NOTICES
```

## Escalation & Intent Detection Flow

```mermaid
flowchart TB
    subgraph UserInput
        MSG[User Message]
    end

    subgraph IntentDetection["Intent Detection (Rule-Based)"]
        SPEAK[Speak to Human?]
        CANCEL[Cancellation/Refund?]
        BILLING[Billing Issue?]
        NEG[Negative Sentiment?]
    end

    subgraph EscalationEvaluator
        POLICY[Escalation Policy]
        CONF[Low Confidence?]
        STREAK[Low Confidence Streak?]
        INTENT[Critical Intent?]
    end

    subgraph Handoff
        EMAIL[Email Integration]
        SLACK[Slack Integration]
        PORTAL[AccuChats Portal]
        ZENDESK[Zendesk]
    end

    MSG --> SPEAK
    MSG --> CANCEL
    MSG --> BILLING
    MSG --> NEG
    SPEAK --> POLICY
    CANCEL --> POLICY
    BILLING --> POLICY
    NEG --> POLICY
    CONF --> POLICY
    STREAK --> POLICY
    POLICY -->|Escalate| EMAIL
    POLICY -->|Escalate| SLACK
    POLICY -->|Escalate| PORTAL
    POLICY -->|Escalate| ZENDESK
```

## Escalation Triggers

```mermaid
flowchart LR
    subgraph Triggers
        T1[Explicit: "speak to human"]
        T2[Intent: cancellation, refund]
        T3[Intent: billing, account issue]
        T4[Sentiment: negative/frustrated]
        T5[Confidence: below threshold]
        T6[Streak: N low-confidence in a row]
    end

    subgraph Policy
        P[Escalation Policy]
    end

    T1 --> P
    T2 --> P
    T3 --> P
    T4 --> P
    T5 --> P
    T6 --> P

    P --> HANDOFF[Human Handoff]
```

## Plan-Based Limits (Safety via Guardrails)

```mermaid
flowchart TB
    subgraph PlanTiers
        FREE[Free]
        STARTER[Starter]
        PRO[Professional]
        ENTERPRISE[Enterprise]
    end

    subgraph Limits
        MSG_LIMIT[Messages/Month]
        MEMORY[Conversation Memory]
        TOKEN_CAP[Max Tokens]
        RATE[Rate Limit]
    end

    FREE -->|150| MSG_LIMIT
    STARTER -->|10K| MSG_LIMIT
    PRO -->|50K| MSG_LIMIT
    ENTERPRISE -->|Custom| MSG_LIMIT

    FREE -->|1 turn| MEMORY
    STARTER -->|Full| MEMORY
    PRO -->|Full| MEMORY

    FREE -->|10/min| RATE
    STARTER -->|Higher| RATE
```
