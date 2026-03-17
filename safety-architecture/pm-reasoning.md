# Safety Architecture — PM Reasoning

## Why Guardrails Matter

AI can be wrong, expensive, or both. Guardrails protect against:
- **Cost overruns** — Memory truncation and token caps prevent runaway usage
- **Bad UX** — Showing uncertain answers without escalation damages trust
- **Compliance** — Certain intents (refunds, billing) require human oversight

## Product Principles

1. **Graceful degradation** — When limits hit, explain why and offer upgrade path.
2. **Escalation as a feature** — Human handoff is not failure; it's the right outcome when AI can't help.
3. **Plan-based fairness** — Limits scale with what user pays. Free users get value; paid users get more.

## User Stories

| User | Need | How Safety Helps |
|------|------|------------------|
| Free user | Try before buying | Gets 150 messages, 1-turn memory; sees upgrade notice when limited |
| Support manager | Avoid AI handling refunds | Auto-escalate on "cancel", "refund", "billing issue" |
| Frustrated customer | Talk to human | "Speak to human" phrases trigger handoff; negative sentiment can too |
| Enterprise | Control cost | Custom limits; human handoff; SLA |

## When to Escalate

- **Explicit:** User says "speak to human", "talk to agent", etc.
- **Intent:** Cancellation, refund, billing, account security
- **Sentiment:** Frustrated, angry (configurable)
- **Confidence:** Below threshold, or N low-confidence responses in a row

## Upgrade Notice Philosophy

Notices should be helpful, not punitive. "You're on Free plan. Upgrade for longer responses." — clear, actionable. Avoid: "You've hit your limit. Too bad."
