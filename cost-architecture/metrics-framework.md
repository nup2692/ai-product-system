# Cost Architecture — Metrics Framework

## Metric Hierarchy

```
                    ┌─────────────────────────────┐
                    │     AI Gross Margin (%)     │  ← North Star
                    │  (Revenue - AI Cost) / Rev  │
                    └──────────────┬──────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         │                         │                         │
         ▼                         ▼                         ▼
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│  Cost per       │    │  Cost per        │    │  Cost            │
│  Outcome        │    │  User            │    │  Efficiency      │
│  ($)            │    │  ($/month)       │    │  Ratio           │
└─────────────────┘    └──────────────────┘    └──────────────────┘
         │                         │                         │
         ▼                         ▼                         ▼
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ - Per ticket    │    │ - By tier        │    │ - Cache hit %    │
│ - Per lead      │    │ - By segment     │    │ - Routing acc    │
│ - Per task      │    │ - P50/P90/P99    │    │ - Token util     │
└─────────────────┘    └──────────────────┘    └──────────────────┘
```

---

## North Star Metric

### AI Gross Margin

**Definition**: Revenue minus direct AI costs, as a percentage of revenue.

```
AI Gross Margin = (Revenue - AI Costs) / Revenue × 100
```

| Margin | Health | Action |
|--------|--------|--------|
| >70% | Healthy | Continue optimization; invest in growth |
| 50–70% | Acceptable | Active optimization needed |
| 30–50% | Warning | Urgent cost reduction or price increase |
| <30% | Critical | Unsustainable; fix before scaling |

**Segmentation**:
- By product line
- By customer tier
- By feature/use case

---

## Cost Metrics

### 1. Total AI Cost

**Definition**: All costs attributable to AI inference and related processing.

**Components**:
```
Total AI Cost = LLM Inference
              + Embedding Generation
              + Vector DB Operations
              + Quality Judge
              + Third-party APIs
              + Compute Overhead
```

**Tracking granularity**: Per request, aggregated hourly/daily.

### 2. Cost per Outcome

**Definition**: Total cost divided by successful outcomes.

| Outcome Type | Calculation | Benchmark |
|--------------|-------------|-----------|
| Cost per resolved support case | AI costs / cases resolved | $0.50–$2.00 |
| Cost per qualified lead | AI costs / leads qualified | $1.00–$5.00 |
| Cost per completed task | AI costs / tasks completed | $0.01–$0.10 |
| Cost per user session | AI costs / sessions | $0.005–$0.05 |

**Why it matters**: Compares AI cost to value delivered and to alternatives (human labor).

### 3. Cost per User

**Definition**: AI costs attributed to individual users over time.

```
Cost per User (monthly) = Sum of user's request costs over 30 days
```

**Distribution tracking**:
| Percentile | Typical Multiple of Median |
|------------|----------------------------|
| P50 (median) | 1x (baseline) |
| P75 | 2–3x |
| P90 | 5–8x |
| P99 | 15–30x |

**Actions by segment**:
- P99 users: Investigate for abuse; consider limits
- P90 users: Ensure pricing covers cost
- P50 users: Optimize for this cohort (volume)

### 4. Cost per Request

**Definition**: Cost for a single API request / interaction.

```
Cost per Request = Embedding + Retrieval + LLM + Judge + Overhead
```

**Breakdown by component**:
| Component | Typical % of Total | Optimization Lever |
|-----------|-------------------|-------------------|
| LLM inference | 60–80% | Model routing, caching |
| Embedding | 2–5% | Batch, cache embeddings |
| Retrieval | 1–3% | Reduce chunk count |
| Judge | 10–30% (if used) | Conditional judging |
| Overhead | 5–10% | Infrastructure efficiency |

### 5. Cost per Token

**Definition**: Effective cost per token across all requests.

```
Effective $/token = Total LLM Cost / Total Tokens Processed
```

**Why effective, not list price**: Captures:
- Model mix (small vs large)
- Cache hit savings
- Retry overhead

**Target**: Effective cost should be 30–60% of large model list price due to routing/caching.

---

## Efficiency Metrics

### 6. Cache Hit Rate

**Definition**: Percentage of requests served from cache.

```
Cache Hit Rate = Cached Responses / Total Requests × 100
```

**By cache tier**:
| Tier | Healthy Rate | Investigation Trigger |
|------|--------------|----------------------|
| Exact match | 5–15% | <5% (common queries not cached) |
| Semantic | 15–30% | <10% (similarity threshold too high) |
| Template | 5–15% | <5% (patterns not detected) |
| **Total** | **30–50%** | <25% |

### 7. Routing Accuracy

**Definition**: How often did the routed model produce acceptable quality?

```
Routing Accuracy = (Requests that didn't need upgrade) / Total Requests × 100
```

**Interpretation**:
- >90%: Routing well-calibrated
- 80–90%: Room for improvement
- <80%: Routing too aggressive (too many upgrades)

**Complementary metric**: Upgrade rate (should be <15% for well-routed system)

### 8. Token Efficiency

**Definition**: How many tokens needed to achieve outcome?

```
Token Efficiency = Outcomes Achieved / Total Tokens Used
```

**Optimization levers**:
- Context compression
- Prompt optimization
- Output length constraints
- Conversation summarization

### 9. Retry Rate

**Definition**: Percentage of requests that required retry.

```
Retry Rate = Requests with Retry / Total Requests × 100
```

**Healthy**: <5%
**Warning**: >10%
**Critical**: >20%

**Segmentation by error type** to find root cause.

### 10. Wasted Compute Rate

**Definition**: Cost spent on requests that didn't produce usable output.

```
Wasted Compute = (Failed Request Costs + Retry Costs) / Total Costs × 100
```

**Includes**:
- Timeouts
- Parse failures
- Quality failures (if response discarded)
- User abandonment mid-generation

**Target**: <10% of total cost

---

## Attribution Metrics

### 11. Cost by Feature

**Definition**: AI costs attributed to product features/flows.

| Feature | Example Costs | Optimization Focus |
|---------|---------------|-------------------|
| Search | $500/day | Caching, embedding efficiency |
| Support chat | $2,000/day | Model routing, conversation limits |
| Document analysis | $800/day | Chunking strategy, batch processing |
| Agent tasks | $1,500/day | Planning efficiency, tool caching |

**Use case**: Feature prioritization, sunset decisions, pricing per feature.

### 12. Cost by User Tier

**Definition**: Average cost per user, segmented by pricing tier.

| Tier | Revenue/user | Cost/user | Margin |
|------|--------------|-----------|--------|
| Free | $0 | $2 | -$2 |
| Starter | $10 | $4 | $6 (60%) |
| Pro | $50 | $12 | $38 (76%) |
| Enterprise | $200 | $40 | $160 (80%) |

**Red flag**: Any tier with negative margin that's growing.

### 13. Cost by Chatbot/Agent

**Definition**: For multi-tenant platforms, cost per customer's deployment.

```
Cost per Chatbot = Sum of request costs for that chatbot
```

**Identifies**:
- High-cost deployments (need optimization or pricing adjustment)
- Efficient deployments (share learnings)
- Abuse or misconfiguration

---

## Trend Metrics

### 14. Cost Trend (Daily/Weekly)

**Definition**: Directional movement of costs over time.

```
Cost Trend = (This Period Cost - Last Period Cost) / Last Period Cost × 100
```

**Context required**: Compare to volume growth.

| Cost Growth | Volume Growth | Interpretation |
|-------------|---------------|----------------|
| +20% | +25% | Healthy: cost growing slower than usage |
| +20% | +10% | Warning: cost efficiency degrading |
| +20% | 0% | Critical: cost growth without usage growth |
| -10% | +10% | Excellent: optimizations working |

### 15. Cost Variance

**Definition**: How predictable are costs?

```
Cost Variance = Standard Deviation of Daily Cost / Mean Daily Cost
```

**Interpretation**:
- <10%: Highly predictable; good for budgeting
- 10–25%: Normal variance
- >25%: Unpredictable; investigate sources of spikes

---

## Alerting Thresholds

### Real-Time Alerts

| Metric | Warning | Critical |
|--------|---------|----------|
| Cost spike (vs 1hr avg) | >2x | >5x |
| Cache hit rate | <20% | <10% |
| Retry rate | >10% | >25% |
| P99 request cost | >$0.10 | >$0.50 |

### Daily Alerts

| Metric | Warning | Critical |
|--------|---------|----------|
| AI gross margin | <60% | <40% |
| Cost growth vs usage growth | >1.2x | >1.5x |
| Wasted compute rate | >15% | >25% |
| P99 user cost (monthly) | >20x median | >50x median |

---

## Dashboard Structure

### Real-Time Panel
- Current hour cost (vs average)
- Cache hit rate (rolling)
- Error/retry rate
- Active expensive requests

### Daily View
- Total cost by component (pie)
- Cost trend (line, 30 days)
- Cost by feature (bar)
- Cost per user distribution (histogram)

### Weekly Business Review
- AI gross margin trend
- Cost per outcome by type
- Top 10 cost-driving features
- Optimization recommendations
- Cost forecast (next 30 days)

### Monthly Cost Audit
- Full cost attribution by feature, user tier, deployment
- Comparison to budget
- Model price changes impact
- Optimization ROI tracking

---

## Metric-to-Action Mapping

| Observation | Likely Cause | Action |
|-------------|--------------|--------|
| Low cache hit rate | Insufficient semantic caching | Tune similarity threshold; expand template patterns |
| High upgrade rate | Routing too conservative | Adjust complexity classifier; better small model prompts |
| High retry rate for specific tool | Integration instability | Add circuit breaker; cache tool results |
| Cost growth > usage growth | Efficiency regression | Audit recent changes; check for prompt bloat |
| P99 users 50x median | Abuse or power user | Rate limit; investigate usage pattern |
| Single feature >40% cost | Feature is expensive | Optimize or reprice; consider deprecation |
| Margin declining despite stable cost | Revenue issue | Not a cost problem; check pricing/churn |
| Weekend cost = weekday cost | Batch jobs or abuse | Audit scheduled tasks; check for runaway processes |

---

## Benchmarks by Product Type

### B2B SaaS (Support/Productivity)

| Metric | Good | Excellent |
|--------|------|-----------|
| Cost per user/month | <$5 | <$2 |
| AI gross margin | >65% | >80% |
| Cache hit rate | >30% | >50% |
| Cost per support case | <$2 | <$0.50 |

### B2C (Consumer AI)

| Metric | Good | Excellent |
|--------|------|-----------|
| Cost per MAU/month | <$0.50 | <$0.10 |
| Cost per session | <$0.01 | <$0.003 |
| Cache hit rate | >40% | >60% |

### Developer Tools (API)

| Metric | Good | Excellent |
|--------|------|-----------|
| Gross margin | >70% | >85% |
| Cost per 1K API calls | <$2 | <$0.50 |
| Effective $/token vs list | <60% | <40% |
