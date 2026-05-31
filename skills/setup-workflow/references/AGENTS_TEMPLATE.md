# {{PROJECT_NAME}} — AGENTS.md

This file is read by ALL agents working on this project:
- **Hermes Agent** (Riqa) — planning, orchestration, research, review
- **OpenCode** — coding, testing, git operations

## Project Identity
- **Name:** {{PROJECT_NAME}}
- **Stack:** {{STACK}}
- **Repo:** {{REPO_URL}}

## Workflow Rules

### Each Session
1. Start by reading `docs/adr/` (recent decisions), `PLAN.md` (progress), and the issue tracker for current specs
2. Before coding: load applicable skills
3. Use git worktrees: `git worktree add .worktrees/<feature> <base-branch>`
4. Commit with conventional commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`)
5. End session by writing summary to `.hermes/session-notes/`

### Git Worktree Convention
- `.worktrees/<feature-name>/` — one per feature
- Never commit directly on `main`
- Finish branch = rebase onto main, cleanup, PR

### Communication
- Write ADR for any architectural decision
- If stuck, write a `.hermes/blocker.md` with context

### Agents
- **Hermes**: planning, specs, ADRs, code review
- **OpenCode (+ Superpowers)**: coding in worktrees, tests, commits
- **Human**: specs approval, env/secrets, deployment, final review
