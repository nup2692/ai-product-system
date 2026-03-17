# Safety Architecture — What Breaks at Scale

## 1. Intent Rule Proliferation

**Problem:** More phrases → more rules. Maintenance becomes costly; overlap and conflicts.

**Mitigations:**
- Centralize rules in config; version control
- Add tests for each intent; regression suite
- Consider LLM for fuzzy matching on low-stakes intents
- Document rule ownership; review quarterly

---

## 2. Escalation Storm

**Problem:** Bug or model regression causes mass escalation. Support team overwhelmed.

**Mitigations:**
- Circuit breaker: if escalation rate > X% in 5 min, pause auto-escalation
- Queue escalation tickets; don't flood agents
- Alert on escalation rate spike
- Fallback message: "We're experiencing high volume; we'll respond within X hours"

---

## 3. Human Handoff Integration Failures

**Problem:** Email/Slack/Zendesk API fails. Escalations get lost.

**Mitigations:**
- Retry with backoff
- Dead-letter queue for failed handoffs
- Fallback: store in DB, manual export
- Health checks on integration endpoints

---

## 4. Rate Limit Thundering Herd

**Problem:** Many users hit rate limit simultaneously. All get same error; support tickets spike.

**Mitigations:**
- Return 429 with Retry-After header
- Graceful message: "You're sending messages quickly. Please wait a moment."
- Per-user rate limit; avoid global lock

---

## 5. Memory Truncation Edge Cases

**Problem:** Truncation drops critical context (e.g., user just gave order ID). Next response is wrong.

**Mitigations:**
- Prefer truncating middle of conversation; keep system prompt + recent turns
- Consider "summary" of dropped context (LLM-generated) for long conversations
- Log truncation events; analyze impact on resolution rate
