# Agentic Systems

Design patterns, tradeoffs, and PM reasoning for building AI agents that take real-world actions—beyond simple RAG chatbots.

## Why This Module Exists

The industry has shifted from "AI that answers questions" to "AI that does things." Agents book meetings, execute code, call APIs, manage workflows. This creates a fundamentally different product surface:

- **Actions are irreversible** — Wrong answers waste time; wrong actions cause damage
- **State compounds** — Each action changes the environment; errors cascade
- **Trust is earned** — Users don't grant autonomy upfront; agents must demonstrate competence

## Core Concepts

| Concept | Definition |
|---------|------------|
| **Task decomposition** | Breaking a user goal into executable subtasks |
| **Tool use** | Calling external functions (APIs, databases, file systems) |
| **Planning** | Sequencing subtasks with dependencies and conditionals |
| **Human-in-the-loop (HITL)** | Pausing execution to request user confirmation |
| **Graduated autonomy** | Agent earns more independence as confidence and track record improve |

## Key Differentiator: Graduated Autonomy

Most agent frameworks are binary: full autonomy or full manual control. A PM-led design uses **graduated autonomy**—the same mental model as confidence thresholds in evaluation:

| Confidence Band | Agent Behavior |
|-----------------|----------------|
| High (≥0.85) | Execute without confirmation |
| Medium (0.6–0.85) | Execute with notification ("I did X") |
| Low (0.4–0.6) | Propose action, wait for approval |
| Very low (<0.4) | Refuse to act; escalate to human |

## Module Contents

| Artifact | Description |
|----------|-------------|
| [Architecture Diagram](./architecture-diagram.md) | Component flow for agent execution |
| [Tradeoffs](./tradeoffs.md) | Key design decisions and alternatives |
| [PM Reasoning](./pm-reasoning.md) | Product rationale and user impact |
| [Metrics Framework](./metrics-framework.md) | What to measure and why |
| [What Breaks at Scale](./what-breaks-at-scale.md) | Failure modes and mitigations |

## When to Build an Agent vs a Chatbot

| Signal | Chatbot | Agent |
|--------|---------|-------|
| User intent | "Tell me about X" | "Do X for me" |
| Output | Information | State change |
| Failure mode | Wrong answer | Wrong action |
| Undo cost | Low (user ignores) | High (requires reversal) |
| Trust model | Verify by reading | Verify by auditing |

If the user's core job-to-be-done is **getting something done** (not just getting information), you need an agent.
