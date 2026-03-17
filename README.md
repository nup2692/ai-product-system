# AI Product Systems

A structured knowledge base for building production-grade AI products. Each module covers architecture, tradeoffs, PM reasoning, metrics, and scale considerations—informed by real-world systems like [AccuChats](https://accuchats.com).

## Structure

```
ai-product-systems/
├── evaluation-framework/    # How to measure AI output quality
├── safety-architecture/     # Guardrails, escalation, content safety
├── decision-continuity/     # Conversation state, memory, handoff context
├── personalization-engine/  # Preferred answers, personality, per-user tuning
├── agentic-systems/        # Agents that take real-world actions
├── cost-architecture/      # Unit economics, model routing, cost optimization
├── case-studies/           # Real implementations (AccuChats, citation-based RAG)
└── design-docs/            # System-level architecture & patterns
```

## Each Module Includes

| Artifact | Description |
|----------|-------------|
| **Architecture diagrams** | Mermaid diagrams for component flow |
| **Tradeoffs** | Design decisions and alternatives |
| **PM reasoning** | Product rationale and user impact |
| **Metrics framework** | What to measure and why |
| **What breaks at scale** | Failure modes and mitigations |

## Quick Links

- [Evaluation Framework](./evaluation-framework/README.md) — Confidence scoring, LLM-as-judge, heuristic fallback
- [Safety Architecture](./safety-architecture/README.md) — Guardrails, intent detection, human handoff
- [Decision Continuity](./decision-continuity/README.md) — Memory truncation, conversation state
- [Personalization Engine](./personalization-engine/README.md) — Preferred answers, personality config
- [Agentic Systems](./agentic-systems/README.md) — Task decomposition, tool use, graduated autonomy
- [Cost Architecture](./cost-architecture/README.md) — Model routing, caching, unit economics
- [Case Studies](./case-studies/README.md) — AccuChats citation chatbot, knowledge compression
- [Design Docs](./design-docs/README.md) — End-to-end system architecture


