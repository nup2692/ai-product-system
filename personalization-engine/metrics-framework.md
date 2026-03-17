# Personalization Engine — Metrics Framework

## Primary Metrics

| Metric | Definition | Target | Alert |
|--------|------------|--------|-------|
| **Preferred Answer Hit Rate** | % of questions answered by PA | Track; higher = more curation | N/A |
| **PA Match Quality** | User satisfaction when PA used | High | Low (revisions, escalations) |
| **Personality Coverage** | % of chatbots with personality set | > 80% | N/A |
| **Confidence Threshold Distribution** | Histogram of thresholds | Understand tuning | N/A |

## Secondary Metrics

| Metric | Definition | Use Case |
|--------|------------|----------|
| **PA by Topic** | Which PAs are used most | Prioritize curation |
| **PA Misses** | Questions that could have matched | Add new PAs |
| **Revision Rate (PA vs RAG)** | Compare revision rate | PA should be lower |
| **Escalation Rate (PA vs RAG)** | Compare escalation | PA should be lower |

## Dashboard Sections

1. **Preferred Answers** — Count, hit rate, top PAs by usage
2. **Personality** — Adoption; A/B test tone if applicable
3. **PA vs RAG Quality** — Side-by-side revision/escalation rates
4. **Recommendations** — "Add PA for: [frequent low-confidence questions]"
