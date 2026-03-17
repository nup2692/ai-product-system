# Agentic Systems — Tradeoffs

## 1. Single-Agent vs Multi-Agent Architecture

| Approach | Pros | Cons |
|----------|------|------|
| **Single agent** | Simpler state; easier debugging; lower latency | Context window limits; one failure mode halts everything |
| **Multi-agent (orchestrated)** | Specialized agents per domain; parallel execution; graceful degradation | Coordination overhead; state sync complexity; harder to debug |
| **Multi-agent (autonomous)** | Agents negotiate independently; emergent capabilities | Unpredictable behavior; blame attribution hard; user trust issues |

**Decision:** Single agent with tool specialization for most use cases. Multi-agent only when domains are truly independent (e.g., "research agent" + "calendar agent" with clear boundaries). Avoid autonomous multi-agent until evaluation tooling matures.

---

## 2. Planning: Upfront vs Incremental

| Approach | Pros | Cons |
|----------|------|------|
| **Upfront planning** | Full plan visible to user; easier to approve/reject; predictable | Brittle to mid-execution changes; wasted planning if early step fails |
| **Incremental (step-by-step)** | Adapts to new information; handles uncertainty | User can't see full scope; harder to estimate completion |
| **Hybrid (plan + replan)** | Best of both; replan only when needed | Complexity; user may be confused by plan changes |

**Decision:** Hybrid. Generate upfront plan, show to user, but allow replanning after each major step. Surface replan events explicitly: "My original plan won't work because X. Here's my new approach."

---

## 3. Human-in-the-Loop: Frequency vs Friction

| Approach | Pros | Cons |
|----------|------|------|
| **Approve everything** | Maximum safety; user always in control | High friction; defeats purpose of agent |
| **Approve high-risk only** | Balances safety and efficiency | Risk assessment can be wrong |
| **Notify but don't wait** | Low friction; user can intervene if watching | Damage done before user notices |
| **Full autonomy** | Maximum efficiency | Maximum risk; user out of loop |

**Decision:** Graduated autonomy based on:
1. **Action reversibility** — Reversible actions can be more autonomous
2. **Blast radius** — Actions affecting many resources need approval
3. **User trust level** — Earned over time via successful executions
4. **Domain sensitivity** — Financial/healthcare always require approval

Default: Approve high-risk, notify medium-risk, auto-execute low-risk.

---

## 4. Tool Call: Optimistic vs Pessimistic Execution

| Approach | Pros | Cons |
|----------|------|------|
| **Optimistic** (execute, handle errors) | Fast; most calls succeed | Errors create inconsistent state |
| **Pessimistic** (validate, then execute) | Catches errors before action | Slower; validation can be stale |
| **Transactional** (execute with rollback) | Consistent state guaranteed | Not all tools support rollback; complex |

**Decision:** Optimistic for read operations; pessimistic for writes. Transactional only when tool explicitly supports it (e.g., database with transaction API). Always log pre-action state for manual rollback.

---

## 5. State Persistence: Session vs Durable

| Approach | Pros | Cons |
|----------|------|------|
| **Session-only** | Simple; no storage cost; privacy-friendly | Lose progress on disconnect; can't resume |
| **Durable (persist all)** | Full resume capability; audit trail | Storage cost; privacy concerns; stale state issues |
| **Checkpoint-based** | Resume from milestones; bounded storage | Lose work between checkpoints |

**Decision:** Checkpoint-based. Persist state after each completed subtask. Clear checkpoints after task completion (configurable retention). For sensitive domains, encrypt at rest and auto-expire.

---

## 6. Error Recovery: Retry vs Replan vs Escalate

| Approach | When to Use |
|----------|-------------|
| **Retry (same action)** | Transient failure (timeout, rate limit, network) |
| **Replan (different approach)** | Action failed due to invalid assumption |
| **Escalate (human takeover)** | Repeated failures; ambiguous situation; high stakes |

**Decision:** Retry up to 3x with exponential backoff for transient errors. Replan if error message suggests correctable issue. Escalate after 2 failed replans or if user explicitly configured "fail-safe mode."

---

## 7. Context Window: Summarize vs Truncate vs RAG

| Approach | Pros | Cons |
|----------|------|------|
| **Truncate (drop old)** | Simple; deterministic | Lose important early context |
| **Summarize** | Preserve meaning in less space | Summarization errors; latency |
| **RAG (retrieve relevant)** | Efficient for long histories | Retrieval miss = lost context |
| **Hybrid** | Best of all | Complexity |

**Decision:** Hybrid. Keep recent messages verbatim (last 5). Summarize older conversation. RAG for task-specific knowledge (tool docs, user preferences). Always keep current task state in full.

---

## 8. Tool Schema: Strict vs Flexible

| Approach | Pros | Cons |
|----------|------|------|
| **Strict schema** (typed, validated) | Predictable; catches errors early | Less adaptable; requires schema maintenance |
| **Flexible** (LLM generates freeform) | Adapts to new tools easily | Hallucinated parameters; harder to validate |

**Decision:** Strict schemas for core tools. LLM must match schema exactly. For new/experimental tools, allow flexible mode with extra validation layer. Never deploy flexible-mode tools in production without monitoring.

---

## 9. Autonomy Calibration: Static vs Dynamic

| Approach | Pros | Cons |
|----------|------|------|
| **Static** (fixed thresholds) | Predictable; easy to configure | One size doesn't fit all users/tasks |
| **Dynamic** (learned from behavior) | Adapts to user preferences | Unpredictable; hard to explain |
| **User-controlled** (explicit settings) | User agency; clear expectations | Users often don't configure; defaults matter |

**Decision:** User-controlled with smart defaults. Offer presets: "Conservative" (approve most), "Balanced" (approve high-risk), "Autonomous" (notify only). Allow per-tool overrides. Track approval rate to suggest adjustments.

---

## 10. Evaluation: End-to-End vs Component-Level

| Approach | Pros | Cons |
|----------|------|------|
| **End-to-end** (task success rate) | Measures what matters | Doesn't pinpoint failure cause |
| **Component-level** (planning, execution, recovery separately) | Actionable diagnostics | Expensive; more instrumentation |

**Decision:** Both. Track end-to-end task success rate as north star. Instrument components for debugging: planning accuracy, tool call success rate, recovery rate, escalation rate. Component metrics drive roadmap; E2E metric drives business decisions.
