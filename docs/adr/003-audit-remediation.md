# ADR-003: Audit Remediation — Structural Cleanup

## Status

Accepted

## Context

A comprehensive audit of the repository identified several structural issues:

1. **ADR-001 historical inaccuracies**: `teach-me-web` was listed as a separate skill but never existed — platform exports live in `teach-me/platforms/`. The active skills list omitted `note` and `grill-decision`.
2. **Hardcoded workspace paths**: 7 files referenced `~/Grimoire/` with no fallback, causing silent failures for users without that directory structure.
3. **Prohibited sections**: `deep-research-methodology.md` contained a "Pitfalls" section, violating Skill Authoring Principle #4.
4. **Missing conventions**: `note` skill had no tag semantics; `ideation` lacked `argument-hint`.
5. **Vague directory naming**: `teach-me/extra/` didn't communicate its purpose (platform exports).
6. **No CI validation**: No automated checks for skill structure compliance.
7. **Missing documentation**: `teach-me/` directory had no README.

## Decision

### 1. Workspace Path Strategy

Adopt a **guard pattern**: skills check if the default workspace (`~/Grimoire/`) exists. If not, prompt the user for their preferred location.

- `SKILL.md` files add a "Resolve workspace" step as the first process step.
- Reference format files use `<workspace>/` placeholder with a note that the skill resolves it at runtime.
- `CLAUDE.md` uses conditional: "If `~/Grimoire/ME.md` exists, read it. Otherwise skip."

### 2. Directory Rename

`teach-me/extra/` → `teach-me/platforms/` to clearly indicate platform-specific exports (ChatGPT GPTs, Gemini Gems).

### 3. Tag Conventions

`note` skill uses `#topic` format:
- Lowercase, single word or hyphenated
- Max 3 tags per note
- Examples: `#ai`, `#design`, `#architecture`

### 4. CI Validation

GitHub Actions workflow checks:
- Valid YAML frontmatter (`name` + `description`)
- Line count warnings (>80 lines)
- No prohibited sections (`## Pitfalls`, `## Anti-patterns`)
- `skills.sh.json` references match on-disk skills

### 5. ADR-001 Errata

Added errata section to ADR-001 correcting historical inaccuracies without rewriting the document.

## Consequences

- **Workspace flexibility**: Skills work for users with any directory structure.
- **Clearer naming**: `platforms/` immediately communicates purpose.
- **Consistent tags**: Agents generate predictable, searchable tags.
- **Automated validation**: CI catches common authoring violations before merge.
- **Historical accuracy**: ADR-001 errata preserves context while correcting facts.

## Verification

- `skills.sh.json` validated against official schema at `https://skills.sh/schemas/skills.sh.schema.json` — fully compliant.
- All 6 active skills have consistent frontmatter (`name`, `description`, `argument-hint`).
- No prohibited sections remain in active skill files or references.

## Date

2026-06-11
