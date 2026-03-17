# Design Docs — Metrics Framework

## North Star Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| **Resolution Rate** | % of conversations resolved without human | Domain-dependent |
| **User Trust** | Proxy: citation clicks, low revision rate | Increase |
| **Cost per Conversation** | LLM + infra cost / messages | Decrease over time |

## Tier 1: Operational

| Metric | Definition | Alert |
|--------|------------|-------|
| **Latency P95** | Chat response time | > 5s |
| **Error Rate** | 5xx, timeouts | > 1% |
| **Availability** | Uptime | < 99.5% |
| **Escalation Rate** | % escalated | Spike > 2x |

## Tier 2: Quality

| Metric | Definition | Alert |
|--------|------------|-------|
| **Avg Confidence** | Mean confidence score | < 60% |
| **Source Match Rate** | % with citations | < 50% |
| **Revision Rate** | % revised by human | > 10% |
| **Judge Failure Rate** | % falling back to heuristic | > 2% |

## Tier 3: Business

| Metric | Definition | Use |
|--------|------------|-----|
| **Activation** | Signup → first chat | Funnel |
| **Retention** | D7, D30 active | Growth |
| **Upgrade Rate** | Free → Paid | Revenue |
| **NPS / CSAT** | User satisfaction | Product |

## Dashboard Hierarchy

1. **Executive** — Resolution rate, cost, escalation, NPS
2. **Operations** — Latency, errors, availability
3. **Quality** — Confidence, trust, revision
4. **Product** — Activation, retention, feature usage

## Logging Standards

- **Log level:** ERROR for failures; WARN for fallbacks; INFO for key events
- **Structured fields:** chatbot_id, session_id, message_id, latency_ms, confidence, model
- **Never log:** PII (full messages, emails); use hashes or truncation
