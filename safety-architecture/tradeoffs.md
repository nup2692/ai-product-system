# Safety Architecture — Tradeoffs

## 1. Rule-Based vs LLM Intent Detection

| Approach | Pros | Cons |
|----------|------|------|
| **Rule-based** (phrase matching) | Fast; deterministic; no extra cost | Misses paraphrases; maintenance burden |
| **LLM-based** | Handles nuance; fewer rules | Latency; cost; potential for misclassification |

**Decision:** Rule-based for critical intents (speak to human, cancel, billing). LLM can be added later for sentiment or complex intent. Start simple.

---

## 2. Memory Truncation: Aggressive vs Lenient

| Approach | Pros | Cons |
|----------|------|------|
| **Aggressive** (1–2 turns on free) | Lower cost; faster responses | Poor UX; user repeats context |
| **Lenient** (full memory for all) | Better UX | Higher token cost; context overflow |

**Decision:** Plan-based. Free: 1 turn (2 messages). Paid: full memory. Use truncation as upgrade lever, not punishment.

---

## 3. Escalation: Automatic vs User-Initiated Only

| Approach | Pros | Cons |
|----------|------|------|
| **Auto-escalate** on low confidence | Catches uncertain AI; protects user | May over-escalate; support load |
| **User-only** ("talk to human" button) | Clear user intent; lower support load | User stuck when AI is wrong but confident |

**Decision:** Both. Auto-escalate on: explicit request, critical intent, N low-confidence streak. Always show "Talk to human" button.

---

## 4. Upgrade Notices: Inline vs Separate

| Approach | Pros | Cons |
|----------|------|------|
| **Inline** (append to response) | Visible; contextual | Can feel spammy; clutters answer |
| **Separate** (modal, banner) | Clean response | User may ignore |

**Decision:** Inline, but only when limit is hit (memory truncated, token cap). One notice per response. Professional/Enterprise: no notices.

---

## 5. Human Handoff: Sync vs Async

| Approach | Pros | Cons |
|----------|------|------|
| **Sync** (live transfer) | Immediate; feels personal | Requires agents online; complex |
| **Async** (ticket, email) | Works 24/7; simpler | Delay; user may leave |

**Decision:** Support both. Portal/Slack = sync when agents available. Email = async. Message adapts: "Team is offline; we'll respond soon."
