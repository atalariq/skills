---
name: setup-workflow
description: Scaffolds per-repo multi-agent collaboration framework + tool configuration — AGENTS.md, specs/, adrs/, PLAN.md, issue tracker, triage labels, domain docs. Run once per repo before using other planning/execution skills.
disable-model-invocation: true
---

# Setup Workflow — Multi-Agent Framework + Tool Config

Scaffold everything a repo needs so Hermes, OpenCode, and any other agent can collaborate:
- **Shared context** — AGENTS.md, CLAUDE.md, specs/, adrs/, PLAN.md, .hermes/
- **Git worktree convention** — isolated feature branches
- **Tool configuration** — issue tracker, triage labels, domain doc layout

This merges the old `setup-workflow` + `setup-skills` into one unified invocation. Run once per repo before using other skills.

## What This Creates

```
project/
├── AGENTS.md              ← shared context for ALL agents
├── CLAUDE.md              ← OpenCode adapter (references AGENTS.md)
├── specs/
│   ├── README.md          ← spec format guide
│   └── archive/           ← completed specs
├── adrs/
│   ├── index.md           ← ADR log
│   └── (numbered ADRs)    ← filled as decisions are made
├── PLAN.md                ← active plan + progress tracker
├── .hermes/
│   ├── context.md         ← Hermes session context
│   ├── blocker.md         ← when stuck, write context here
│   └── session-notes/     ← per-session summaries
├── docs/agents/
│   ├── issue-tracker.md   ← where issues live and how to use the CLI
│   ├── triage-labels.md   ← five canonical role labels
│   └── domain.md          ← domain doc consumer rules
└── .gitignore             ← .worktrees/ + .hermes/session-notes/
```

## Workflow Pipeline

This skill is the entry point. After it runs, the pipeline is:

```
setup-workflow (done) → grill-plan → write-prd → api-design-review → vertical-slice → write-todo → test-driven-dev
```

## Process

### 1. Discover

Check what already exists. Don't assume anything:

- `git remote -v` — detect host (GitHub/GitLab) and infer repo
- `AGENTS.md` — does it exist? Read it.
- `CLAUDE.md` — does it exist? Read it.
- `specs/` — does it exist? List contents.
- `adrs/` — does it exist? List contents.
- `PLAN.md` — does it exist? Read it.
- `.hermes/` — does it exist? List contents.
- `docs/agents/` — does this skill's prior output already exist?
- `.scratch/` — sign that a local-markdown issue tracker is in use
- `go.mod`, `package.json`, `Cargo.toml`, etc. — detect tech stack
- Is the project a git repo? (`git rev-parse --git-dir`)
- Is there at least one commit?

### 2. Present findings

Summarise what exists and what's missing. If AGENTS.md already has a `## Agent skills` block and all framework files exist, confirm with the user before making changes or ask if they want to reconfigure.

**If framework files already exist, skip Phase 1 and go straight to Phase 2.**

### 3. Phase 1 — Scaffold framework

For each missing file, create it using the templates in `references/`.

**CRITICAL:** Never overwrite an existing file without user confirmation. If a file exists, read it, show the user, and ask: "Replace, merge, or skip?"

Create these files:

**AGENTS.md** — from [AGENTS_TEMPLATE.md](./references/AGENTS_TEMPLATE.md). Fill in `{{PROJECT_NAME}}`, `{{STACK}}`, `{{REPO_URL}}`.

**CLAUDE.md** — from [CLAUDE_TEMPLATE.md](./references/CLAUDE_TEMPLATE.md). Fill in `{{PROJECT_NAME}}`, `{{STACK}}`.

**specs/** — create directory with `README.md`:
```markdown
# Specs

Feature specifications. One directory per feature.

```
specs/
├── README.md
├── api-keys/          ← feature spec
│   └── spec-v1.md
└── archive/           ← completed specs
```

**adrs/** — create directory with `index.md`:
```markdown
# Architecture Decision Records

| ADR | Title | Status |
|-----|-------|--------|
| 001 | [Title](001-title.md) | Proposed |
```

**PLAN.md** — create with initial structure:
```markdown
# Plan

## Current goal
[what we're working on]

## Progress
- [ ] Not started

## Notes
```

**.hermes/** — create with `context.md`, `.gitkeep` in `session-notes/`.

**Git worktree setup** — add to `.gitignore` if not present:
```bash
echo '.worktrees/' >> .gitignore
echo '.hermes/session-notes/' >> .gitignore
```

Explain the worktree convention:
```bash
git worktree add .worktrees/<feature-name> main
cd .worktrees/<feature-name>
# ... implement ...
git worktree remove .worktrees/<feature-name>
```

### 4. Phase 2 — Configure tools

Walk the user through three decisions **one at a time**. Present a section, get the answer, then move to the next.

#### Section A — Issue tracker

> Explainer: Skills like `write-todo`, `write-prd` read from and write to the issue tracker. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow another workflow.

Detect from `git remote -v` — if it points to GitHub or GitLab, propose that. Offer these options:

- **GitHub** — issues live in GitHub Issues (uses `gh` CLI)
- **GitLab** — issues live in GitLab Issues (uses `glab` CLI)
- **Local markdown** — issues as `.scratch/<feature>/` files (good for solo / no-remote projects)
- **Other** (Jira, Linear, etc.) — user describes workflow in one paragraph; record as freeform prose

#### Section B — Triage labels

> Explainer: Skills apply labels to move issues through a state machine. These labels must match what your tracker actually has configured.

The five canonical roles (default each equals its name; user can override any):

| Role | Default label | Meaning |
|------|--------------|---------|
| needs-triage | `needs-triage` | Maintainer needs to evaluate |
| needs-info | `needs-info` | Waiting on reporter |
| ready-for-agent | `ready-for-agent` | Fully specified, AFK-ready |
| ready-for-human | `ready-for-human` | Needs human implementation |
| wontfix | `wontfix` | Will not be actioned |

#### Section C — Domain docs layout

> Explainer: Skills like `grill-plan`, `test-driven-dev`, `improve-codebase` read `CONTEXT.md` for domain language and `docs/adr/` for past decisions.

- **Single-context** — one `CONTEXT.md` + `docs/adr/` at repo root (default)
- **Multi-context** — `CONTEXT-MAP.md` at root pointing to per-context CONTEXT.md files (monorepo)

#### Write

1. Add or update the `## Agent skills` block in whichever file is active (AGENTS.md or CLAUDE.md):

```markdown
## Agent skills

### Issue tracker

[one-line summary]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary — "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

- If CLAUDE.md exists, edit it. Else if AGENTS.md exists, edit it. If neither exists, ask the user.
- Never create AGENTS.md when CLAUDE.md already exists (or vice versa).
- If a block already exists, update in-place — don't append duplicates.

2. Write `docs/agents/` files from templates in `references/`:
   - [issue-tracker-github.md](./references/issue-tracker-github.md)
   - [issue-tracker-gitlab.md](./references/issue-tracker-gitlab.md)
   - [issue-tracker-local.md](./references/issue-tracker-local.md)
   - [triage-labels.md](./references/triage-labels.md)
   - [domain.md](./references/domain.md)

   For "Other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

### 5. Verify

Check these are all in place:

- [ ] AGENTS.md exists with `## Agent skills` block
- [ ] CLAUDE.md exists (if project uses OpenCode)
- [ ] specs/ exists with README.md
- [ ] adrs/ exists with index.md
- [ ] PLAN.md exists
- [ ] .hermes/context.md exists
- [ ] docs/agents/issue-tracker.md, triage-labels.md, domain.md exist
- [ ] .gitignore has .worktrees/ + .hermes/session-notes/
- [ ] Git is initialized with at least one commit

### 6. Done

Tell the user setup is complete. Mention:
- They can edit `docs/agents/*.md` directly later
- Re-running this skill is idempotent — safe to re-run if they want to switch issue trackers or restart
- Next step: start ideation with `grill-plan`

## Templates

All templates are in the `references/` directory:
- [AGENTS_TEMPLATE.md](./references/AGENTS_TEMPLATE.md) — adapt to project stack and team size
- [CLAUDE_TEMPLATE.md](./references/CLAUDE_TEMPLATE.md) — references AGENTS.md
- [domain.md](./references/domain.md) — domain doc consumer rules
- [issue-tracker-github.md](./references/issue-tracker-github.md) — GitHub issue tracker
- [issue-tracker-gitlab.md](./references/issue-tracker-gitlab.md) — GitLab issue tracker
- [issue-tracker-local.md](./references/issue-tracker-local.md) — local-markdown issue tracker
- [triage-labels.md](./references/triage-labels.md) — label mapping
