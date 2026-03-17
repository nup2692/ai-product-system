# Cost Architecture

A structured approach to understanding, modeling, and optimizing the unit economics of AI products. Most AI products fail at scale not because the technology doesn't work, but because the economics don't.

## Why Cost Architecture Matters

AI costs are fundamentally different from traditional software:

| Traditional SaaS | AI Product |
|------------------|------------|
| Compute scales linearly with users | Compute scales with usage intensity |
| Marginal cost near zero | Marginal cost can exceed revenue |
| Costs are predictable | Costs vary wildly by user behavior |
| Optimization = DevOps | Optimization = Product + ML + Infra |

## The Cost Hierarchy

```
                ┌─────────────────────────┐
                │   Cost per Outcome      │  ← What matters
                │   ($ per resolved case) │
                └────────────┬────────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
            ▼                ▼                ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │ Cost per     │ │ Cost per     │ │ Cost per     │
    │ Conversation │ │ Session      │ │ Task         │
    └──────────────┘ └──────────────┘ └──────────────┘
            │                │                │
            ▼                ▼                ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │ Cost per     │ │ Cost per     │ │ Cost per     │
    │ Message      │ │ LLM Call     │ │ Tool Call    │
    └──────────────┘ └──────────────┘ └──────────────┘
            │                │                │
            ▼                ▼                ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │ Cost per     │ │ Embedding    │ │ Retrieval    │
    │ Token        │ │ Cost         │ │ Cost         │
    └──────────────┘ └──────────────┘ └──────────────┘
```

**Key insight**: Optimizing low in the stack (cost per token) is easy but low impact. Optimizing high in the stack (cost per outcome) is hard but transformative.

## Core Concepts

| Concept | Definition |
|---------|------------|
| **Model routing** | Directing queries to appropriate model tier based on complexity |
| **Semantic caching** | Reusing responses for semantically similar (not just identical) queries |
| **Token efficiency** | Achieving same output quality with fewer input/output tokens |
| **Outcome-based pricing** | Pricing based on value delivered, not compute consumed |
| **Cost attribution** | Tracing costs back to features, users, and use cases |

## The 10x Cost Range Reality

The same "AI chatbot" can cost anywhere from $0.001 to $0.10 per message depending on:

| Factor | Low Cost | High Cost |
|--------|----------|-----------|
| Model tier | gpt-4o-mini ($0.15/1M tokens) | gpt-4o ($5/1M tokens) |
| Context size | 1K tokens | 128K tokens |
| RAG depth | No retrieval | 20 chunks retrieved |
| Eval overhead | None | LLM-as-judge on every response |
| Retry rate | 0% | 30% |

**PM's job**: Design the product so it can operate at the low end without sacrificing quality.

## Module Contents

| Artifact | Description |
|----------|-------------|
| [Architecture Diagram](./architecture-diagram.md) | Component flow for cost-aware AI systems |
| [Tradeoffs](./tradeoffs.md) | Key decisions affecting cost structure |
| [PM Reasoning](./pm-reasoning.md) | Product rationale for cost decisions |
| [Metrics Framework](./metrics-framework.md) | What to measure and why |
| [What Breaks at Scale](./what-breaks-at-scale.md) | Cost failure modes and mitigations |

## Quick Reference: 2024–2026 Model Pricing

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Use Case |
|-------|----------------------|------------------------|----------|
| gpt-4o | $2.50 | $10.00 | Complex reasoning, high-stakes |
| gpt-4o-mini | $0.15 | $0.60 | General purpose, high volume |
| Claude 3.5 Sonnet | $3.00 | $15.00 | Nuanced analysis, coding |
| Claude 3.5 Haiku | $0.25 | $1.25 | Fast, cost-effective |
| Gemini 1.5 Flash | $0.075 | $0.30 | Highest volume, lowest cost |
| Embeddings (ada-3-small) | $0.02 | — | RAG, semantic search |

*Prices change frequently. Build systems that adapt to price changes without code changes.*

## The Margin Equation

```
AI Gross Margin = (Revenue per User) - (AI Cost per User) - (Infra Overhead)
                  ─────────────────────────────────────────────────────────
                                    Revenue per User

Healthy AI product: >70% gross margin
Struggling:         40-70%
Unsustainable:      <40%
```

Most AI startups launching in 2024–2025 have negative unit economics. The ones that survive will have mastered cost architecture.
