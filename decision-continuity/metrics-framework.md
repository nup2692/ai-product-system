# Decision Continuity — Metrics Framework

## Primary Metrics

| Metric | Definition | Target | Alert |
|--------|------------|--------|-------|
| **Conversation Length** | Avg messages per conversation | Domain-dependent | N/A |
| **Handoff Context Completeness** | % of handoffs with full context | 100% | < 99% |
| **Idempotency Hit Rate** | % of requests served from cache | Track (expected low) | Spike = possible duplicate traffic |
| **Timeout Rate** | % of conversations ending by timeout | Track | N/A |

## Secondary Metrics

| Metric | Definition | Use Case |
|--------|------------|----------|
| **Messages Before Escalation** | Avg turns before handoff | Understand escalation timing |
| **Resume Rate** | % of timed-out users who resume | Timeout UX effectiveness |
| **Handoff-to-Resolution Time** | Time from escalate to close | SLA |
| **Context Size at Handoff** | Token count of transferred context | Integration limits |

## Lifecycle Metrics

| Metric | Definition | Use Case |
|--------|------------|----------|
| **Active → Escalated** | Count | Escalation volume |
| **Escalated → Resolved** | Count | Handoff success |
| **Active → Timeout** | Count | Engagement drop-off |
| **Timeout → Active** | Count | Resume behavior |

## Dashboard Sections

1. **Conversation Lifecycle** — State transitions over time
2. **Handoff Health** — Context completeness, integration success
3. **Idempotency** — Hit rate, cache size
4. **Timeout** — Distribution of conversation lengths; resume rate
