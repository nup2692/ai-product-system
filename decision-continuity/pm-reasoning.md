# Decision Continuity — PM Reasoning

## Why Continuity Matters

Users expect the AI to remember. "I asked about pricing" → next message should not ask "What would you like to know?" Continuity = coherence across turns and across handoffs.

## Product Principles

1. **Seamless handoff** — Human agent should see what the AI saw. No "start from scratch."
2. **Graceful timeout** — When user returns after long gap, don't pretend nothing happened. Option to continue or start fresh.
3. **No duplicate responses** — Network retries can cause double-sends. Idempotency prevents "I already said that."

## User Stories

| User | Need | How Continuity Helps |
|------|------|----------------------|
| Visitor | Multi-turn conversation | Memory (within plan limits) keeps context |
| Support agent | Understand escalation | Full context in ticket: trigger, history, confidence |
| Product owner | Reduce repeat questions | Timeout + "Continue?" reduces fragmentation |
| Developer | Debug issues | Idempotency logs prevent confusion |

## Handoff Context Design

Human agents need:
- **What triggered it** — "User said 'speak to human'" vs "3 low-confidence answers"
- **What was discussed** — Last N messages
- **Key facts** — Order ID, email, issue type (if extractable)
- **AI's last response** — So agent doesn't repeat

## Timeout UX

- **Before timeout:** Normal conversation
- **After timeout:** "It's been a while. Start a new conversation or continue where you left off?" (if recent)
- **Very old:** Always new. Don't offer continue for 7+ day gaps.
