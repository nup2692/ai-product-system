# Case Studies — PM Reasoning

## Why AccuChats Exists

Most chatbots are black boxes. Users don't know if the answer is right. AccuChats focuses on **trust through transparency**: citations, confidence scores, and human handoff when the AI isn't sure.

## Product Principles

1. **Citations are non-negotiable** — Every factual claim should be traceable to a source.
2. **Confidence over confidence** — Better to say "I'm not sure" than to guess.
3. **Knowledge compression over vectors** — Context coherence > semantic similarity for business docs.
4. **Human handoff is a feature** — Escalation is the right outcome when AI can't help.

## User Stories (AccuChats)

| User | Need | How AccuChats Helps |
|------|------|---------------------|
| SMB owner | Support chatbot without dev team | Paste URL; auto-scrape; 5 min setup |
| Support manager | Know when AI is wrong | Trust & Accuracy dashboard; revision rate |
| Visitor | Trust the answer | Citations; disclaimer when uncertain |
| Enterprise | Compliance | Preferred answers; human handoff; audit logs |

## Why "Guaranteed Accuracy" Positioning

Not "we never make mistakes" — that's impossible. It means:
- We surface uncertainty (confidence, disclaimer)
- We cite sources so users can verify
- We escalate when we shouldn't guess
- We improve via preferred answers and knowledge health

## Knowledge Compression Rationale

Vector search breaks documents into chunks. "Basic plan $10" and "Enterprise custom" can end up in different chunks. User asks "How much?" → retrieves one chunk → "It's $10" (hallucination by omission). Knowledge compression keeps pricing together in a structured section.
