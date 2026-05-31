# atalariq/skills

[![skills.sh](https://skills.sh/b/atalariq/skills)](https://skills.sh/atalariq/skills)

A personal collection of agent skills for **OpenCode**, **Codex**, **Gemini CLI**, and **Hermes Agents** — designed as a lightweight alternative to full workflow frameworks. Complements [Superpowers](https://github.com/obra/superpowers) (use their skills for detailed TDD, plan writing, and subagent-driven development; use ours for session management, context sync, and pipeline orchestration). Focus stack: **Go** and **TypeScript (Bun)**.

Built on the [Agent Skills](https://agentskills.io/) open standard. Several skills adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

## Quick Install

```bash
npx skills add atalariq/skills
```

Requires the [`skills` CLI](https://github.com/vercel-labs/skills) (from Vercel). Works with 55+ AI coding agents including OpenCode, Claude Code, Cursor, and Codex.

## Core Workflow

These skills form a pipeline from project setup through design, planning, and implementation:

```text
setup-workflow  →  [grill-idea]  →  grill-plan  →  write-prd  →  api-design-review  →  vertical-slice  →  write-todo  →  implement
   (framework       (ideation,       (plan check)    (spec)      (endpoint check)     (slice verify)    (breakdown)   (code)
    + config)        optional)
```

1. **[`setup-workflow`](skills/setup-workflow/SKILL.md)** — Scaffold framework + config: AGENTS.md, specs/, adrs/, PLAN.md, issue tracker, triage labels, domain docs. Run first on any new repo.
2. **[`grill-idea`](skills/grill-me/SKILL.md)** — Brainstorm, ideate, or validate an idea. Use when you don't know what to build, or want to check if an idea is worth pursuing. (Optional — skip if you already have a concrete plan.)
3. **[`grill-plan`](skills/grill-plan/SKILL.md)** — Stress-test your plan against the domain model, sharpen terminology, update CONTEXT.md inline as decisions crystallize.
4. **[`write-prd`](skills/write-prd/SKILL.md)** — Synthesize a PRD from the conversation context and publish it to your issue tracker.
5. **[`api-design-review`](skills/api-design-review/SKILL.md)** — Verify API design decisions before issues are created (naming, HTTP semantics, auth, pagination, error format).
6. **[`vertical-slice`](skills/vertical-slice/SKILL.md)** — Enforcement gate: ensure every issue is a true vertical slice before publishing.
7. **[`write-todo`](skills/write-todo/SKILL.md)** — Break the PRD into independently-grabbable issues using tracer-bullet vertical slices (HITL vs AFK).
8. **[`implement`](skills/implement/SKILL.md)** — Execute an issue: set up worktree, write code, run tests, commit.



## Full Workflow Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     ATALARIQ/SKILLS PIPELINE                             │
│                  Hermes (planning) → OpenCode (execution)                │
└──────────────────────────────────────────────────────────────────────────┘

  FRAMEWORK ──→ setup-workflow ───→ AGENTS.md, specs/, adrs/, PLAN.md
                              └──→ .hermes/, CLAUDE.md, .gitignore
                              └──→ docs/agents/ (issue tracker, triage, domain)
                              └──→ Git init + worktree convention
  ─────────────────────────────────────────────────────────────────
                              │
  PLANNING  ──→ grill-idea ──→ Brainstorm / ideate
  (Hermes)         │
                    └──→ grill-plan ──→ Stress-test requirements
                              │
                              ├──→ write-prd ──→ PRD (spec artifact)
                              ├──→ api-design-review ──→ API contract
                              └──→ write-todo ──→ Vertical slice tasks
  ─────────────────────────────────────────────────────────────────
                              │
  EXECUTION ──→ Superpowers ──→ brainstorm → worktree → TDD → implement
  (OpenCode)        │              │          │        │       └──→ code
                    │              │          │        └──→ tests
                    │              │          └──→ isolation
                    │              └──→ spec-driven
                    │
                    ├──→ OMO-Slim ──→ Parallel agents (optional)
                    │       ├── Explorer ──→ codebase discovery
                    │       ├── Oracle ────→ research/docs
                    │       ├── Designer ──→ UI/architecture
                    │       └── Fixer ─────→ review + fix
                    │
                    └──→ execplan ──→ Long-running tasks with checkpoints
  ─────────────────────────────────────────────────────────────────
                              │
  REVIEW ────→ Subagent review (Superpowers / OMO-Slim Fixer)
                    │
                    ├──→ Pass → finish branch → rebase → PR
                    └──→ Fail → fix → re-review
  ─────────────────────────────────────────────────────────────────
                              │
  MERGE ────→ Human only (you)
                    │
                    ├──→ Final spec approval
                    ├──→ Deploy / release
                    └──→ Archive spec → update ADR → update PLAN.md


### Agent Mapping

```text
Hermes (Riqa)                          OpenCode (+ plugins)
─────────────                          ─────────────────────
grill-idea (ideation)                  - brainstorm
grill-plan (plan validation)           - worktree
write-prd                                 - TDD
api-design-review                      - subagents
write-todo                              - review
setup-workflow                         - finish branch
session-save
code review (optional)
```



### Phase × Tool Matrix

| Phase | What happens | Tool/Agent | Artifact |
|-------|-------------|------------|----------|
| **0. Framework** | Init repo structure, shared context | Hermes + setup-workflow | AGENTS.md, specs/, adrs/ |
| **1. Planning** | Clarify requirements, write spec | Hermes + grill-to-prd chain | SPEC.md, PLAN.md |
| **2. Design** | API contracts, architecture review | Hermes + api-design-review | API docs, ADR |
| **3. Execution** | Code in isolation, TDD, commit | OpenCode + Superpowers | Working code + tests |
| **4. Review** | AI reviews AI, then human | OpenCode subagent + you | Review comments |
| **5. Merge** | Final approval, deploy | You only | Released artifact |
## All Skills

### Setup
| Skill | Description |
|-------|-------------|
| [`setup-workflow`](skills/setup-workflow/SKILL.md) | Scaffold framework + config: AGENTS.md, specs, adrs, PLAN.md, issue tracker, triage labels, domain docs. Run first. |

### Planning
| Skill | Description |
|-------|-------------|
| [`grill-idea`](skills/grill-me/SKILL.md) | Brainstorm, ideate, and validate project ideas. Use when user needs to figure out what to build or check if an idea is worth pursuing. |
| [`grill-plan`](skills/grill-plan/SKILL.md) | Grilling + update CONTEXT.md and ADRs inline as decisions crystallize. |
| [`write-prd`](skills/write-prd/SKILL.md) | Synthesize PRD from conversation context → publish to issue tracker. |
| [`write-todo`](skills/write-todo/SKILL.md) | Break PRD into vertical slice issues (tracer bullets). |

### Coding
| Skill | Description |
|-------|-------------|
| [`implement`](skills/implement/SKILL.md) | Execute an issue: set up worktree, write code, run tests, commit. |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Diagnose and fix bugs systematically — root cause before fix. |
| [`vertical-slice`](skills/vertical-slice/SKILL.md) | Pre-publish checklist: verify every issue is a true vertical slice. |

### Architecture
| Skill | Description |
|-------|-------------|
| [`improve-codebase`](skills/improve-codebase/SKILL.md) | Surface architectural friction, propose deepening opportunities — with HTML report. |
| [`api-design-review`](skills/api-design-review/SKILL.md) | Checklist-based API design review: naming, HTTP semantics, errors, auth, pagination. |
| [`code-review`](skills/code-review/SKILL.md) | Review agent-generated code for spec compliance, test quality, and architectural alignment. |
| [`adr`](skills/adr/SKILL.md) | Create lightweight Architecture Decision Records for design decisions. |

### DevOps
| Skill | Description |
|-------|-------------|
| [`setup-ci`](skills/setup-ci/SKILL.md) | `🚧 Deferred` — scaffold CI pipeline for Go or TypeScript/Bun. |
| [`dockerfile-review`](skills/dockerfile-review/SKILL.md) | `🚧 Deferred` — Dockerfile review checklist. |
| [`infra-grill`](skills/infra-grill/SKILL.md) | `🚧 Deferred` — infrastructure decision grilling. |
| [`context-sync`](skills/context-sync/SKILL.md) | Update CONTEXT.md and ADRs after a feature merge to reflect new decisions. |

### Git
| Skill | Description |
|-------|-------------|
| [`git-guardrails`](skills/git-guardrails/SKILL.md) | Block destructive git commands — Opencode plugin (.ts) + Hermes shell hook (.sh). |
| [`worktree`](skills/worktree/SKILL.md) | Create, list, and remove git worktrees for isolated feature development. |

### Productivity
| Skill | Description |
|-------|-------------|
| [`session-save`](skills/session-save/SKILL.md) | Compact the current conversation into a handoff document for the next session. |
| [`session-load`](skills/session-load/SKILL.md) | Load a handoff document and resume context from a previous session. |
| [`manage-skills`](skills/manage-skills/SKILL.md) | Create new skills, review existing ones, or get grilled on skill design. |

## Quick Walkthrough

Here's a hands-on example of using these skills end-to-end for a new backend feature.

### 1. Initialize the project

```
/setup-workflow
```

The agent scans your repo (git remote, existing CLAUDE.md/AGENTS.md), scaffolds the multi-agent framework (AGENTS.md, specs/, adrs/, PLAN.md), then walks you through three config questions:

- **Issue tracker**: GitHub Issues (default) — we'll use `gh` CLI
- **Triage labels**: Stick with defaults (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix)
- **Domain docs**: Single-context layout (one CONTEXT.md at repo root)

It creates `docs/agents/` with configuration files and adds a block to `AGENTS.md`. Now all other skills know where to read/write issues and domain vocabulary.

### 2. Design the feature

You have a rough idea: *"Users should be able to generate API keys for programmatic access."*

```
/grill-plan

I want users to be able to create and manage API keys for programmatic access to their data.
```

The agent grills you:
- "Is an API key per-user or per-organization?"
- "Does 'manage' mean create/revoke/list, or also rotate?"
- "What scope does a key have? Read-only? Read-write? Admin?"

As decisions are made, it updates `CONTEXT.md`:
```
API Key — a per-user credential for programmatic access. Has a scope (read, write, admin)
and a lifecycle (active, revoked). One user can have multiple active keys.
```

### 3. Produce a PRD

```
/write-prd
```

The agent synthesizes everything from the conversation into a structured PRD:

- **Problem Statement** — Users need programmatic access but sharing passwords is insecure
- **User Stories** — 8 stories covering key creation, listing, revocation, scoping, expiry
- **Implementation Decisions** — Module sketch, endpoint contracts, auth flow
- **Testing Decisions** — What to test (behavior) and what to mock (system boundaries)

It publishes the PRD as a GitHub issue with the `ready-for-agent` label.

### 4. Review API design

Before creating implementation issues, the agent runs `api-design-review` automatically:

```
⚠️ API design issues found:
1. Naming: PUT /api-key/:id conflicts with domain vocabulary — use /api-keys/:id
2. Pagination: GET /api-keys returns all keys — add cursor-based pagination
3. Auth: POST /api-keys requires user:write scope, not just user:read
```

You fix these, then proceed.

### 5. Break into issues

```
/write-todo
```

The agent drafts vertical slices and quizzes you:

| # | Title | Type | Blocked by |
|---|-------|------|------------|
| 1 | POST /api-keys — create with scope and expiry | AFK | None |
| 2 | GET /api-keys — list with cursor pagination | AFK | #1 |
| 3 | DELETE /api-keys/:id — revoke key | AFK | #1 |
| 4 | Auth middleware — API key validation | HITL | None |

Before publishing, the agent silently runs `vertical-slice` to verify each issue is independently deployable. Issues that pass get published in dependency order.

### 6. Implement

```
/implement
```

For issue #1 ("POST /api-keys — create with scope and expiry"):

```typescript
// RED: test fails
test("user can create API key with read scope", async () => {
  const key = await createApiKey(user.id, { scope: "read" });
  expect(key.scope).toBe("read");
  expect(key.createdAt).toBeInstanceOf(Date);
});

// GREEN: minimal code to pass
async function createApiKey(userId, opts) {
  return db.apiKeys.create({ userId, scope: opts.scope, status: "active" });
}

// REFACTOR: extract duplication, deepen modules
```

Repeat for each issue — one RED→GREEN cycle at a time, vertical slice by vertical slice.

---

**Result**: You've gone from a vague idea to deployed, tested feature in 6 skills — each one enforcing quality at its specific gate.

## Manual Installation

If you prefer not to use the CLI:

### OpenCode

```bash
# Clone the repo
git clone https://github.com/atalariq/skills

# Symlink skills to OpenCode skills directory
ln -s $(pwd)/skills/setup ~/.config/opencode/skills/setup
ln -s $(pwd)/skills/planning/grill-me ~/.config/opencode/skills/grill-me
# ... repeat for each skill

# Or install as OpenCode plugins (for git-guardrails)
cp skills/git-guardrails/opencode-block-dangerous-git.ts .opencode/plugins/git-guardrails.ts
```

### Hermes Agents

```bash
git clone https://github.com/atalariq/skills

# Symlink skills
ln -s $(pwd)/skills/setup ~/.hermes/skills/setup
ln -s $(pwd)/skills/planning/grill-me ~/.hermes/skills/grill-me
# ... repeat for each skill

# Configure git-guardrails hook
chmod +x skills/git-guardrails/hermes-block-dangerous-git.sh
# Add to ~/.hermes/config.yaml hooks block
```

## Credits

Several skills adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT License):

| Skill | Source |
|-------|--------|
| `setup-workflow` | adapted from `setup-matt-pocock-skills` + `setup-skills` merge |
| `grill-idea` | evolved from `grill-me` (direct copy, reworked as ideation tool) |
| `grill-plan` | adapted (added domain-term-only rule) |
| `write-prd` | adapted (`/setup-workflow` + auto-run fallback) |
| `write-todo` | adapted (`/setup-workflow` + auto-run fallback) |
| `implement` | derived from `test-driven-dev` (adapted from mattpocock, rewritten as general) |
| `improve-codebase` | adapted (cross-refs fixed, Explore generalized) |
| `session-save` | direct copy (already generic) |
| `manage-skills` | expanded from `write-a-skill` (added review + grill modes) |

Original skills: `vertical-slice`, `api-design-review`, `git-guardrails`, `manage-skills`, DevOps placeholders.

## License

MIT — same as upstream [mattpocock/skills](https://github.com/mattpocock/skills).
