# Agentic Systems — What Breaks at Scale

## Overview

Agents that work perfectly in demos fail spectacularly in production. This document covers failure modes that only appear at scale—when real users, real edge cases, and real infrastructure constraints meet your agent.

---

## 1. Context Window Exhaustion

### What Happens
Long tasks accumulate context: conversation history, tool results, intermediate state. Eventually you hit the model's context limit mid-task.

### Failure Modes
- Agent "forgets" earlier task context
- Repeated actions (agent doesn't remember it already did this)
- Contradictory decisions (agent disagrees with its past self)
- Hard crash if context exceeds limit without graceful handling

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Aggressive summarization** | After each subtask, summarize and discard verbose tool outputs |
| **Sliding window** | Keep last N messages verbatim; summarize older |
| **State extraction** | Maintain explicit task state object separate from conversation |
| **Task decomposition** | Break mega-tasks into independent sub-agents with fresh context |

### Monitoring
- Track context utilization (tokens used / limit)
- Alert when >80% of context consumed mid-task
- Log tasks that hit context limit

---

## 2. Cascading Failures

### What Happens
Agent fails on step 3, retries, fails again, and keeps going—causing damage with each attempt. Or: one failed step corrupts state for subsequent steps.

### Failure Modes
- Agent creates 47 duplicate calendar events while retrying
- Partial execution leaves data in inconsistent state
- Retry loops that never terminate (agent stuck in infinite replan)
- Cost explosion from runaway retries

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Idempotency** | Design tool calls to be safely repeatable (use idempotency keys) |
| **Retry budgets** | Max 3 retries per step; max 2 replans per task |
| **State checkpoints** | Before each action, save rollback point |
| **Circuit breakers** | After N consecutive failures, halt and escalate |
| **Blast radius limits** | Cap how many resources one task can affect |

### Monitoring
- Track retry count per task
- Alert on tasks exceeding retry budget
- Dashboard: "runaway tasks" (>10 actions for what should be simple)

---

## 3. Tool Rate Limits & Quotas

### What Happens
External APIs have rate limits. At scale, your agent fleet saturates them.

### Failure Modes
- Widespread tool failures during peak usage
- Some users succeed, others fail (unfair resource distribution)
- Retry storms make congestion worse
- Third-party API bills spike unexpectedly

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Per-tool rate limiting** | Track calls per minute; queue when approaching limit |
| **Fair queuing** | Round-robin across users, not FIFO |
| **Backpressure** | When queue builds, inform user of delay |
| **Caching** | Cache read-only tool results (calendar availability, user lookups) |
| **Graceful degradation** | If tool unavailable, offer alternative or manual path |

### Monitoring
- Rate limit hits per tool per hour
- Queue depth and wait times
- Per-user fairness metrics

---

## 4. State Synchronization Failures

### What Happens
Agent assumes state X, but external world is in state Y. Agent's actions make things worse.

### Failure Modes
- Agent deletes "draft" email that user already sent
- Agent schedules meeting in slot that was just booked
- Agent uses stale data to make decisions
- Race conditions between parallel agent actions

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Optimistic locking** | Check version/timestamp before write; fail if changed |
| **Refresh before act** | Re-fetch state immediately before destructive actions |
| **Conflict detection** | Compare expected vs actual state; halt if mismatch |
| **Serialization** | For critical resources, queue actions rather than parallelize |

### Monitoring
- Conflict rate (actions that failed due to state mismatch)
- Stale state incidents
- Time since last state refresh when action taken

---

## 5. Ambiguous Intent at Scale

### What Happens
Edge cases that were rare in testing become common at scale. "Book meeting with John" is unambiguous in a 5-person company, ambiguous in a 5,000-person company.

### Failure Modes
- Agent picks wrong "John" consistently
- User corrections pile up, eroding trust
- Agent overfits to majority case, fails on minorities
- Different users have different defaults (9am meeting = 9am local, but whose timezone?)

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Disambiguation prompts** | When ambiguity detected, ask before acting |
| **User preference learning** | Track which "John" this user usually means |
| **Explicit defaults** | Force users to set timezone, default calendar, etc. |
| **Confidence-gated autonomy** | Ambiguous intent = lower confidence = more likely to ask |

### Monitoring
- Disambiguation prompt rate (how often does agent need to ask?)
- Correction rate after agent guessed
- Preference learning accuracy (did learned preference predict correctly?)

---

## 6. Latency Accumulation

### What Happens
Each LLM call adds latency. Multi-step tasks chain many calls. Users wait 30+ seconds for "quick" tasks.

### Failure Modes
- Users abandon tasks mid-execution
- Timeouts kill tasks before completion
- Perceived speed worse than manual (defeats purpose)
- Infrastructure costs spike with long-running processes

### Scale Math
```
Simple task:  2 LLM calls × 1s = 2s        ✓
Complex task: 10 LLM calls × 1s = 10s      borderline
With retries: 15 LLM calls × 1s = 15s      users leave
With planning: 20 LLM calls × 1.5s = 30s   unacceptable
```

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Parallelization** | Independent subtasks run simultaneously |
| **Streaming** | Show progress as it happens, not just final result |
| **Speculative execution** | Start likely next steps while waiting for approval |
| **Caching** | Cache planning patterns for common task types |
| **Smaller models for simple steps** | Use fast model for parsing, big model for reasoning |

### Monitoring
- End-to-end task latency (P50, P95, P99)
- Latency by task type
- Abandonment rate by latency bucket
- LLM calls per task distribution

---

## 7. Security & Permission Escalation

### What Happens
Agent has access to powerful tools. Malicious or confused users try to weaponize it.

### Failure Modes
- User prompt-injects agent to access others' data
- Agent exposes sensitive info in explanations
- Permission checks at task start don't cover mid-task changes
- Agent credentials leaked or misused

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Least privilege** | Agent tokens only have access they need, nothing more |
| **Per-action auth** | Validate permissions before each tool call, not just at start |
| **Output sanitization** | Scrub sensitive fields from agent explanations |
| **Prompt injection defense** | Separate user input from system prompts; validate tool params |
| **Audit logging** | Immutable log of all actions with user attribution |

### Monitoring
- Permission denied rate (healthy = low but non-zero)
- Anomaly detection on action patterns
- Audit log review for suspicious behavior

---

## 8. Cost Explosion

### What Happens
Agents are expensive: LLM calls + tool calls + storage + compute. At scale, costs grow nonlinearly.

### Failure Modes
- $10/user/month product costs $50/user/month to run
- Power users consume 100x resources of normal users
- Runaway tasks burn budget (infinite loops, excessive retries)
- Model upgrades silently increase costs

### Scale Math
```
Per task (simple):
  - 2 LLM calls × $0.001 = $0.002
  - 3 tool calls × $0.0001 = $0.0003
  - Total: ~$0.0023

Per user (10 tasks/day):
  - Daily: $0.023
  - Monthly: $0.70

At 100K users: $70,000/month just for agent ops
```

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Cost budgets per task** | Cap LLM calls per task; cap $ per task |
| **User quotas** | X tasks/day free; overage requires upgrade |
| **Model routing** | Use cheap model for simple parsing; expensive for reasoning |
| **Caching** | Don't re-plan identical tasks |
| **Runaway detection** | Kill tasks exceeding expected call count |

### Monitoring
- Cost per task (distribution, not just average)
- Cost per user (identify power users)
- Daily/weekly cost trends
- Cost by model tier
- Cost anomaly alerts

---

## 9. Evaluation Drift

### What Happens
Your evals were built for launch behavior. Agent capabilities and usage patterns shift. Evals stop catching real failures.

### Failure Modes
- New failure modes not covered by existing evals
- Eval metrics green while user complaints rise
- Model updates pass evals but break production
- Eval dataset becomes stale / gaming by model

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Continuous eval updates** | Add new eval cases from production failures |
| **User feedback loop** | Corrections → new eval cases |
| **Shadow testing** | Run new models in shadow mode before promotion |
| **Diverse eval sets** | Cover edge cases, not just happy path |
| **Eval versioning** | Track eval changes; attribute metric changes to code vs eval changes |

### Monitoring
- Eval accuracy vs production success rate (should correlate)
- Time since eval set was last updated
- Coverage of eval cases by task type

---

## 10. Multi-Tenancy Isolation

### What Happens
One customer's agent activity affects another's.

### Failure Modes
- Noisy neighbor: power user saturates shared resources
- Data leakage: agent accidentally surfaces other tenant's info
- Model poisoning: one tenant's fine-tuning affects others
- Availability: one tenant's outage cascades

### Mitigations
| Strategy | Implementation |
|----------|----------------|
| **Resource isolation** | Per-tenant rate limits; separate queues |
| **Data isolation** | Tenant ID in all queries; row-level security |
| **Model isolation** | Per-tenant adapters if fine-tuning; or shared base only |
| **Failure isolation** | Circuit breakers per tenant |

### Monitoring
- Resource usage by tenant
- Cross-tenant access attempts (should be zero)
- Per-tenant availability and latency

---

## Summary: The Scale Checklist

Before shipping an agent to production, verify mitigations for:

- [ ] Context window management
- [ ] Retry/replan limits with circuit breakers
- [ ] Tool rate limiting and fair queuing
- [ ] State synchronization and conflict handling
- [ ] Intent disambiguation at scale
- [ ] Latency budget with parallelization
- [ ] Security and permission checks per action
- [ ] Cost budgets and anomaly detection
- [ ] Eval coverage and continuous updates
- [ ] Multi-tenant isolation
