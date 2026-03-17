# Safety Architecture — Metrics Framework

## Primary Metrics

| Metric | Definition | Target | Alert |
|--------|------------|--------|-------|
| **Escalation Rate** | % of conversations that escalate to human | Domain-dependent | Spike > 2x baseline |
| **Memory Truncation Rate** | % of requests where history was truncated | Track by plan | N/A (expected for free) |
| **Upgrade Notice Rate** | % of responses with upgrade notice | Low for paid | High = friction |
| **Intent Detection Accuracy** | % of critical intents correctly detected | > 95% | < 90% |

## Secondary Metrics

| Metric | Definition | Use Case |
|--------|------------|----------|
| **Escalation by Trigger** | Count per trigger (explicit, intent, confidence, streak) | Understand why users escalate |
| **Handoff Completion Rate** | % of escalations that reach human | Integration health |
| **Time to Human** | Latency from escalate to first human response | SLA |
| **False Positive Escalations** | Escalations that didn't need human | Tune intent rules |

## Guardrail Metrics

| Metric | Definition | Use Case |
|--------|------------|----------|
| **Messages Truncated** | Count of messages removed by memory truncation | Cost control |
| **Token Cap Hits** | % of responses that hit token cap | Quality vs cost |
| **Rate Limit Hits** | Count of rate-limited requests | Plan adequacy |

## Dashboard Sections

1. **Escalation Overview** — Rate, by trigger, trend
2. **Handoff Health** — Completion rate, time to human
3. **Guardrail Impact** — Truncation, token cap, rate limit
4. **Intent Detection** — Sample misclassifications; precision/recall if labeled data exists
