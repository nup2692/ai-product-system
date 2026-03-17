# Agentic Systems — PM Reasoning

## The Fundamental Shift

Chatbots answer questions. Agents take actions. This isn't a feature difference—it's a category difference that changes everything:

| Dimension | Chatbot | Agent |
|-----------|---------|-------|
| Failure cost | User wastes time | User suffers real consequence |
| Trust model | "Is this answer correct?" | "Should I let this run?" |
| Success metric | Answer quality | Task completion |
| User mental model | "Ask and verify" | "Delegate and audit" |

## Why Graduated Autonomy is the Right Framework

Most agent products offer binary control: full auto or full manual. Users don't want either extreme:
- **Full auto**: Too scary—"What if it books the wrong flight?"
- **Full manual**: Too tedious—"Why bother if I have to approve every click?"

**Graduated autonomy** solves this by letting the agent earn trust:

1. **Start conservative** — New users see every action proposed
2. **Track success** — Agent logs what it did, whether it worked
3. **Earn autonomy** — After N successful actions of type X, auto-execute X
4. **Preserve override** — User can always tighten control

This mirrors how humans delegate: you don't give a new employee your credit card on day one.

## User Stories

| User | Goal | How Agent Design Serves Them |
|------|------|------------------------------|
| **Busy executive** | "Handle my inbox while I'm in meetings" | Agent triages, drafts replies, flags urgent—executes low-risk, proposes high-risk |
| **Support manager** | "Resolve tier-1 tickets automatically" | Agent handles known issues autonomously, escalates novel problems |
| **Developer** | "Keep my dependencies updated" | Agent proposes PRs for minor updates, requires approval for majors |
| **Operations lead** | "Monitor and respond to alerts" | Agent runs playbooks for known alerts, pages human for unknowns |

## The Trust Ladder

Users don't trust agents immediately. Product design must accommodate the trust-building journey:

```
Level 0: Skeptic       → "Show me everything before you do it"
Level 1: Observer      → "Do it, but tell me what you did"
Level 2: Delegator     → "Handle routine stuff, check with me on exceptions"
Level 3: Full delegate → "Just handle it, I'll audit weekly"
```

**PM implication**: Default new users to Level 0. Make it trivially easy to approve actions. Surface success rate. Prompt users to increase autonomy when track record is strong.

## When to Pause and Ask vs When to Act

The hardest PM decision in agent design: what requires human approval?

| Ask | Act |
|-----|-----|
| Irreversible actions (delete, send, pay) | Reversible actions (draft, stage, preview) |
| Ambiguous user intent | Clear, unambiguous request |
| First time doing this action type | Repeated pattern with prior approvals |
| High-stakes outcome | Low-stakes outcome |
| External-facing (affects others) | Internal-only (affects user) |

**Rule of thumb**: When in doubt, ask. Users forgive pausing; they don't forgive acting wrongly.

## Handling Agent Mistakes

Agents will fail. The product question is: how do you fail gracefully?

### Failure Taxonomy

| Failure Type | Example | User Experience |
|--------------|---------|-----------------|
| **Planning failure** | Agent misunderstood the goal | "I thought you wanted X. Did you mean Y?" |
| **Execution failure** | Tool call failed | "I couldn't complete this step because [reason]. Here's what I recommend." |
| **Partial success** | 3 of 5 subtasks done | "I completed A, B, C but couldn't do D, E. Want me to retry or hand off?" |
| **Silent failure** | Action succeeded but wrong | Hardest case—requires outcome verification |

### Recovery UX Principles

1. **Admit uncertainty** — "I'm not confident this worked correctly"
2. **Show evidence** — "Here's what I saw after the action"
3. **Offer options** — "I can retry, try differently, or hand this to you"
4. **Never hide failures** — Users must trust the audit trail

## The "Undo" Problem

Unlike chatbots, agents change the world. Undo is not always possible.

| Action Type | Undo Strategy |
|-------------|---------------|
| **CRUD on user data** | Soft delete; version history |
| **External API calls** | Compensating transaction if supported |
| **Sent messages** | Can't undo; warn before sending |
| **Financial transactions** | Reversal API if available; otherwise manual |
| **Physical world** (IoT, robotics) | Often impossible; require extra confirmation |

**PM decision**: For any action type, define the rollback plan before shipping. If no rollback exists, require explicit confirmation.

## Metrics That Matter

| Metric | Why It Matters |
|--------|----------------|
| **Task completion rate** | North star—did the agent achieve the goal? |
| **Autonomy utilization** | Are users letting the agent act, or approving everything? |
| **Approval rate** | When agent proposes, how often does user approve? (Low = bad calibration) |
| **Escalation rate** | How often does agent give up? (High = capability gap) |
| **Time to completion** | Agent should be faster than manual; if not, why bother? |
| **Error rate by action type** | Which tools/actions fail most? (Roadmap input) |
| **Trust level progression** | Are users moving up the trust ladder over time? |

## Competitive Moat

Agent products compete on:

1. **Reliability** — Does it actually complete tasks correctly?
2. **Coverage** — What actions can it take? (tool/integration breadth)
3. **Trust UX** — How easy is it to oversee without micromanaging?
4. **Recovery** — When it fails, how gracefully does it recover?

Most competitors focus on (1) and (2). Investing in (3) and (4) is the differentiation opportunity—users stay with agents they trust, even if competitors have more features.

## Anti-Patterns to Avoid

| Anti-Pattern | Why It's Bad | Better Approach |
|--------------|--------------|-----------------|
| "Set and forget" marketing | Sets wrong expectations; users will be disappointed | "Supervised autonomy" framing |
| Hiding failures | Destroys trust when discovered | Transparent failure reporting |
| All-or-nothing autonomy | Scares cautious users; frustrates power users | Graduated, per-action-type controls |
| No audit trail | User can't verify what happened | Immutable action log with timestamps |
| Optimizing for demo | Agent looks smart but fails in edge cases | Optimize for boring reliability |
