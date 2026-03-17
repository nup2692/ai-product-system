# Design Docs — PM Reasoning

## Product Vision

Build AI products that users **trust**. Trust comes from:
- **Transparency** — Citations, confidence, disclaimers
- **Control** — Preferred answers, human handoff
- **Improvement** — Analytics, revision feedback, knowledge health

## Design Principles

1. **Accuracy over speed** — Better to add 500ms for confidence check than to return wrong answer fast.
2. **Graceful degradation** — When limits hit or services fail, explain and offer path forward.
3. **Human-in-the-loop** — Escalation is never failure; it's the right outcome when AI can't help.
4. **Cost-aware** — Fast paths, heuristics, batching. Don't run expensive LLM on every path.

## Cross-Module Priorities

| Module | Priority | Rationale |
|--------|----------|-----------|
| Evaluation | P0 | Without confidence, we can't trust or escalate |
| Safety | P0 | Guardrails protect cost and UX |
| Decision Continuity | P1 | Handoff context; idempotency |
| Personalization | P1 | Preferred answers; brand voice |
| Case Studies | P2 | Learn from production |

## User-Centric Design

- **Visitor:** Sees answer, citations, disclaimer when uncertain, "Talk to human" when needed
- **Builder:** Dashboard with insights, recommended actions, knowledge health
- **Support agent:** Full context on handoff; no "start from scratch"

## Technical Debt Tolerance

- **Low:** Auth, payments, data integrity
- **Medium:** Analytics lag, cache invalidation
- **High:** UI polish, edge case handling

Pay down debt when it blocks velocity or causes user trust issues.
