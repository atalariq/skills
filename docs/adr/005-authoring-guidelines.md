# ADR-005: Skill Authoring Guidelines as Single Source of Truth

## Status

Accepted

## Context

The repo's skill-authoring principles lived as a duplicated numbered list in both
`README.md` and `AGENTS.md`. Two copies drift. There was also no _cited_ rationale
— the principles read as house opinion, not grounded in Anthropic's guidance, and
several skill descriptions (`decide`, `ideation`, `teach-me`, `note`,
`session-save`, `session-load`) were weak: first-person or bare summaries with no
trigger phrases, which under-triggers model invocation.

A deep-research pass (Anthropic docs, engineering blog, `anthropics/skills`,
`mattpocock/skills`; 23 claims verified 3-0) established the authoritative rules:
two required frontmatter fields (`name` ≤64 chars, `description` ≤1024 chars — the
older "200 char" figure is stale), description as the primary triggering
mechanism (third person, what + when + trigger keywords, front-loaded, slightly
"pushy" because Claude under-triggers), and three-level progressive disclosure
(metadata always loaded, body <500 lines on trigger, bundled files as referenced).

## Decision

1. **Create `docs/authoring-skills.md`** as the single, cited source of truth.
   Mark house rules stricter than the platform (40–60 line cap, no anti-pattern
   sections, no auto-chains) as `[house]`; everything else traces to a primary
   source.
2. **De-duplicate** the principles from `README.md` and `AGENTS.md` — both now
   point to the doc with a brief house-rules summary.
3. **Add a `meta/` category and a `writing-skills` skill** that applies the doc
   interactively when authoring or reviewing a skill. Model-invokable (no
   `disable-model-invocation`).
4. **Remediate the six weak descriptions** to third person with explicit trigger
   phrases, matching the strong existing descriptions (`pre-mortem`, `steelman`).

## Consequences

- 15 active skills across 5 categories (was 14 / 4).
- One place to change authoring rules; README/AGENTS reference it.
- Weak descriptions now carry trigger phrases, improving auto-invocation.
- `README.md`, `AGENTS.md`, `CONTEXT.md`, and `skills.sh.json` updated for the new
  category and skill.
- The 40–60 line house cap is reconciled with (not contradicted by) the platform's
  <500 line soft cap — it is a deliberately stricter rule for these simple
  prompt-driven skills.

## Date

2026-07-03
