# Case Studies — Tradeoffs

## 1. Knowledge Compression vs Vector DB (AccuChats)

| Approach | Pros | Cons |
|----------|------|------|
| **Vector DB** | Industry standard; semantic search; scales | Context fragmentation; hallucination by omission |
| **Knowledge Compression** | Coherent context; structured; better citations | Custom pipeline; not all content fits hierarchy |
| **Hybrid** | Vectors for search + structure for context | Most complex |

**Decision (AccuChats):** Knowledge compression. Structured extraction (business, products, FAQs, policies) keeps related info together. Avoids "pricing chunk A" + "pricing chunk B" separated.

---

## 2. Citation: Inline vs Separate

| Approach | Pros | Cons |
|----------|------|------|
| **Inline [1], [2]** | Clear; clickable; standard | Can clutter long answers |
| **Separate "Sources" section** | Clean | User may miss |
| **Hover tooltip** | Minimal | Less discoverable |

**Decision:** Inline [1], [2] with click → open source + highlight. Industry pattern (Perplexity, ChatGPT). Users expect it.

---

## 3. Scraping: Full Site vs Sitemap

| Approach | Pros | Cons |
|----------|------|------|
| **Full crawl** | Comprehensive | Slow; can hit irrelevant pages |
| **Sitemap only** | Fast; curated | Misses non-sitemap pages |
| **Sitemap + manual add** | Balance | Some manual work |

**Decision:** Sitemap-first. User provides URL; we fetch sitemap; scrape listed URLs. Manual add for specific pages. Character limit per source (75K–5M by plan).

---

## 4. Model Routing: Fixed vs Adaptive

| Approach | Pros | Cons |
|----------|------|------|
| **Fixed per plan** | Simple | Overpay for simple queries |
| **Adaptive** (complex → premium) | Cost-efficient | Routing logic; latency |
| **User choice** | Transparency | Most users won't tune |

**Decision:** Fixed per plan (gpt-4o-mini for free, gpt-4o for paid). Enterprise: adaptive (complex query → gpt-4.1). Model router service.

---

## 5. Real-Time vs Batch Analytics

| Approach | Pros | Cons |
|----------|------|------|
| **Real-time** | Instant | Expensive; DB load |
| **Batch (5 min)** | Predictable | 5 min delay |
| **WebSocket push** | Feels real-time | Depends on batch |

**Decision:** Batch aggregation every 5 min. WebSocket push when new snapshot. Dashboard polls only on load; then subscribes.
