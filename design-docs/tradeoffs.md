# Design Docs — Tradeoffs

## 1. Monolith vs Microservices

| Approach | Pros | Cons |
|----------|------|------|
| **Monolith** | Simple; single deploy; easy debugging | Scales as a unit; team contention |
| **Microservices** | Independent scale; team ownership | Complexity; distributed tracing; eventual consistency |

**Decision:** Start monolith. Split when: (a) team size > 5, (b) clear bounded context (e.g., analytics), (c) different scaling needs. Chat, knowledge, confidence can stay together initially.

---

## 2. Sync vs Async for Non-Critical Paths

| Approach | Pros | Cons |
|----------|------|------|
| **Sync** | Simple; immediate consistency | Blocks response |
| **Async** (queue) | Fast response; decoupled | Eventual consistency; retry logic |

**Decision:** Sync for chat response (user waits). Async for: analytics aggregation, email send, webhook, knowledge refresh. Use job queue (Bull, SQS).

---

## 3. Database: Single vs Read Replicas

| Approach | Pros | Cons |
|----------|------|------|
| **Single** | Simple; strong consistency | Read load on primary |
| **Replicas** | Scale reads; analytics offload | Replication lag; more infra |

**Decision:** Single until read QPS > 500. Then add read replica for analytics/dashboard. Chat writes stay on primary.

---

## 4. Caching Strategy

| Approach | Pros | Cons |
|----------|------|------|
| **No cache** | Simple; always fresh | DB load |
| **Cache-aside** | Control invalidation | Cache stampede risk |
| **Write-through** | Consistent | More writes |

**Decision:** Cache-aside for: idempotency, session, hot KB. TTL: 24h idempotency, 5 min KB. Invalidate KB on source update.

---

## 5. Observability: Logs vs Metrics vs Traces

| Approach | Pros | Cons |
|----------|------|------|
| **Logs only** | Full detail | Cost; hard to query |
| **Metrics** | Aggregation; alerts | Lose detail |
| **Traces** | Request flow | Overhead |

**Decision:** All three. Logs: structured JSON; sample in prod. Metrics: latency, error rate, confidence, escalation. Traces: OpenTelemetry for chat path. Start with logs + metrics; add traces when debugging distributed flows.
