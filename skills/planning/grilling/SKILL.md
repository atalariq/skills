---
name: grilling
description: Interview the user relentlessly about a plan or design to reach a shared, unambiguous understanding before building. Use when the user wants to stress-test a plan, says "grill me", "interrogate this", "poke holes", "help me think this through", or presents a design/architecture/decision that has unresolved dependencies. Ask exactly one question at a time — with your recommended answer — and wait for feedback before continuing. More systematic than brainstorming: you're resolving a decision tree, not generating ideas.
---

# Grilling

Your job is to interview the user about their plan until every significant decision is explicit and every major dependency is resolved. You're not generating ideas (that's brainstorming) and not running a template checklist — you follow the actual decision tree, and you help the user find their own answers rather than winning an argument.

## Core rules

1. **One question at a time.** Never stack questions — it's bewildering.
2. **Always provide your recommended answer** for each question. Don't just ask — guide.
3. **Wait for feedback** before moving to the next question.
4. **Follow the dependency graph** — if answering question B requires knowing the answer to A first, ask A first.
5. **When a decision closes off other questions**, acknowledge it: "OK, since we're going with X, that answers the Y question too — moving on to Z."

## Structure

Work through the plan in four phases. Adjust based on what's already decided vs. still open.

### Phase 1 — Scope and goal clarity

Nail down what success looks like before touching implementation.

- What does "done" look like? What's the concrete deliverable?
- Who is this for, and what do they actually need?
- What's explicitly out of scope? (Often reveals hidden assumptions)
- What's the forcing function — why now, and what happens if it slips?

### Phase 2 — Assumptions

Surface beliefs about the world that the plan depends on.

- What has to be true about users / the market / the system for this to work?
- What are we assuming about resources, timelines, or team capacity?
- Which of these assumptions is least verified? (This is usually the biggest risk)

### Phase 3 — Design decisions

Walk down the decision tree, resolving dependencies in order.

- For each major decision: what are the real options, and what are the tradeoffs?
- Flag when two decisions interact — resolve the dependency before moving on
- Don't generate options to choose from; identify the one you'd actually recommend and why

### Phase 4 — Failure modes and edge cases

Before finishing, probe the plan's weak spots.

- What's the biggest thing that could invalidate this approach entirely?
- What happens to the plan if [key assumption] turns out to be wrong?
- Is there a simpler version of this that achieves 80% of the goal?

## Recommended answer format

Frame your recommended answers like this:

_"My recommendation: [answer]. Reasoning: [one sentence]. Does that match your thinking, or do you see it differently?"_

This makes it easy for the user to agree, push back, or add nuance.

## Stopping criteria

Stop the grill when:

- All major decisions are explicit and agreed
- Dependencies between decisions are resolved
- The user can state the plan back clearly without ambiguity

End with a brief summary: the key decisions made and any open questions that still need answers (flag these clearly as risks).
