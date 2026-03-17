# Evaluation Framework — What Breaks at Scale

## 1. LLM Judge Latency & Cost

**Problem:** Judge adds ~800ms and ~$0.0001 per response. At 100K messages/day, that's ~$10/day and potential queue buildup.

**Mitigations:**
- Fast-path conversational messages (greetings, thanks) skip judge
- Preferred answers skip judge (human-curated)
- Judge timeout (8s) → fallback to heuristics
- Consider sampling: judge 10–20% of traffic, use for calibration
- Cache judge results for identical (user_msg, response, kb_hash) if idempotent

---

## 2. Analytics Aggregation Backlog

**Problem:** Aggregation job processes all chatbots. As chatbot count grows, job duration exceeds schedule interval; snapshots fall behind.

**Mitigations:**
- Shard by chatbot ID; run parallel workers
- Prioritize active chatbots (messages in last 7 days)
- Incremental aggregation: only compute delta since last snapshot
- Move to event-driven: aggregate on message write (async queue) instead of full scan

---

## 3. Dashboard Query Load

**Problem:** Every dashboard view triggers API calls. Many concurrent users → DB overload.

**Mitigations:**
- Serve from pre-aggregated snapshots, not raw messages table
- Cache snapshot by (chatbot_id, date_range, granularity)
- WebSocket push on new snapshot; avoid polling
- Read replicas for analytics queries

---

## 4. Judge Failure Rate

**Problem:** Judge can fail (timeout, rate limit, parse error). At scale, 1% failure = 1K fallbacks/day. Heuristic fallback may be less accurate.

**Mitigations:**
- Retry once with exponential backoff
- Log judge failures; alert if failure rate > 2%
- A/B test: compare user satisfaction (revisions, escalations) for judge vs heuristic paths
- Circuit breaker: if judge failure rate spikes, temporarily disable judge, rely on heuristics

---

## 5. KB Context Explosion

**Problem:** Large knowledge bases exceed 15K char limit. Truncation may drop critical facts; judge could miss hallucinations.

**Mitigations:**
- Smart truncation: prioritize FAQs, policies, product info; drop less critical sections
- Chunked judge: run judge on top-K retrieved chunks only, not full KB
- Hybrid: use retrieval to select relevant KB sections before judge

---

## 6. Confidence Score Distribution Shift

**Problem:** Model updates (e.g., GPT-4o → GPT-4.1) can shift score distribution. Old thresholds may no longer apply.

**Mitigations:**
- Recalibrate thresholds after model upgrades
- Store model version with each score for analysis
- Allow per-model threshold overrides
