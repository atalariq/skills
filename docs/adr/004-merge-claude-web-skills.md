# ADR-004: Merge Claude Web Skills & 4-Category Restructure

## Status

Accepted

## Context

Eight new skills were authored via Claude Web and staged in `local/` (as `.skill` zip archives plus extracted copies), together with an Indonesian playbook documenting an ideation-to-Fable planning pipeline. Two of the ten staged skills (`ideation`, `decide`) duplicated existing repo skills.

The staged skills did not fully match this repo's authoring principles:

- `ask-fable` and `fable-prompt` carried a `disable-model-invocation: true` frontmatter key, which the schema (ADR-002 lineage) restricted to `name` + `description` + `argument-hint`.
- Seven skills had "What X is NOT" / "Calibration" / "Signs of…" / "When NOT to use" sections, which principle #4 says to fold into process steps.

The existing 3-category layout (`brainstorming/`, `learning/`, `flow/`) did not cleanly absorb the new set — the planning pipeline and the stress-test skills each form a distinct cognitive job.

## Decision

1. **Merge all 8 new skills.** Reconcile duplicates: adopt `local` `ideation`'s improvements (mandatory web search + completion criterion) into the existing skill; keep existing `decide` (it already carried `argument-hint`).
2. **Restructure into 4 categories by cognitive job**, replacing `brainstorming/`:
   - `planning/` — `ideation`, `decide`, `grilling`, `fable-prompt`, `ask-fable`
   - `critique/` — `steelman`, `pre-mortem`, `source-audit`
   - `learning/` — `teach-me`, `feynman`, `quiz-me`
   - `flow/` — `note`, `session-save`, `session-load`
3. **Allow `disable-model-invocation`** in the frontmatter schema for router/terminal skills that should only run on explicit user invocation (`ask-fable`, `fable-prompt`).
4. **Conform the merged skills:** keep `disable-model-invocation` where functional; fold every anti-pattern section into the relevant process step or intro.
5. **Move the playbook** to `docs/playbook-ideation-to-fable.md`; remove the `local/` staging area.

## Consequences

- 14 active skills across 4 categories (was 6 across 3).
- `brainstorming/` renamed to `planning/` — grilling explicitly is _not_ brainstorming, so the label is clearer.
- `source-audit` sits in `critique/`, not `learning/`, resolving an ambiguous fit.
- `README.md`, `CONTEXT.md`, `AGENTS.md`, and `skills.sh.json` updated to the new layout and schema.
- Frontmatter schema now permits `disable-model-invocation`; principles #4 (no anti-pattern sections) and #3 (<80 lines) hold for all merged skills.
- `local/` zip archives are removed but recoverable via git history if the originals are needed.

## Date

2026-07-03
