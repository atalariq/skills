---
name: setup-workflow
description: Scaffolds the multi-agent workflow framework — AGENTS.md, CLAUDE.md, specs/, adrs/, PLAN.md, .hermes/context.md — so coding, planning, and review agents share the same context. Run once per repo before using other skills.
disable-model-invocation: true
---

# Setup Workflow — Multi-Agent Collaboration Framework

Scaffold the per-repo files that enable Hermes + OpenCode (and any other agent) to share context, specs, and decisions across sessions.

## What This Creates

```
project/
├── AGENTS.md              ← shared context for ALL agents
├── CLAUDE.md              ← OpenCode adapter (references AGENTS.md)
├── specs/                 ← feature specifications
│   ├── README.md          ← format guide
│   └── archive/           ← completed specs
├── adrs/                  ← architecture decisions
│   ├── index.md           ← ADR log
│   └── (numbered ADRs)    ← will be filled as decisions are made
├── PLAN.md                ← active plan + progress tracker
└── .hermes/
    ├── context.md         ← Hermes session context
    ├── blocker.md         ← when stuck, write context here
    └── session-notes/     ← per-session summaries
```

## Workflow Pipeline

This skill fits BEFORE the existing pipeline:

```
setup-workflow (NEW) → setup-skills → grill-with-docs → to-prd → ...
```

## Process

### 1. Discover

Check what already exists:
- Does `AGENTS.md` exist? Read it.
- Does `CLAUDE.md` exist? Read it.
- Does `specs/` exist? List contents.
- Does `adrs/` exist? List contents.
- Does `PLAN.md` exist? Read it.
- Is the project a git repo? (`git rev-parse --git-dir`)
- What's the tech stack? (check `go.mod`, `package.json`, `Cargo.toml`, etc.)
- Is there a remote? (`git remote -v`)

### 2. Scaffold Missing Files

For each missing file, create it using the templates in `references/`.

**CRITICAL:** Never overwrite an existing file without user confirmation. If a file exists, read it, show the user, and ask: "Replace, merge, or skip?"

### 3. Git Worktree Setup

If the project doesn't have `.worktrees/` in `.gitignore`, add it:
```bash
echo '.worktrees/' >> .gitignore
echo '.hermes/session-notes/' >> .gitignore
```

Explain the worktree workflow:
```bash
git worktree add .worktrees/<feature-name> main
cd .worktrees/<feature-name>
# ... implement ...
# Commit, push, then cleanup
git worktree remove .worktrees/<feature-name>
```

### 4. Verify

Check these are all in place:
- [ ] AGENTS.md exists
- [ ] CLAUDE.md exists (if project uses OpenCode)
- [ ] specs/ exists with README.md
- [ ] adrs/ exists with index.md
- [ ] PLAN.md exists
- [ ] .hermes/context.md exists
- [ ] .gitignore has .worktrees/ + .hermes/session-notes/
- [ ] Git is initialized with at least one commit
- [ ] Git worktree base branch exists (main or master)

### 5. First Commit

```bash
git add -A
git commit -m 'feat: add multi-agent workflow framework'
```

## Templates

Templates are in the `references/` directory. Adapt based on project context:
- AGENTS.md: tailor the workflow rules to the project's stack and team size
- CLAUDE.md: reference the actual AGENTS.md path
- Spec format: adjust detail level based on project maturity
