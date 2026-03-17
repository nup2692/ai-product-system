# Design Docs — What Breaks at Scale

## 1. LLM API Rate Limits

**Problem:** OpenAI/Anthropic rate limits. 429s at peak. Queue buildup.

**Mitigations:**
- Per-tenant rate limiting (queue per chatbot or user)
- Retry with exponential backoff
- Model fallback: if gpt-4o rate limited, try gpt-4o-mini
- Circuit breaker: if error rate > 10%, pause non-critical LLM calls
- Consider reserved capacity (enterprise tier)

---

## 2. Database Connection Pool

**Problem:** Connection exhaustion. 1000 concurrent requests × 100ms per query = 100 connections needed.

**Mitigations:**
- Connection pooling (PgBouncer, RDS Proxy)
- Limit connections per service instance
- Connection timeout; fail fast
- Read replicas for analytics queries

---

## 3. Cold Start (Serverless)

**Problem:** Lambda/Cloud Run cold start adds 1–3s. User sees slow first response.

**Mitigations:**
- Provisioned concurrency for chat path
- Keep-warm ping (if allowed)
- Pre-warm on deploy
- Consider long-running workers for chat (not serverless) if latency critical

---

## 4. Cache Stampede

**Problem:** KB cache expires; 1000 requests miss; 1000 DB fetches simultaneously.

**Mitigations:**
- Probabilistic early expiration (e.g., refresh at 80% TTL)
- Single-flight: lock per key; one request fetches, others wait
- Stale-while-revalidate: serve stale, refresh in background

---

## 5. Cascading Failures

**Problem:** LLM slow → request queue grows → memory → OOM → service down.

**Mitigations:**
- Timeouts at every layer (LLM, DB, external)
- Bulkheads: limit concurrent LLM calls per service
- Circuit breaker: if LLM error rate > X, fail fast
- Graceful degradation: return "Service busy; try again" instead of crash
- Load shedding: reject new requests when queue > threshold (return 503)

---

## 6. Multi-Region

**Problem:** Single region; outage in that region = full outage.

**Mitigations:**
- Multi-region deployment (when revenue justifies)
- Active-passive or active-active
- DB replication; eventual consistency for non-critical paths
- CDN for static assets; global edge for API (Cloudflare, etc.)
