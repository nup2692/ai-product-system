# Personalization Engine — What Breaks at Scale

## 1. Preferred Answer Table Growth

**Problem:** 1000s of PAs per chatbot. Matching latency grows; embedding cost per question.

**Mitigations:**
- Index by chatbot_id; only match within chatbot
- Batch embed PAs on create/update; store vectors
- Cache (chatbot_id, question_hash) → PA result for hot questions
- Limit PAs per plan (e.g., Free: 5, Pro: 50, Enterprise: unlimited)

---

## 2. Embedding Staleness

**Problem:** PA updated but embedding not refreshed. Stale match.

**Mitigations:**
- Re-embed on PA create/update
- Version PA table; invalidate cache on version change
- Background job to re-embed if embedding model updated

---

## 3. Personality Config Proliferation

**Problem:** Many custom fields; system prompt becomes unmaintainable.

**Mitigations:**
- Keep fields minimal: name, tone, greeting, fallback, threshold
- Template-based prompt; no raw user HTML/scripts
- Validate/sanitize inputs

---

## 4. PA vs RAG Conflict

**Problem:** PA matches but is outdated. RAG has newer info. User gets wrong answer.

**Mitigations:**
- PA "last updated" timestamp; warn if old
- Optional "expires at" for time-sensitive PAs
- Allow "prefer RAG for this topic" override (advanced)
- Review PA usage quarterly; retire stale PAs

---

## 5. Match Threshold Tuning

**Problem:** 0.8 too strict → PA underused. Too loose → wrong PA matched.

**Mitigations:**
- Log (question, matched PA, score, user feedback)
- A/B test thresholds
- Per-chatbot override
- Confidence calibration: if PA matched but user escalated, lower threshold for that PA
