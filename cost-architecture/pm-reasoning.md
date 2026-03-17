# Cost Architecture — PM Reasoning

## Why PMs Must Own Cost Architecture

In traditional SaaS, infrastructure costs are an engineering problem. In AI products, they're a product problem:

| Traditional SaaS | AI Product |
|------------------|------------|
| Costs scale predictably | Costs vary 10x based on product decisions |
| PM says "build feature X" | PM must say "build X with $Y cost constraint" |
| Engineering optimizes after launch | Optimization must be designed in |
| Margins are stable | Margins swing with model pricing, usage patterns |

**If you ship an AI feature without cost modeling, you're shipping a liability, not an asset.**

## The Unit Economics Imperative

### The Math That Kills AI Startups

```
Scenario: B2B AI assistant, $50/user/month

If cost per user per month = $45
  → Gross margin = 10%
  → Can't afford sales, support, or R&D
  → Company dies

If cost per user per month = $15
  → Gross margin = 70%
  → Healthy business

The difference? Product decisions about model routing, caching, context management.
```

### Cost Drivers the PM Controls

| PM Decision | Cost Impact |
|-------------|-------------|
| "Use GPT-4 for everything" | 10–30x higher than routing |
| "Include last 50 messages for context" | 5x higher than smart truncation |
| "Retrieve 20 chunks always" | 3x higher than dynamic retrieval |
| "Quality check every response" | 2x baseline cost |
| "No caching" | 5–10x higher than good caching |

These aren't engineering trade-offs. They're product trade-offs that PMs must understand.

## The Outcome-Based Mindset

### Reframe: Cost Per Token → Cost Per Outcome

Tokens are meaningless to users and to business value. Outcomes matter.

| Metric | Why It Matters |
|--------|----------------|
| **Cost per resolved support case** | Compares to human agent cost |
| **Cost per qualified lead** | Compares to CAC |
| **Cost per completed task** | Compares to manual effort |
| **Cost per satisfied user session** | Compares to churn prevention value |

**Example reframe:**
- Bad: "Our LLM costs are $0.002 per message"
- Good: "Our AI resolves support cases at $0.50 each vs $15 for human agents"

### Building the Outcome Model

```
Cost per Outcome = (Total AI Costs) / (Outcomes Achieved)

Where Total AI Costs =
  + LLM inference costs
  + Embedding costs
  + Retrieval/vector DB costs
  + Quality judge costs
  + Retry/fallback costs
  + Failed attempt costs (wasted compute)
```

Track both numerator and denominator. Improving outcomes is as valuable as reducing costs.

## User Segmentation by Cost Profile

Not all users cost the same. Understanding cost distribution enables:
- Pricing tiers that match value delivered
- Product changes that reduce high-cost patterns
- Identification of abuse or inefficient usage

### Typical Cost Distribution

```
┌─────────────────────────────────────────────────────────────────┐
│ User Percentile │ % of Total Cost │ Cost per User (relative)   │
├─────────────────┼─────────────────┼─────────────────────────────┤
│ Top 1%          │ 20%             │ 20x median                  │
│ Top 10%         │ 50%             │ 5x median                   │
│ Median 50%      │ 25%             │ 1x (baseline)               │
│ Bottom 50%      │ 5%              │ 0.1x median                 │
└─────────────────────────────────────────────────────────────────┘
```

**PM implications:**
- Power users (top 10%) need limits or premium pricing
- Casual users (bottom 50%) are nearly free to serve
- Cost-per-user averages are misleading; use medians and percentiles

## The Caching Opportunity

Caching is the highest-leverage cost optimization. Most AI products underinvest.

### Why AI Caching is Different

Traditional caching: Exact match only
AI caching: Semantic similarity enables ~50% hit rates

### Caching Decision Framework

| Query Type | Cache Strategy | Expected Hit Rate |
|------------|----------------|-------------------|
| FAQs ("What's your return policy?") | Exact + semantic | 80%+ |
| Lookup ("Price of Product X") | Template-based | 60%+ |
| Conversation continuations | Session-based | 40%+ |
| Analytical ("Compare X and Y") | Short TTL or no cache | 10% |
| Personal ("My orders") | Don't cache (user-specific) | 0% |

### Caching ROI Calculation

```
Monthly queries: 1,000,000
Cost per uncached query: $0.003
Cost per cache hit: $0.0001 (embedding lookup only)

At 0% hit rate: $3,000/month
At 30% hit rate: $2,100/month + $30 = $2,130 (saves $870)
At 50% hit rate: $1,500/month + $50 = $1,550 (saves $1,450)

ROI of caching investment: Often 10x+
```

## Model Routing as Product Design

### The Quality-Cost Frontier

Every query has a quality-cost curve:

```
Quality
  ↑
  │         * GPT-4
  │       *
  │     * GPT-4-mini + good prompt
  │   *
  │ * GPT-4-mini
  │* Cached
  └──────────────────────→ Cost
```

**PM's job**: Move the frontier down (same quality, lower cost) through:
- Better prompts
- Smarter retrieval
- Caching
- Model fine-tuning (if volume justifies)

### When to Use Which Model

| Scenario | Model Tier | Why |
|----------|------------|-----|
| Greeting/chitchat | Smallest | No reasoning needed |
| Simple factual lookup | Small + cache | Deterministic answer |
| Standard explanation | Small + RAG | Sufficient quality |
| Multi-step reasoning | Large | Quality gap is real |
| Ambiguous/edge case | Large + judge | Need best accuracy |
| Code generation | Specialized (if available) | Domain matters |

**Default to small, escalate on failure** — not the reverse.

## Quality Gates Without Breaking the Bank

### The Judge Dilemma

Running LLM-as-judge doubles cost. Not running it risks quality issues.

### Cost-Effective Quality Strategy

| Approach | When to Use | Cost Multiplier |
|----------|-------------|-----------------|
| No judge | Conversational, low-stakes | 1x |
| Heuristic check | Medium stakes, no KB | 1x |
| LLM judge (sample 10%) | Aggregate monitoring | 1.1x |
| LLM judge (conditional) | KB exists, confidence < 0.75 | 1.3x |
| LLM judge (always) | High-stakes (healthcare, finance) | 2x |

**Key insight**: Judge on the cases that matter, not every case. Confidence scoring makes this possible.

## Building Cost Awareness into the Team

### Metrics That Drive Behavior

Make costs visible and tied to decisions:

| Metric | Visibility | Drives |
|--------|------------|--------|
| Cost per feature | Weekly team review | Feature ROI discussion |
| Cost per user segment | Product review | Pricing, targeting |
| Cost per experiment | A/B test results | Go/no-go decisions |
| Marginal cost of changes | PR review | Cost-conscious development |

### The "Cost Impact" Field

Add to every feature spec:

```markdown
## Cost Impact Assessment

### Expected cost change:
- Per request: +$0.002 (adding judge step)
- Monthly (at current volume): +$2,400
- At 10x scale: +$24,000/month

### ROI justification:
- Reduces hallucination-related support tickets by estimated 30%
- Support ticket cost: $15 each
- Current tickets from hallucination: ~500/month
- Savings: $2,250/month

### Net: +$150/month at current scale, positive ROI at 2x scale
```

## Anti-Patterns to Avoid

| Anti-Pattern | Why It's Harmful | Better Approach |
|--------------|------------------|-----------------|
| "Use the best model for everything" | Unsustainable economics | Route by complexity |
| "We'll optimize later" | Architecture locks in costs | Design for cost from day 1 |
| "Caching is an engineering task" | Engineers don't know query patterns | PM defines cache strategy |
| "Cost per token is our metric" | Meaningless to business | Cost per outcome |
| "Power users are our best users" | They might be most expensive | Segment by value AND cost |
| "Quality at any cost" | Costs can exceed product price | Define quality floor, then optimize cost |

## The Cost-Quality Contract

Define this explicitly for your product:

```
Our product promises:
- Quality floor: >80% user satisfaction on supported use cases
- Cost ceiling: <$0.01 per interaction average
- Response time: <3s P95

When these conflict:
1. Never violate quality floor (brand damage > cost)
2. Degrade gracefully under load (smaller model > timeout)
3. Communicate limits to users (honest > silent failure)
```

## Pricing Implications

Your cost architecture determines your pricing flexibility.

### Viable Pricing Models by Cost Structure

| Cost Structure | Viable Pricing | Not Viable |
|----------------|----------------|------------|
| Low, predictable | Flat rate per user | — |
| Low average, high variance | Tiered by usage | Unlimited plans |
| High, predictable | Premium pricing | Self-serve |
| High, unpredictable | Usage-based only | Any flat rate |

**PM responsibility**: Design cost structure to enable desired pricing model, not the reverse.
