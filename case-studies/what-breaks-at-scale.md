# Case Studies — What Breaks at Scale

## 1. Knowledge Base Size (AccuChats)

**Problem:** Large sites (1000+ pages). Scraping slow; KB exceeds limits; judge context truncation.

**Mitigations:**
- Sitemap prioritization; crawl important pages first
- Character limit per source (75K–5M by plan)
- Chunked processing; incremental updates
- Consider hybrid: compression for core + vectors for long-tail

---

## 2. Scraping Rate Limits

**Problem:** Aggressive crawl → blocked by target site; 429s.

**Mitigations:**
- Respect robots.txt; rate limit requests
- Exponential backoff on 429
- User-configurable delay between requests
- Queue-based; don't block UI

---

## 3. Multi-Tenant Isolation

**Problem:** 1000s of chatbots; one bug can affect all. Noisy neighbor (one user's traffic spikes).

**Mitigations:**
- Plan-based rate limits per chatbot
- Isolate expensive operations (scraping, aggregation)
- Circuit breakers per tenant
- Separate queues by plan tier

---

## 4. Citation Source Availability

**Problem:** Source URL 404; moved; deleted. Citation link broken.

**Mitigations:**
- Store snapshot or hash at index time; fallback to cached content
- Periodic health check; mark stale sources
- Dashboard: "Source unavailable" badge
- Re-scrape on demand for critical sources

---

## 5. Analytics Aggregation at Scale

**Problem:** 10K chatbots; 1M messages/day. Aggregation job can't keep up.

**Mitigations:**
- Shard by chatbot_id; parallel workers
- Incremental: only new messages since last snapshot
- Prioritize active chatbots (messages in 7d)
- Move to event-driven: aggregate on write (async)
- Consider pre-aggregation in message write path
