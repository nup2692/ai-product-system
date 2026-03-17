# Evaluation Framework — Tradeoffs

## 1. LLM-as-Judge vs Heuristic-Only

| Approach | Pros | Cons |
|----------|------|------|
| **LLM-as-Judge** | Catches hallucinated facts; evaluates grounding against KB; more accurate | Adds ~1–2s latency; costs ~$0.0001/response; can fail (timeout, parse error) |
| **Heuristic-Only** | Zero latency; no extra cost; deterministic | Misses confident-sounding hallucinations; pattern-based, not semantic |

**Decision:** Hybrid. Use LLM judge when KB exists and response is substantive (≥30 chars). Fall back to heuristics on failure or when judge unavailable. Fast-path conversational messages skip judge entirely.

---

## 2. Judge Model Choice

| Model | Latency | Cost | Accuracy |
|-------|---------|------|----------|
| gpt-4o-mini | ~800ms | Low | Good for grounding/hallucination |
| gpt-4o | ~1.5s | 10x higher | Slightly better |
| Claude Haiku | ~600ms | Similar | Comparable |

**Decision:** gpt-4o-mini. Accuracy gain from larger models doesn't justify cost for judge workload. Judge is a secondary check, not primary generation.

---

## 3. Confidence Threshold: Fixed vs Configurable

| Approach | Pros | Cons |
|----------|------|------|
| **Fixed (e.g., 0.7)** | Simple; consistent UX | One size doesn't fit all (support vs sales) |
| **Per-chatbot configurable** | Tune for risk tolerance | More complexity; users may misconfigure |

**Decision:** Configurable per chatbot (personality.confidenceThreshold). Default 0.7. High-stakes domains (healthcare, finance) can raise to 0.85.

---

## 4. Graduated vs Binary Confidence UX

| Approach | Pros | Cons |
|----------|------|------|
| **Binary** (show/hide) | Clear | Jarring: 0.69 hides, 0.70 shows |
| **Graduated** (show / show-with-disclaimer / replace) | Smoother; user sees partial answer | More complex logic; disclaimer can feel noisy |

**Decision:** Graduated. Three bands: (1) score ≥ threshold → show; (2) score ≥ threshold − 0.15 → show with disclaimer; (3) below → replace with low-confidence message.

---

## 5. KB Context Size for Judge

| Size | Pros | Cons |
|------|------|------|
| Full KB | Complete context | Token cost; slower; judge can get confused |
| 15K chars | Enough for verification; fast | May miss edge cases |
| 5K chars | Cheapest | Risk of missing relevant facts |

**Decision:** 15K chars, structured (business, products, FAQs, policies). Truncate with `[... truncated]` if larger.

---

## 6. Real-Time vs Batch Analytics

| Approach | Pros | Cons |
|----------|------|------|
| **Real-time** | Instant dashboard updates | Heavy DB load; expensive at scale |
| **Batch (cron)** | Predictable load; cheaper | 5–15 min delay |

**Decision:** Batch aggregation (e.g., every 5 min). Push updates via WebSocket when new snapshot ready. Dashboard feels "live" without per-message writes.
