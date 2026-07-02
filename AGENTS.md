# atalariq/skills — AGENTS.md

This file is read by ALL agents working on this project.

## Project Identity

- **Name:** atalariq/skills
- **Stack:** Skills Collection — Markdown, Shell, Go, TypeScript
- **Repo:** https://github.com/atalariq/skills
- **Purpose:** Personal productivity skills — planning, critique, learning, session continuity

## Workflow Rules

### Each Session

1. Start by reading `AGENTS.md`, `CONTEXT.md`, and recent ADRs in `docs/adr/`
2. Before coding: load applicable skills from `skills/`
3. Commit with conventional commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`)

### Communication

- Write ADR for any architectural decision (skill merge, rename, repositioning)
- If stuck, report the blocker and ask for help

### Agents

- **Planning**: skill authoring, spec writing, ADRs, code review
- **OpenCode**: skill implementation, tests, commits
- **Human**: specs approval, final review

## Skill Authoring Principles

1. **Do One Thing and Do It Well.** One skill = one job. If you need "and" to describe it, split it.
2. **SKILL.md = protocol only.** Process steps + inline guards. Heavy content (formats, examples, templates) → `references/`.
3. **Target 40-60 lines.** Over 80 lines = smell. Refactor.
4. **No Pitfalls/Anti-patterns sections.** Fold rules into the process steps where they apply. Don't duplicate.
5. **No auto-chains.** Skills suggest next steps; user decides.
6. **Frontmatter schema:** `name` + `description`. Optional: `argument-hint`, and `disable-model-invocation` for router/terminal skills that should only run on explicit user invocation (`ask-fable`, `fable-prompt`). Nothing else.

## Agent skills

- Issue tracker: GitHub Issues
- Triage labels: see archived docs in `skills/_archived/agents/`
- Domain docs: single-context (`CONTEXT.md`)
