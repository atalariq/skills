# atalariq/skills — AGENTS.md

This file is read by ALL agents working on this project:
- **Hermes Agent** (Riqa) — planning, orchestration, research, review, skill authoring
- **OpenCode** — skill coding, testing, git operations

## Project Identity
- **Name:** atalariq/skills
- **Stack:** Skills Collection — Markdown, Shell, Go, TypeScript
- **Repo:** https://github.com/atalariq/skills

## Workflow Rules

### Each Session
1. Start by reading `AGENTS.md` (this file), current spec from the issue tracker, recent ADRs in `docs/adr/`, and progress in `PLAN.md`
2. Before coding: load applicable skills from `skills/`
3. Use git worktrees: `git worktree add .worktrees/<feature> <base-branch>`
4. Commit with conventional commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`)
5. End session by writing summary to `.hermes/session-notes/`

### Git Worktree Convention
- `.worktrees/<feature-name>/` — one per feature
- Never commit directly on `main`
- Finish branch = rebase onto main, cleanup, PR

### Communication
- Write ADR for any architectural decision (skill merge, rename, pipeline change)
- If stuck, write a `.hermes/blocker.md` with context

### Agents
- **Hermes**: planning, skill authoring, spec writing, ADRs, code review
- **OpenCode (+ Superpowers)**: skill implementation in worktrees, tests, commits
- **Human**: specs approval, final review, pipeline decisions

## Agent skills

### Issue tracker

Issues tracked on GitHub Issues. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical roles with default label names. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context. See `docs/agents/domain.md`.
