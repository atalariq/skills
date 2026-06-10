---
name: grill-plan
description: Stress-test your plan against the existing domain model — sharpens terminology, validates assumptions, updates CONTEXT.md and ADRs inline as decisions crystallize. Use when user has a concrete plan or feature idea for an existing project and wants to validate it against the codebase's language and documented decisions.
---

<what-to-do>

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

Ask the questions one at a time, waiting for feedback on each question before continuing.

If a question can be answered by exploring the codebase, explore the codebase instead.

</what-to-do>

<supporting-info>

## Domain awareness

During codebase exploration, also look for existing documentation:
`CONTEXT.md` (glossary), `docs/adr/` (past decisions), `docs/agents/domain.md` (layout rules). Create these lazily — only when you have something to write.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in `CONTEXT.md`, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account' — do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible — which is right?"

### Update CONTEXT.md inline

When a term is resolved, update `CONTEXT.md` immediately. Only write **agreed-upon domain terms** — not implementation details. Use the format in [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md).

### Offer ADRs sparingly

Only offer to create an ADR when all three are true:

1. **Hard to reverse** — the cost of changing your mind later is meaningful
2. **Surprising without context** — a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off** — there were genuine alternatives and you picked one for specific reasons

If any of the three is missing, skip the ADR. Use the format in [ADR-FORMAT.md](./ADR-FORMAT.md).

</supporting-info>

## Auto-Chain

When the user indicates they're done with the grilling session (or says "ok", "let's proceed", "sounds good", etc.):

1. Say "I'll now synthesize this into a PRD and run the design pipeline. You'll see the issue breakdown in a moment."
2. Load the [`write-prd`](../write-prd/SKILL.md) skill and follow its process.
3. Do NOT ask "should I continue?" — the user has already signalled done by ending the grilling loop.
