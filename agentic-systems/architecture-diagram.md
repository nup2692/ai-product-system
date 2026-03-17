# Agentic Systems — Architecture Diagram

## High-Level Agent Loop

```mermaid
flowchart TD
    subgraph Input
        A[User Goal] --> B[Goal Parser]
    end

    subgraph Planning
        B --> C[Task Decomposer]
        C --> D[Execution Plan]
        D --> E{Confidence Check}
    end

    subgraph Execution
        E -->|High confidence| F[Execute Tool]
        E -->|Medium confidence| G[Execute + Notify User]
        E -->|Low confidence| H[Propose Action → Wait for Approval]
        E -->|Very low| I[Refuse → Escalate to Human]
        
        F --> J[State Update]
        G --> J
        H -->|Approved| F
        H -->|Rejected| K[Replan]
        I --> L[Human Takeover]
    end

    subgraph Monitoring
        J --> M[Outcome Evaluator]
        M --> N{Success?}
        N -->|Yes| O[Next Subtask / Complete]
        N -->|No| P[Error Handler]
        P --> Q{Recoverable?}
        Q -->|Yes| K
        Q -->|No| I
    end

    K --> C
    O --> D
```

## Component Breakdown

### 1. Goal Parser
Converts natural language user intent into structured goal representation.

```
Input:  "Book a meeting with Sarah next Tuesday at 2pm"
Output: {
  action: "calendar.create_event",
  participants: ["sarah@company.com"],
  datetime: "2024-03-19T14:00:00",
  confidence: 0.82
}
```

### 2. Task Decomposer
Breaks complex goals into atomic subtasks with dependencies.

```mermaid
flowchart LR
    A[Book meeting with Sarah] --> B[Resolve 'Sarah' to email]
    B --> C[Check my calendar availability]
    C --> D[Check Sarah's availability]
    D --> E[Find overlapping slot]
    E --> F[Create calendar event]
    F --> G[Send notification]
```

### 3. Confidence Checker
Evaluates execution risk before each action.

| Factor | Weight | Example |
|--------|--------|---------|
| Action reversibility | 0.3 | Delete = high risk, Read = low risk |
| Parameter certainty | 0.25 | "Sarah" ambiguous vs "sarah@company.com" explicit |
| Historical success rate | 0.2 | This tool succeeded 95% of past calls |
| User preference signal | 0.15 | User previously approved similar actions |
| Stakes / blast radius | 0.1 | Affects 1 person vs 100 people |

### 4. Tool Executor
Calls external functions with standardized interface.

```mermaid
flowchart LR
    A[Tool Call Request] --> B[Auth Check]
    B --> C[Rate Limit Check]
    C --> D[Execute with Timeout]
    D --> E{Response}
    E -->|Success| F[Parse Result]
    E -->|Failure| G[Retry Logic]
    G -->|Exhausted| H[Graceful Failure]
    F --> I[Return to Agent]
    H --> I
```

### 5. State Manager
Tracks what the agent has done and current world state.

```mermaid
flowchart TD
    A[Action Executed] --> B[Log to Audit Trail]
    B --> C[Update Working Memory]
    C --> D[Checkpoint State]
    D --> E[Available for Rollback]
```

### 6. Outcome Evaluator
Determines if the action achieved its intended effect.

| Outcome Type | Detection Method |
|--------------|------------------|
| **Explicit success** | API returns success code |
| **Implicit success** | State change matches intent (e.g., event now exists) |
| **Partial success** | Some subtasks completed, others failed |
| **Failure** | Error response or state unchanged |
| **Unintended effect** | Side effect detected (e.g., duplicate created) |

---

## Human-in-the-Loop Integration

```mermaid
flowchart TD
    A[Agent proposes action] --> B[HITL Gateway]
    B --> C{Autonomy Level?}
    
    C -->|Level 3: Full auto| D[Execute immediately]
    C -->|Level 2: Notify| E[Execute + push notification]
    C -->|Level 1: Approve| F[Wait for user response]
    C -->|Level 0: Manual| G[Hand off entirely]
    
    F --> H{User response}
    H -->|Approve| D
    H -->|Modify| I[Agent adjusts plan]
    H -->|Reject| J[Agent abandons subtask]
    H -->|Timeout| K[Default behavior per config]
    
    I --> A
```

## Tool Registry Schema

```yaml
tools:
  - name: calendar.create_event
    description: "Create a calendar event"
    reversible: true
    reverse_action: calendar.delete_event
    risk_level: low
    required_params:
      - title
      - start_time
      - end_time
    optional_params:
      - participants
      - location
      - description
    rate_limit: 60/hour
    timeout_ms: 5000
    retry_policy:
      max_attempts: 3
      backoff: exponential
```

## Context Window Management

```mermaid
flowchart LR
    A[Full Conversation] --> B[Summarizer]
    B --> C[Compressed Context]
    C --> D[+ Recent Messages]
    D --> E[+ Current Task State]
    E --> F[+ Tool Results]
    F --> G[Agent Prompt]
```

| Context Component | Token Budget | Priority |
|-------------------|--------------|----------|
| System prompt | 500 | Fixed |
| Task state | 1000 | High |
| Recent tool results | 2000 | High |
| Conversation summary | 1500 | Medium |
| Recent messages | 2000 | Medium |
| Historical context | Remaining | Low |
