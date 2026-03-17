# Cost Architecture — What Breaks at Scale

## Overview

AI cost problems don't appear in development or even in early production. They emerge at scale when usage patterns, edge cases, and infrastructure limits compound. This document covers cost failure modes that only manifest at scale.

---

## 1. Power User Cost Explosion

### What Happens
A small percentage of users consume a disproportionate share of resources, destroying unit economics.

### Scale Math
```
1,000 users at $10/month = $10,000 MRR

Normal distribution assumption:
- Average cost per user: $4/month
- Total cost: $4,000/month
- Margin: 60% ✓

Reality at scale:
- Top 1% (10 users) cost $100/month each = $1,000
- Top 10% (100 users) cost $20/month each = $2,000
- Remaining 90% (900 users) cost $2/month each = $1,800
- Total: $4,800/month
- But: Those 10 power users are 25% of your cost!
```

### Failure Modes
- Power users are often churned last (they love the product)
- They're often vocal advocates, so you hesitate to limit them
- They set cost expectations that break economics
- Pricing tiers don't account for cost distribution

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Usage-based pricing component** | Heavy users pay for heavy use |
| **Soft throttling** | Degrade to smaller models at quota |
| **Feature limits** | Advanced features only on higher tiers |
| **Cost visibility** | Show users their usage (creates self-moderation) |
| **Power user segmentation** | Special tier with appropriate pricing |

### Monitoring
- Cost per user distribution (P50, P90, P99)
- Alert when P99/P50 ratio exceeds 20x
- Track power user growth rate vs overall growth

---

## 2. Context Bloat

### What Happens
As users engage more deeply, conversations grow longer, context windows fill up, and costs increase linearly while value plateaus.

### Scale Math
```
Early user: 
- 5 messages average
- 2,000 tokens per conversation
- $0.003 per conversation

Engaged user after 6 months:
- 50 messages average (10x)
- 25,000 tokens per conversation
- $0.04 per conversation (13x cost)

Value delivered: Maybe 2x more
Cost: 13x more
```

### Failure Modes
- No conversation limits
- History included without summarization
- RAG context added on top of long history
- System prompts repeated in full every turn
- No session boundaries (single infinite conversation)

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Aggressive summarization** | Summarize after every 10 messages |
| **Session boundaries** | New topic = new session (reset context) |
| **Sliding window** | Only last N messages in full |
| **Token budget enforcement** | Hard cap on input tokens per request |
| **Context priority** | Truncate low-priority content first |

### Monitoring
- Average input tokens per request (trending)
- Cost per message vs message number in conversation
- Summarization trigger rate

---

## 3. Cache Poisoning / Staleness

### What Happens
Cached responses become stale or incorrect, serving wrong answers at scale.

### Failure Modes
- Knowledge base updated but cache not invalidated
- Cached response was correct at time but product changed
- Semantic cache returns "similar" answer that's actually wrong
- Template cache fills slots incorrectly
- User-specific data cached and served to wrong user

### Scale Impact
At low scale, cache issues are noticed and fixed quickly.
At high scale, wrong answers serve to thousands before detection.

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Cache invalidation on KB update** | Hash KB content; invalidate when changed |
| **Short TTLs for volatile content** | Product info: 1h; policies: 4h; evergreen: 24h |
| **Per-user cache isolation** | Never share user-specific cached content |
| **Similarity threshold tuning** | Tighten semantic match threshold (0.95 → 0.97) |
| **Cache monitoring** | Sample cached responses for quality |

### Monitoring
- Quality score of cached vs non-cached responses
- Cache hit quality degradation over time
- User complaints correlated with cache hits
- Time since last cache invalidation per content type

---

## 4. Model Price Changes

### What Happens
Model providers change pricing (up or down), sometimes dramatically, breaking your cost models.

### Historical Examples
- OpenAI price cuts: 50–75% reductions over 2023–2024
- Anthropic price increases for specific features
- Context length pricing changes (longer = sometimes cheaper per token)
- New model tiers that obsolete your routing logic

### Failure Modes
- Margins collapse overnight (price increase)
- Competitors gain advantage (you didn't adopt price cut)
- Routing logic assumes old pricing (sends to wrong model)
- Budget forecasts become invalid

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Price abstraction layer** | Centralized pricing config, not hardcoded |
| **Automated alerts on price changes** | Monitor provider announcements |
| **Multi-provider strategy** | Don't depend on single provider |
| **Margin buffers** | Build 15–20% margin buffer for price volatility |
| **Routing recalibration process** | Quarterly review of model selection logic |

### Monitoring
- Effective cost per token vs provider list price
- Weekly cost variance unexplained by volume
- Margin trends

---

## 5. Token Inflation

### What Happens
Prompts grow over time as features are added, each one "just a few more tokens."

### Scale Math
```
V1 system prompt: 200 tokens
V2 (add safety): 350 tokens  
V3 (add personality): 500 tokens
V4 (add few-shot examples): 1,200 tokens
V5 (add tool definitions): 2,000 tokens

Cost per request increased 10x from V1 to V5.
```

### Failure Modes
- No prompt token budget
- Features added without removing old content
- Few-shot examples added "just in case"
- Verbose instructions that could be compressed
- Tool definitions included even when not needed

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Prompt token budget** | Max 500 tokens system prompt; audit to maintain |
| **Conditional inclusion** | Only include tool definitions when relevant |
| **Prompt compression** | Regular reviews to compress verbose instructions |
| **A/B test prompt changes** | Verify shorter prompt maintains quality |
| **Prompt versioning** | Track token count per version |

### Monitoring
- System prompt token count (trending over releases)
- Average input tokens over time (should not grow without reason)
- Prompt component breakdown (what's taking space?)

---

## 6. Runaway Retries

### What Happens
Transient failures trigger retries, which pile up during outages, creating cost spikes and cascading failures.

### Scale Math
```
Normal: 100,000 requests/hour, 2% retry rate = 2,000 retries
Outage: 100,000 requests/hour, all fail, 3x retry = 300,000 retries
Cost: 3x baseline just from retries
Plus: Retries congest recovery, extending outage
```

### Failure Modes
- No retry budget per request
- No circuit breaker
- Retries don't back off (immediate retry storms)
- Failed requests still charged (tokens processed before failure)
- Retries of non-retriable errors (4xx)

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Retry budget** | Max 2 retries per request |
| **Exponential backoff** | 1s, 2s, 4s delays |
| **Circuit breaker** | Stop retries when failure rate >50% |
| **Error classification** | Only retry 5xx and timeouts, not 4xx |
| **Request timeout** | Kill requests before excessive token generation |

### Monitoring
- Retry rate by error type
- Retry success rate (if <30%, stop retrying that type)
- Cost during incidents vs baseline
- Circuit breaker trigger frequency

---

## 7. Feature Creep Cost Accumulation

### What Happens
Each new feature adds cost. No feature is ever removed. Cumulative cost grows faster than cumulative value.

### Pattern
```
Feature 1: Core chat ($0.002 per request)
Feature 2: Add RAG (+$0.001)
Feature 3: Add quality judge (+$0.0015)
Feature 4: Add personalization (+$0.0005)
Feature 5: Add multi-language (+$0.0008)
Feature 6: Add summarization (+$0.001)

Total: $0.007 per request (3.5x original)

But: Only 20% of users use Features 4–6
Cost: 100% of requests pay for Features 4–6
```

### Failure Modes
- Features always added, rarely removed
- No feature-level cost attribution
- Features enabled by default
- No A/B testing of feature ROI
- Sunset process doesn't exist

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Feature flags** | All features toggleable |
| **Feature-level costing** | Attribute costs to features in logs |
| **Opt-in expensive features** | Don't enable by default |
| **Quarterly feature audit** | Review usage vs cost per feature |
| **Sunset criteria** | Define when feature should be removed |

### Monitoring
- Cost by feature (weekly breakdown)
- Feature usage rate vs cost impact
- Features with <10% usage and >10% cost contribution

---

## 8. Multi-Tenancy Cost Isolation Failures

### What Happens
One tenant's usage affects costs attributed to others, or cost limits don't isolate properly.

### Failure Modes
- Noisy neighbor saturates shared rate limits
- Cost attributed to wrong tenant (logging bug)
- Tenant-level budget not enforced (shared pool depleted)
- Premium tenant gets degraded service due to free tier load
- Quota reset timing exploited (spam at reset)

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Per-tenant rate limits** | Separate quotas, not shared pool |
| **Cost attribution tags** | Tenant ID on every request |
| **Budget enforcement at edge** | Reject before processing, not after |
| **Priority queues** | Premium tenants get priority |
| **Rolling quotas** | Not cliff-edge resets |

### Monitoring
- Cost by tenant (detect anomalies)
- Rate limit hits by tenant
- Cross-tenant cost attribution errors
- Queue wait time by tenant tier

---

## 9. Embedding Cost Explosion

### What Happens
Embedding costs seem trivial per-request but scale nonlinearly with knowledge base size and query volume.

### Scale Math
```
Small KB: 10,000 documents × 500 tokens = 5M tokens
Embedding cost: $0.10 (one-time)

Large KB: 1,000,000 documents × 500 tokens = 500M tokens
Embedding cost: $10.00 (one-time)
Re-embedding on updates: $10.00 per full refresh

Query volume: 1M queries/month × 100 tokens = 100M tokens
Query embedding cost: $2.00/month

But if you re-embed queries (no caching): $20/month
```

### Failure Modes
- Re-embedding on every content update (not incremental)
- No query embedding cache
- Embedding entire documents (not just relevant chunks)
- Using expensive embedding model when cheap one suffices
- Embedding unused content (e.g., internal docs never queried)

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Incremental embedding** | Only embed changed content |
| **Query embedding cache** | Cache query embeddings (24h TTL) |
| **Embedding model selection** | ada-small for most; ada-large only when needed |
| **Content pruning** | Don't embed content that's never retrieved |
| **Batch embedding** | Batch KB updates, embed in bulk |

### Monitoring
- Embedding cost as % of total
- Embedding API calls per query (should be ≤1)
- KB size vs embedding cost ratio

---

## 10. Over-Engineering Quality Checks

### What Happens
Quality assurance mechanisms (judges, validators, multiple models) multiply costs beyond value delivered.

### Pattern
```
Paranoid pipeline:
1. Generate with small model: $0.001
2. Quality check with large model: $0.005
3. Hallucination check with judge: $0.003
4. Safety filter: $0.001
5. Confidence scoring: $0.002

Total: $0.012 (12x generation cost)

Reality: 95% of responses need none of these checks
```

### Failure Modes
- All checks run on all responses
- Checks run sequentially (latency + cost)
- Check models larger than generation model
- Redundant checks (multiple filters catching same issues)
- Checks on cached responses (already validated)

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Conditional checks** | Only when confidence low or domain sensitive |
| **Skip on cache hit** | Cached responses already validated |
| **Lightweight first** | Heuristics before LLM checks |
| **Parallel checks** | Run simultaneously when needed |
| **Check model sizing** | Judge can be smaller than generator |

### Monitoring
- Quality check cost as % of total
- Check trigger rate (should be <30% for healthy routing)
- Quality check value-add (issues caught vs checks run)

---

## Summary: The Scale Cost Checklist

Before scaling, verify mitigations for:

- [ ] Power user cost limits and appropriate pricing
- [ ] Context window management and summarization
- [ ] Cache invalidation and freshness
- [ ] Price change resilience and multi-provider strategy
- [ ] Prompt token budgets and regular audits
- [ ] Retry budgets and circuit breakers
- [ ] Feature-level cost attribution and sunset process
- [ ] Multi-tenant cost isolation
- [ ] Embedding cost optimization
- [ ] Quality check efficiency

---

## The 10x Scale Test

Before claiming "ready for scale," simulate:

1. **10x current volume** — Does cost scale linearly or worse?
2. **10x conversation length** — Does context management hold?
3. **10x power user intensity** — Do limits work?
4. **Provider outage** — Does retry logic stay bounded?
5. **Price increase** — Is there margin buffer?

If any of these break your economics, fix before scaling.
