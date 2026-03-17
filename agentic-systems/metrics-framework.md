# Agentic Systems — Metrics Framework

## Metric Hierarchy

```
                    ┌─────────────────────┐
                    │  Task Success Rate  │  ← North Star
                    │   (E2E completion)  │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Planning      │    │ Execution       │    │ Recovery        │
│ Accuracy      │    │ Reliability     │    │ Effectiveness   │
└───────────────┘    └─────────────────┘    └─────────────────┘
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ - Goal parse  │    │ - Tool success  │    │ - Retry success │
│ - Plan valid  │    │ - Latency       │    │ - Replan success│
│ - User edits  │    │ - Error rate    │    │ - Escalation    │
└───────────────┘    └─────────────────┘    └─────────────────┘
```

---

## North Star Metric

### Task Success Rate

**Definition**: Percentage of user-initiated tasks that reach successful completion.

```
Task Success Rate = (Tasks Completed Successfully) / (Tasks Initiated) × 100
```

**Segmentation**:
- By task type (e.g., calendar, email, data lookup)
- By complexity (single-step vs multi-step)
- By user trust level
- By autonomy mode (full auto vs supervised)

**Target**: >85% for production agent. Below 70% = not ready to ship.

---

## Planning Metrics

### 1. Goal Parse Accuracy

**Definition**: Did the agent correctly interpret user intent?

| Signal | Measurement |
|--------|-------------|
| User confirms plan | Implicit correct parse |
| User modifies plan | Parse was close but wrong |
| User abandons task | Parse likely failed |
| Explicit correction | "No, I meant..." |

```
Goal Parse Accuracy = (Plans Confirmed Without Edit) / (Plans Generated) × 100
```

**Target**: >90%. Below 80% = improve intent extraction.

### 2. Plan Validity Rate

**Definition**: Percentage of generated plans that are executable as-is.

```
Plan Validity = (Plans Executed Without Replan) / (Plans Generated) × 100
```

**Failure modes**:
- Missing required parameters
- Tool doesn't exist
- Impossible dependency order
- Exceeds resource limits

**Target**: >85%. Below 75% = planning model needs fine-tuning or better tool docs.

### 3. Plan Edit Rate

**Definition**: How often do users modify the proposed plan?

```
Plan Edit Rate = (Plans Edited by User) / (Plans Shown to User) × 100
```

**Interpretation**:
- High edit rate (>30%) = agent miscalibrated to user preferences
- Very low edit rate (<5%) = users may not be reviewing (check engagement)

---

## Execution Metrics

### 4. Tool Call Success Rate

**Definition**: Percentage of tool calls that return expected result.

```
Tool Success Rate = (Successful Tool Calls) / (Total Tool Calls) × 100
```

**Segment by**:
- Tool type (calendar, email, database, etc.)
- Error category (auth, timeout, rate limit, bad params)
- Time of day (detect API instability)

**Target**: >95% per tool. Tool below 90% = investigate integration or add retry logic.

### 5. Action Latency

**Definition**: Time from action initiation to completion.

| Latency Component | Target |
|-------------------|--------|
| Planning | <2s |
| Tool call (P50) | <1s |
| Tool call (P95) | <5s |
| Full task (simple) | <10s |
| Full task (complex) | <60s |

**Why it matters**: Users expect agents to be faster than doing it themselves. If agent is slower, value prop breaks.

### 6. Execution Error Rate

**Definition**: Percentage of actions that fail during execution.

```
Execution Error Rate = (Failed Actions) / (Attempted Actions) × 100
```

**Categorize by**:
- **Transient** (timeout, rate limit) — retry should help
- **Permanent** (bad params, auth failure) — replan needed
- **Unknown** (unexpected response) — investigate

---

## Human-in-the-Loop Metrics

### 7. Approval Rate

**Definition**: When agent proposes an action, how often does user approve?

```
Approval Rate = (Approved Actions) / (Actions Proposed for Approval) × 100
```

**Interpretation**:
- >90% = agent well-calibrated; consider auto-executing these
- 70–90% = healthy supervision
- <70% = agent proposing bad actions; tighten confidence threshold

### 8. Autonomy Utilization

**Definition**: What percentage of actions run without human approval?

```
Autonomy Utilization = (Auto-Executed Actions) / (Total Actions) × 100
```

**By user segment**:
- New users: expect low (~20%)
- Power users: expect high (~70%)
- If power users still low: friction in UX

### 9. Time-to-Approval

**Definition**: How long does user take to approve proposed action?

| Time | Interpretation |
|------|----------------|
| <30s | User is engaged and trusting |
| 30s–5min | User reviewing carefully |
| >5min | User distracted or proposal unclear |
| Timeout | User didn't see or didn't understand |

**Target**: P50 < 1 minute. Long times suggest unclear proposals.

---

## Recovery Metrics

### 10. Retry Success Rate

**Definition**: When agent retries a failed action, does it succeed?

```
Retry Success Rate = (Retries That Succeeded) / (Total Retries) × 100
```

**Target**: >70%. If below, retry logic is wasting time; fail faster.

### 11. Replan Success Rate

**Definition**: When agent replans after failure, does new plan succeed?

```
Replan Success Rate = (Replans That Led to Task Completion) / (Total Replans) × 100
```

**Target**: >60%. Below 50% = replanning isn't helping; escalate earlier.

### 12. Escalation Rate

**Definition**: Percentage of tasks that require human takeover.

```
Escalation Rate = (Tasks Escalated) / (Tasks Initiated) × 100
```

**Interpretation**:
- <5% = agent very capable
- 5–15% = healthy; complex cases need humans
- >15% = agent not ready for production; reduce scope

---

## Trust & Adoption Metrics

### 13. Trust Level Progression

**Definition**: Are users increasing their autonomy settings over time?

Track distribution of users across trust levels:
- Level 0 (approve all)
- Level 1 (approve high-risk)
- Level 2 (notify only)
- Level 3 (full auto)

**Healthy pattern**: Users migrate upward over first 30 days.

### 14. Agent vs Manual Completion

**Definition**: For tasks that can be done manually or via agent, what percentage use agent?

```
Agent Adoption = (Tasks via Agent) / (Total Tasks of Type) × 100
```

**Target**: >50% for core use cases. If users prefer manual, agent is failing.

### 15. Return Task Rate

**Definition**: For completed tasks, how often does user redo or correct?

```
Return Rate = (Tasks Re-done Within 1 Hour) / (Tasks Completed) × 100
```

**Target**: <5%. Higher suggests "successful" tasks weren't actually successful.

---

## Dashboard Structure

### Real-Time Panel
- Active tasks in progress
- Current success rate (rolling 1 hour)
- Tool health status (up/degraded/down per tool)
- Escalation queue depth

### Daily Digest
- Task success rate (trending)
- Top failure reasons
- Slowest tools (P95 latency)
- User trust level changes

### Weekly Review
- Success rate by task type
- Approval rate trends
- Autonomy utilization trends
- Recommendations: "Increase autonomy for [action type]" / "Investigate [tool]"

---

## Alerting Thresholds

| Metric | Warning | Critical |
|--------|---------|----------|
| Task success rate | <80% | <70% |
| Tool call success | <92% | <85% |
| Execution latency (P95) | >10s | >30s |
| Escalation rate | >20% | >30% |
| Approval rate | <75% | <60% |

---

## Metric-to-Action Mapping

| Observation | Likely Cause | Action |
|-------------|--------------|--------|
| Low task success, high tool success | Planning failures | Improve goal parsing; add few-shot examples |
| Low tool success for one tool | Integration issue | Debug that tool; add retry; consider fallback |
| High approval rate, low autonomy | Users trust agent but friction is high | Prompt users to increase autonomy |
| Low approval rate | Agent proposing bad actions | Tighten confidence threshold; improve calibration |
| High escalation rate | Agent scope too broad | Reduce scope; improve edge case handling |
| Long time-to-approval | Proposals unclear | Improve action explanation UX |
