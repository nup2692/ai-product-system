# Decision Continuity — Tradeoffs

## 1. Session Identity: Anonymous vs Identified

| Approach | Pros | Cons |
|----------|------|------|
| **Anonymous** (session cookie only) | No signup; low friction | Can't resume across devices; no personalization |
| **Identified** (email, user ID) | Cross-device; personalization; analytics | Requires capture; privacy |

**Decision:** Support both. Anonymous by default; lead capture can attach email. Session ID persists conversation for anonymous users.

---

## 2. Conversation Timeout

| Approach | Pros | Cons |
|----------|------|------|
| **Short** (15 min) | Fresh context; lower cost | User returns to "new" conversation |
| **Long** (24–48 hr) | Feels continuous | Stale context; AI may reference old topics |
| **Configurable** | Flexibility | Complexity |

**Decision:** Configurable per chatbot. Default 30 min. After timeout, new conversation; optionally show "Continue previous?" if recent.

---

## 3. Handoff Context: Full vs Summary

| Approach | Pros | Cons |
|----------|------|------|
| **Full history** | Complete context for agent | Long; may exceed email/ticket limits |
| **Summary** | Concise; fits anywhere | May lose nuance |
| **Hybrid** | Summary + last N messages | Balance |

**Decision:** Hybrid. Include: escalation trigger, last 5–10 messages, key entities (if extracted). Full history available in portal.

---

## 4. Memory: Sliding Window vs Summarization

| Approach | Pros | Cons |
|----------|------|------|
| **Sliding window** | Simple; deterministic | Drops old context entirely |
| **Summarization** | Preserves themes | Extra LLM call; cost; can drift |
| **Hierarchical** (summary + recent) | Best of both | Most complex |

**Decision:** Sliding window for now. Summarization for long conversations (e.g., >20 turns) is a future enhancement.

---

## 5. Idempotency: Cache vs DB

| Approach | Pros | Cons |
|----------|------|------|
| **Redis/cache** | Fast; TTL support | Volatile; not durable |
| **DB** | Durable; queryable | Slower; more storage |

**Decision:** Cache (Redis) with 24h TTL. DB fallback for audit. Idempotency key = hash(chatbotId, sessionId, message).
