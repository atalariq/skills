---
name: context-sync
description: Update CONTEXT.md and ADRs after a feature merge to reflect new domain terms, architectural decisions, and conventions that emerged during implementation. Use after merging a PR or finishing a feature branch.
---

# Context Sync — Update Context After Merge

Keep the project's shared context accurate after implementation. Run after merging a feature branch.

## Process

### 1. Discover changes

Check what happened since the last context update:

```bash
# Compare with main branch
git log main..HEAD --oneline --no-merges
```

Look for:

- **New domain terms** in code (types, functions, concepts not in `CONTEXT.md`)
- **Architectural decisions** that emerged during implementation (new patterns, trade-offs)
- **Conventions** the code established that future agents should know
- **API changes** that affect other parts of the system

### 2. Update CONTEXT.md

If new terms appeared, add them to `CONTEXT.md`:

```
## Domain vocabulary

[term] — [definition]. Added during [feature].
```

Only add **stable, agreed-upon terms** — not implementation details.

### 3. Offer ADRs

If architectural decisions emerged that are:

1. **Hard to reverse** — meaningful cost to change later
2. **Surprising without context** — future reader would wonder "why?"
3. **Result of a real trade-off** — genuine alternatives existed

Offer to create an ADR: "A new decision emerged during this feature. Want me to write an ADR?"

Use the format from `docs/adr/` or from the ADR template near the project root.

### 4. Done

Tell the user what changed:

```
Context sync complete:
- CONTEXT.md: added 2 terms (WebhookEndpoint, IdempotencyKey)
- ADRs: none needed — no new architectural decisions
```

Total time: ~2 minutes.
