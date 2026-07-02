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

## Skill Authoring

See [`docs/authoring-skills.md`](docs/authoring-skills.md) — the single source of
truth for how skills are written here (cited to Anthropic + Matt Pocock). The
`writing-skills` skill applies it interactively. House rules in brief: one skill =
one job; SKILL.md is protocol only (heavy detail → `references/`); target 40–60
lines, >80 is a smell; no Pitfalls/Anti-patterns sections; no auto-chains;
frontmatter is `name` + `description` plus `argument-hint` /
`disable-model-invocation` only when functional.

## Agent skills

- Issue tracker: GitHub Issues
- Triage labels: see archived docs in `skills/_archived/agents/`
- Domain docs: single-context (`CONTEXT.md`)
