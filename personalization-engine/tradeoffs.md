# Personalization Engine — Tradeoffs

## 1. Preferred Answers: Embedding vs Keyword Match

| Approach | Pros | Cons |
|----------|------|------|
| **Keyword** | Fast; no embedding cost; interpretable | Misses paraphrases |
| **Embedding** | Handles "what's your return policy" ≈ "refunds" | Cost; latency; needs threshold tuning |
| **Hybrid** | Keyword for exact; embedding for fuzzy | More complex |

**Decision:** Embedding-based similarity (or LLM match). Preferred answers are high-value; worth the cost. Threshold ~0.8 for "use PA."

---

## 2. Preferred Answer vs RAG Priority

| Approach | Pros | Cons |
|----------|------|------|
| **PA first** | Curated; consistent; high confidence | May override better RAG answer |
| **RAG first** | Fresh content | PA underutilized |
| **PA if score > RAG** | Best of both | Complex; can conflict |

**Decision:** PA first. If match above threshold, use PA. Rationale: PA is human-curated for critical FAQs; consistency > freshness for those.

---

## 3. Personality: Free-Form vs Presets

| Approach | Pros | Cons |
|----------|------|------|
| **Free-form** (custom system prompt) | Maximum flexibility | Risk of prompt injection; inconsistent |
| **Presets** (friendly, professional, concise) | Consistent; safe | Limited |
| **Structured** (tone, name, greeting, fallback) | Balance | Requires UI |

**Decision:** Structured. Fields: name, tone, greeting, fallback message, confidence threshold. System prompt built from template + these fields.

---

## 4. Confidence Threshold: Global vs Per-Answer

| Approach | Pros | Cons |
|----------|------|------|
| **Global** (one threshold per chatbot) | Simple | Can't tune per topic |
| **Per-answer** (PA has implicit 0.97) | PA always trusted | N/A for RAG |
| **Per-intent** | Fine-grained | Complex |

**Decision:** Global per chatbot. PA gets 0.97 by default (human-curated). RAG uses configurable threshold.

---

## 5. Preferred Answer Sources

| Approach | Pros | Cons |
|----------|------|------|
| **No sources** | Simple | No citations |
| **Optional sources** | Can cite when available | Inconsistent UX |
| **Required sources** | Always cite | May force weak links |

**Decision:** Optional. PA can have 0–N source URLs. If provided, show citations. If not, PA stands alone (still high confidence).
