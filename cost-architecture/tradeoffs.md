# Cost Architecture — Tradeoffs

## 1. Model Routing: Fixed vs Dynamic

| Approach | Pros | Cons |
|----------|------|------|
| **Fixed routing** (always use Model X) | Simple; predictable costs; easy to debug | Overpays for simple queries; underpowers complex ones |
| **Rule-based routing** (if tokens > N, use larger model) | Better cost efficiency; still predictable | Rules become complex; hard to maintain |
| **ML-based routing** (classifier decides) | Optimal routing; adapts to patterns | Classifier costs; requires training data; black box |

**Decision:** Rule-based routing for MVP; upgrade to ML-based when volume justifies. Rules should cover 80% of cases correctly. Key rules:
- Token count < 50 and no RAG needed → smallest model
- Explicit reasoning request ("analyze", "compare") → larger model
- Simple FAQ pattern → cached or smallest model

---

## 2. Caching: Exact vs Semantic

| Approach | Pros | Cons |
|----------|------|------|
| **No caching** | Fresh responses always; no stale data | Expensive; slow |
| **Exact match cache** | Zero-cost repeat queries; simple | Low hit rate (queries vary slightly) |
| **Semantic cache** (embedding similarity) | Higher hit rate; handles paraphrasing | Cache misses feel wrong; embedding cost; stale risk |

**Decision:** Layered caching:
1. Exact match (hash-based) — 24h TTL
2. Semantic (>0.95 similarity) — 4h TTL
3. Template-based (parameterized patterns) — 1h TTL

Cache only responses with quality score >0.8. Invalidate on knowledge base update.

---

## 3. Context Window: Stuff vs Truncate vs Summarize

| Approach | Pros | Cons |
|----------|------|------|
| **Stuff everything** | No information loss | Expensive; hits context limits; dilutes focus |
| **Truncate oldest** | Simple; bounded cost | Loses important early context |
| **Summarize** | Preserves meaning in less space | Summarization cost; information loss; latency |
| **Hybrid** | Best of all | Complexity |

**Decision:** Hybrid with priority-based truncation:
1. System prompt — never truncate
2. Current message — never truncate  
3. Recent messages (last 3) — full text
4. RAG context — truncate after token budget
5. Older conversation — summarize

Summarization trigger: When conversation > 10 messages or > 5K tokens.

---

## 4. RAG Chunks: More vs Fewer

| Approach | Pros | Cons |
|----------|------|------|
| **Many chunks (10–20)** | Higher recall; less likely to miss relevant info | High token cost; context dilution; slower |
| **Few chunks (3–5)** | Lower cost; focused context | May miss relevant info |
| **Dynamic (based on query)** | Right-sized per query | Complexity; harder to predict cost |

**Decision:** Dynamic with sensible defaults:
- Default: 5 chunks (15K char limit)
- Expand to 10 if: query is multi-part, initial retrieval confidence low
- Reduce to 3 if: query is simple factual, high-confidence single match

Implement reranking only for queries where initial retrieval confidence < 0.7.

---

## 5. Quality Checking: Always vs Sampled vs None

| Approach | Pros | Cons |
|----------|------|------|
| **No quality check** | Fastest; cheapest | No guardrails; silent failures |
| **LLM-as-judge every response** | Best quality visibility | Doubles latency; doubles cost |
| **Sampled (10%)** | Cheap aggregate visibility | Misses individual bad responses |
| **Conditional** (check when confidence low) | Balanced; focuses effort | Confidence estimation isn't perfect |

**Decision:** Conditional judging:
- Run judge when: response confidence < 0.75, or KB exists, or high-stakes domain
- Skip judge when: conversational message, or confidence > 0.9, or cached response

Fallback to heuristics when judge unavailable or times out.

---

## 6. Retry Strategy: Aggressive vs Conservative

| Approach | Pros | Cons |
|----------|------|------|
| **No retry** | Predictable cost; fast failure | Fails on transient errors |
| **Aggressive retry** (3x, short backoff) | Handles transient issues | Cost multiplier; slow for permanent failures |
| **Conservative retry** (1x, long backoff) | Balanced | Still adds cost |
| **Smart retry** (based on error type) | Only retry when it helps | Complexity |

**Decision:** Smart retry:
- Rate limit → retry with backoff (up to 3x)
- Timeout → retry once with longer timeout
- 4xx errors → don't retry (user error or permanent)
- 5xx errors → retry once
- Parse failure → retry once with stricter prompt

Track retry rate by error type. If retry success rate for a category < 30%, stop retrying that category.

---

## 7. User Quotas: Hard vs Soft Limits

| Approach | Pros | Cons |
|----------|------|------|
| **No limits** | Best UX | Cost exposure; abuse risk |
| **Hard limits** (cut off at N) | Predictable cost | Bad UX at limit; power users frustrated |
| **Soft limits** (degrade quality) | Graceful degradation | Complex; users may not notice |
| **Usage-based pricing** | Fair; scales with value | Billing complexity; user friction |

**Decision:** Tiered soft limits:
1. **Normal usage**: Full model access
2. **Approaching limit (80%)**: Notification; prefer cached/small model
3. **At limit (100%)**: Fallback to smallest model; notify user
4. **Exceeded (110%)**: Rate limit; queue requests

For B2B: hard limits with overage billing option. For B2C: soft limits with upgrade prompts.

---

## 8. Embedding: On-Demand vs Pre-computed

| Approach | Pros | Cons |
|----------|------|------|
| **On-demand** | Fresh; no storage | Latency; repeated cost for same text |
| **Pre-computed** (all KB) | Fast retrieval; one-time cost | Storage cost; recompute on update |
| **Hybrid** (KB pre-computed, queries on-demand) | Balanced | Query embedding latency |

**Decision:** Hybrid:
- KB chunks: pre-compute embeddings on ingest/update
- User queries: compute on-demand (cache for 24h)
- Conversation history: don't embed unless needed for retrieval

Batch KB re-embedding on content changes (not real-time).

---

## 9. Model Upgrade Fallback: Automatic vs Manual

| Approach | Pros | Cons |
|----------|------|------|
| **Never upgrade** | Predictable cost | Some queries fail unnecessarily |
| **Always upgrade on failure** | Better success rate | Unpredictable cost; rewards hard queries |
| **Budget-constrained upgrade** | Balanced; controllable | Complexity; budget tracking |
| **User-triggered upgrade** | User control | Bad UX; users don't understand |

**Decision:** Budget-constrained automatic upgrade:
- Each request has a cost budget (default: $0.01)
- Start with cheapest capable model
- On quality failure, upgrade if budget remains
- Never exceed budget; return best effort with disclaimer

Track upgrade rate. If >20% of queries upgrade, routing is miscalibrated.

---

## 10. Cost Visibility: Real-time vs Batch

| Approach | Pros | Cons |
|----------|------|------|
| **Real-time dashboards** | Immediate visibility; fast reaction | Expensive compute; noisy |
| **Batch aggregation (hourly)** | Cheap; stable metrics | Delayed visibility |
| **Event-driven alerts** | Quick on anomalies; quiet otherwise | Alert fatigue risk |

**Decision:** Event-driven alerts + batch aggregation:
- Real-time: only anomaly detection (cost spike, error rate spike)
- Batch (every 15 min): cost by user, feature, chatbot
- Daily: detailed breakdown for optimization planning

Avoid real-time dashboards until scale justifies (>100K requests/day).

---

## 11. Feature P&L: Shared vs Allocated Costs

| Approach | Pros | Cons |
|----------|------|------|
| **Shared pool** | Simple accounting | Can't identify expensive features |
| **Direct allocation** | Clear feature costs | Overhead of tracking |
| **Activity-based costing** | Accurate; actionable | Complex; requires instrumentation |

**Decision:** Activity-based costing from day one:
- Tag every LLM call with feature/flow
- Aggregate to feature-level P&L weekly
- Use for roadmap prioritization (ROI per feature)

Initial overhead pays off when you need to cut costs or justify features.

---

## Summary: Default Cost Architecture

For a new AI product, start with:

| Component | Default Choice |
|-----------|----------------|
| Model routing | Rule-based (complexity score) |
| Caching | Layered (exact + semantic + template) |
| Context management | Priority-based truncation + summarize old |
| RAG | 5 chunks default, dynamic expansion |
| Quality check | Conditional (low confidence or KB exists) |
| Retry | Smart (by error type) |
| User limits | Soft limits with degradation |
| Embedding | Pre-compute KB, on-demand queries |
| Model upgrade | Budget-constrained auto |
| Visibility | Event-driven alerts + batch dashboards |
| Cost attribution | Activity-based from day one |
