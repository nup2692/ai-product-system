# Personalization Engine — PM Reasoning

## Why Personalization Matters

Generic AI sounds generic. Users want:
- **Consistency** — Same question → same (correct) answer
- **Brand voice** — Friendly vs professional vs concise
- **Control** — For critical FAQs, humans want to lock the exact wording

## Product Principles

1. **Preferred answers are first-class** — Not an afterthought. They're the highest-confidence path.
2. **Personality is structured** — Avoid "paste your prompt" which leads to chaos. Provide fields.
3. **Confidence is tunable** — High-stakes domains need higher thresholds.

## User Stories

| User | Need | How Personalization Helps |
|------|------|---------------------------|
| Support manager | Lock pricing/refund answers | Preferred answers guarantee exact wording |
| Marketing | Brand voice | Tone, greeting, fallback in personality config |
| Builder | Reduce hallucinations on key topics | PA bypasses LLM for those questions |
| Enterprise | Compliance wording | PA ensures approved language |

## When to Use Preferred Answers

- **Pricing** — Exact numbers; no hallucination
- **Policies** — Refunds, shipping, returns
- **Critical FAQs** — Top 5–10 questions that drive 80% of volume
- **Compliance** — Legal, healthcare, financial disclaimers

## Personality Config Fields

| Field | Purpose |
|-------|---------|
| Bot name | "Support Bot" vs "Alex" |
| Tone | friendly, professional, concise |
| Greeting | First message when chat opens |
| Fallback | When AI can't answer |
| Confidence threshold | When to show disclaimer / escalate |
