---
name: adr
description: Create a lightweight Architecture Decision Record to document a design decision, its context, alternatives, and trade-offs. Use when you make a non-trivial architectural choice and want future contributors to understand why.
argument-hint: "Title of the decision (e.g., 'Use Postgres for write model')"
---

# ADR — Architecture Decision Record

Record architectural decisions so future contributors (and agents) understand why things are the way they are.

## Process

### 1. Gather context

Ask the user (or extract from conversation):

- **What** is the decision?
- **Why** was this option chosen over others?
- **What alternatives** were considered?
- **What are the consequences** (positive and negative)?
- **What context/constraints** drove the decision?

### 2. Create the ADR

Number sequentially from existing ADRs in `docs/adr/`. Use this format:

```markdown
# ADR-{NNN}: {Title}

**Status:** Proposed | Accepted | Deprecated | Superseded

**Date:** {YYYY-MM-DD}

## Context

What's the problem? What constraints or forces are at play?

## Decision

What was chosen? Be specific.

## Alternatives considered

- **Option A:** {brief description} — rejected because {reason}
- **Option B:** {brief description} — rejected because {reason}

## Consequences

- Positive: {benefit}
- Negative: {trade-off or risk}
- Neutral: {something that changes but isn't good or bad}
```

### 3. Save

Save to `docs/adr/{NNN}-{slug}.md` and update `docs/adr/index.md` with the new entry.
