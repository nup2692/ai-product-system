# Evaluation Framework — Metrics Framework

## Primary Metrics

| Metric | Definition | Target | Alert Threshold |
|--------|------------|--------|------------------|
| **Average Confidence** | Mean confidence across all responses | ≥ 80% | < 60% |
| **Low Confidence Rate** | % of responses below configured threshold | < 10% | > 20% |
| **Source Match Rate** | % of responses citing ≥1 knowledge source | > 80% | < 50% |
| **Revision Rate** | % of AI responses manually revised by humans | < 5% | > 10% |

## Secondary Metrics

| Metric | Definition | Use Case |
|--------|------------|----------|
| **Median Confidence** | Less sensitive to outliers than mean | Robust baseline |
| **Min/Max Confidence** | Worst/best case in period | Understand spread |
| **Component Scores** | Coverage, Consistency, Self-Assessment, Retrieval | Root-cause analysis |
| **Responses Without Sources** | Count of uncited responses | Knowledge gap detection |

## Trend Metrics

| Metric | Definition | Good Signal |
|--------|------------|-------------|
| **Low Confidence Trend** | % change in low-confidence rate vs prior period | Negative (improving) |
| **Source Match Trend** | % change in source match rate | Positive |
| **Confidence Trend** | Rolling average over time | Upward |

## Dashboard Layout (Trust & Accuracy)

1. **Key Insights** — Auto-generated from thresholds (e.g., "High low-confidence rate detected")
2. **Metric Cards** — Avg Confidence, Low Confidence Rate, Source Match Rate, Revision Rate
3. **Confidence Distribution Chart** — Histogram by band (Very Low, Low, Good, Very High)
4. **Low-Confidence Trend Line** — Over time, with target line
5. **Source-Backed Ratio** — With/without sources, avg sources per response
6. **Component Analysis** — Bar chart of 4 components
7. **Confidence Trend** — Rolling average
8. **Alerts Panel** — Active trust/accuracy alerts
9. **Recommended Actions** — Add sources, review knowledge health, add preferred answers

## Aggregation Granularity

| Time Range | Bucket | Use Case |
|------------|--------|----------|
| 7–30 days | Daily | Short-term monitoring |
| 30–90 days | Weekly | Trend analysis |
| 90+ days | Monthly | Long-term health |
