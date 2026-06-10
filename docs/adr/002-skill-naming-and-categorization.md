# ADR-002: Skill Naming & Categorization Cleanup

## Status

Accepted

## Context

Two structural issues needed fixing:

1. **Skill names were inconsistent**: `grill-idea` and `grill-decision` shared a "grill-" prefix but had different verb-noun patterns. The names were evocative but not self-explanatory for an agent reading the skill list.
2. **No organizational structure**: 6 active skills lived in a flat directory with no grouping. The `skills.sh.json` grouping was added but the filesystem layout remained flat.

## Decision

1. **Rename skills** to single, self-explanatory words:
   - `grill-idea` → `ideation` (exploration & validation)
   - `grill-decision` → `decide` (choose between options)
2. **Categorize skills** into 3 subdirectories by purpose:
   - `brainstorming/` — `ideation`, `decide`
   - `learning/` — `teach-me`
   - `flow/` — `note`, `session-save`, `session-load`
3. **Add `skills.sh.json`** for auto-detection by `skills.sh` CLI.

## Consequences

- All skill names are now single, self-explanatory words.
- Directory structure mirrors the `skills.sh.json` groupings.
- README links updated to new paths.
- `_archived/` skills remain flat (no categorization needed for reference-only content).
- ADR-001's "Active skills" list is a historical snapshot — not updated.

## Date

2026-06-11
