# Decision Continuity — What Breaks at Scale

## 1. Idempotency Cache Growth

**Problem:** Redis stores (key, response) per request. High traffic → memory pressure; eviction of valid keys.

**Mitigations:**
- TTL: 24h max. Old keys expire.
- Key compression: hash to fixed length
- Separate cache for idempotency vs general; size limits
- Consider DB for idempotency if cache eviction causes duplicate processing

---

## 2. Handoff Payload Size

**Problem:** Full history for long conversations can exceed email/ticket API limits (e.g., 100KB).

**Mitigations:**
- Truncate to last N messages
- Summarize older messages
- Attach full history as link (portal) or separate artifact
- Compress before send

---

## 3. Conversation Table Bloat

**Problem:** Millions of conversations; queries slow; storage costs rise.

**Mitigations:**
- Partition by date
- Archive old conversations (e.g., >90 days) to cold storage
- Index on (chatbot_id, created_at, state)
- Soft delete; hard delete after retention period

---

## 4. Session Collision

**Problem:** Same session ID reused across chatbots or after long gap. Context leaks.

**Mitigations:**
- Session ID = (visitor_id, chatbot_id, origin) or similar
- Include chatbot_id in session scope
- Clear session on explicit "new conversation" action

---

## 5. Timeout Race Condition

**Problem:** User sends message at exact timeout. Two conversations created.

**Mitigations:**
- Idempotency on conversation creation
- Grace window: if last message < 1 min ago, extend timeout
- Atomic "get or create" conversation with session lock
