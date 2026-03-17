# Evaluation Framework — PM Reasoning

## Why Confidence Matters for Users

Users don't know when an AI is guessing. A confident-sounding wrong answer erodes trust faster than "I'm not sure." The goal: **surface uncertainty when it exists**, so users can rephrase, escalate, or seek another source.

## Product Principles

1. **Transparency over perfection** — Better to say "I'm not certain" than to confidently hallucinate.
2. **Actionable insights** — Low confidence should point to fixes: add knowledge, review sources, add preferred answers.
3. **Graduated UX** — Avoid binary show/hide; use disclaimers for borderline cases.
4. **Cost-aware** — Don't run expensive judge on every message; use fast paths and fallbacks.

## User Stories

| User | Need | How Evaluation Helps |
|------|------|----------------------|
| Support manager | Know if chatbot is reliable | Trust & Accuracy dashboard: avg confidence, low-confidence rate, source match |
| Chatbot builder | Fix quality issues | Component breakdown (coverage, retrieval) + recommended actions |
| End user | Trust the answer | Citations, disclaimer when uncertain, human handoff when appropriate |
| PM | Prioritize roadmap | Revision rate, escalation rate, confidence trends |

## When to Show Low-Confidence Message vs Disclaimer

- **Replace entirely** (score < threshold − 0.15): User gets no answer, only "I'm not confident enough." Use when risk of wrong answer is high.
- **Show with disclaimer** (threshold − 0.15 ≤ score < threshold): User sees answer + "I'm not 100% certain, but based on what I found..." Use when answer is likely correct but not fully verified.

## Why Component-Level Breakdown

A single score hides *why* confidence is low. Breaking into Coverage, Consistency, Self-Assessment, Retrieval Certainty lets the builder target the bottleneck (e.g., "add more sources" vs "retrieval is weak").
