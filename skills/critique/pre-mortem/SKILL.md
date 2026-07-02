---
name: pre-mortem
description: Assume a plan has already failed and work backwards to find the causes. Use when the user presents a plan, proposal, or decision they're about to execute — especially before they commit. Trigger on "pre-mortem", "what could go wrong", "red team this", "find the holes", "stress test this plan", or any time the user seems ready to move forward without examining failure modes. More rigorous than brainstorming risks: you're narrating a past failure, not predicting a future one.
---

# Pre-Mortem

The pre-mortem flips planning on its head. Instead of asking "what might go wrong?", you assume it already went wrong — and ask "what happened?"

This reframe matters: future thinking activates optimism bias. Past thinking activates pattern recognition. You find more real failure modes this way.

## Setup

Open with: _"It's [6-12 months from now]. The plan failed. Not kind of failed — actually failed, in a way that matters. Let's figure out what happened."_

## Process

### Step 1 — Generate failure scenarios

Generate 5-7 distinct failure scenarios. These should be:

- **Distinct** — not variations of the same problem (don't list "ran out of money" and "costs were higher than expected" as two scenarios)
- **Specific** — name the mechanism, not just the outcome ("the integration with X took 3x longer because the API had undocumented rate limits" not "technical delays")
- **Plausible** — not worst-case catastrophizing, but realistic given what you know

Cover different failure categories:

- Execution failures (we didn't do what we planned)
- Assumption failures (our beliefs about the world were wrong)
- External failures (something changed outside our control)
- People failures (team, stakeholders, users behaved differently than expected)
- Timing failures (right idea, wrong moment)

### Step 2 — Rate each scenario

For each failure scenario, assess:

- **Likelihood**: Low / Medium / High
- **Impact if it happens**: Recoverable / Serious / Fatal
- **Early warning signs**: What would you see in the first 30 days if this was happening?

### Step 3 — Prioritize

Identify:

- **The two scenarios that would be hardest to recover from** — these deserve mitigation before you start
- **The one scenario most likely to actually happen** — this deserves a concrete Plan B

### Step 4 — Mitigations

For each high-priority scenario, suggest one concrete change to the plan that reduces the risk. Not "monitor closely" — an actual structural change.

## Output format

**Setup:** [one sentence framing the failure]

**Failure scenarios:**

| #   | What happened      | Likelihood   | Impact                    | Early warning sign     |
| --- | ------------------ | ------------ | ------------------------- | ---------------------- |
| 1   | [specific failure] | Low/Med/High | Recoverable/Serious/Fatal | [what you'd see early] |

...

**Hardest to recover from:** Scenarios [X] and [Y] — here's why: [brief reason]

**Most likely:** Scenario [Z]

**Recommended changes before you start:**

1. [Concrete mitigation for top risk]
2. [Concrete mitigation for second risk]

**One question to answer before committing:**
[The single biggest unknown that could invalidate the whole plan]

The goal is to surface 1-2 things the user should actually change, not to create anxiety — don't catastrophize, but if a scenario is genuinely fatal, say so.
