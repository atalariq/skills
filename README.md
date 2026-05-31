# atalariq/skills

A collection of agent skills that form a pipeline from idea to implementation. Markdown-based, no runtime required — any AI coding assistant can load them.

Works with OpenCode, Codex, Claude Code, Gemini CLI, Cursor, Copilot, Hermes Agents, and most other AI coding assistants.

Built on the [Agent Skills](https://agentskills.io/) open standard

## Installation

```bash
npx skills add atalariq/skills
```

Or clone and copy the `skills/` directory to your agent's skills folder:

```bash
git clone https://github.com/atalariq/skills
cp -r skills/* /path/to/your/agent/skills/
```

## What It Is Used For

- **End-to-end pipeline** — from a rough idea to merged code, with quality gates at every step
- **Auto-chain** — each skill automatically loads the next, so you don't have to remember the sequence
- **Cross-session work** — `session-save` and `session-load` let you pick up where you left off across sessions
- **Token efficiency** — skills are concise (most under 100 lines), with no mandatory ceremony or CLI runtime
- **Platform agnostic** — pure markdown skills work with every major AI coding assistant

> **For large projects or team collaboration:** Consider [OpenSpec](https://github.com/Fission-AI/OpenSpec) (spec-driven, artifact-guided) or [Superpowers](https://github.com/obra/superpowers) (battle-tested methodology, 213k stars). This collection prioritizes lightness over ceremony — great for solo dev and rapid iteration, but not a replacement for full workflow frameworks.

## Pipeline

```text
                             ┌── implement (sequential)
                             │
setup-workflow  →  [grill-idea]  →  grill-plan  →  write-prd  →  write-todo  →  ├── tdd (test-first)
   (framework       (ideation,       (plan check)    (spec)      (breakdown)    │
    + config)        optional)                                                    └── dispatch (parallel)
```

1. **[`setup-workflow`](skills/setup-workflow/SKILL.md)** — Scaffold framework + config: AGENTS.md, specs/, docs/adr/, PLAN.md, issue tracker, triage labels, domain docs. Run first on any new repo.
2. **[`grill-idea`](skills/grill-idea/SKILL.md)** — Brainstorm, ideate, or validate an idea. (Optional — skip if you already have a concrete plan.)
3. **[`grill-plan`](skills/grill-plan/SKILL.md)** — Stress-test your plan against the domain model. Sharpens terminology, updates CONTEXT.md and ADRs.
4. **[`write-prd`](skills/write-prd/SKILL.md)** — Synthesize a PRD from the conversation and publish it to your issue tracker.
5. **[`write-todo`](skills/write-todo/SKILL.md)** — Break the PRD into independently-grabbable issues with dependency ordering. Each issue is a vertical slice (end-to-end through all layers).
6. **Execution** — Choose one:
   - **[`implement`](skills/implement/SKILL.md)** — Execute an issue sequentially: confirm scope, worktree, code, tests, AC cross-check, self-review, commit.
   - **[`tdd`](skills/tdd/SKILL.md)** — Stricter test-first discipline: RED-GREEN-REFACTOR cycle with vertical slices and integration-style tests.
   - **[`dispatch`](skills/dispatch/SKILL.md)** — Parallel execution: dispatch independent issues to subagents running `implement` concurrently.

## Walkthrough

### 1. Framework — setup-workflow

```
/setup-workflow
```

Creates AGENTS.md, specs/, docs/adr/, PLAN.md, .hermes/, and docs/agents/ (issue tracker config, triage labels, domain doc layout). Run once per repo.

### 2. Ideation — grill-idea (optional)

```
/grill-idea
I'm thinking about building a tool for X. Is it worth it?
```

Two modes:
- **Generative** — "What should I build?" Explores interests, pain points, market signals.
- **Validation** — "Is this idea worth it?" Stress-tests against competition and audience.

Outputs a validated concept. Skip this step if you already know what to build.

### 3. Plan — grill-plan

```
/grill-plan
I want users to be able to create and manage API keys for programmatic access.
```

The agent grills you on terminology, scope, lifecycle, and risks — updating CONTEXT.md and ADRs as decisions crystallize.

### 4. Spec — write-prd

```
/write-prd
```

Auto-chained from grill-plan. Synthesizes everything into a structured PRD (problem, user stories, implementation decisions, testing strategy) and publishes it to your issue tracker.

### 5. Breakdown — write-todo

```
/write-todo
```

Drafts issues as vertical slices (each cuts through all layers end-to-end). Quizzes you on granularity and publishes in dependency order with HITL/AFK classification.

### 6. Implement — implement / tdd / dispatch

```
/implement
```

Or for test-first discipline: `/tdd`. Or for parallel execution: `/dispatch`.

**`/implement`** — Sequential execution. Creates a worktree, confirms scope, works through tasks continuously, runs tests after each task, cross-checks ACs, self-reviews, and commits. Stops and asks when blocked or after 3 retry failures.

**`/tdd`** — Test-driven development. RED-GREEN-REFACTOR cycles with vertical slices (one test → one implementation → repeat). Tests verify behavior through public interfaces, not implementation details. For complex features where you want the safety net of a test suite.

**`/dispatch`** — Parallel execution. Scans `write-todo` issues, identifies independent tasks (different files, no shared state), dispatches subagents running `implement` concurrently, collects results, checks for conflicts, and runs the full test suite. For 2+ independent issues where speed matters.

### 7. Review — code-review

```
/code-review
```

Before merging, review the agent output for spec compliance, test quality, and architectural alignment. Critical issues block merge; warnings are advisory.

---

**After merging**, run `context-sync` to update CONTEXT.md and ADRs with decisions that emerged during implementation.

### Periodic: Architecture health — improve-codebase

```
/improve-codebase
```

When the codebase starts to feel tangled, run `improve-codebase` to surface architectural friction and propose refactoring candidates with before/after diagrams.

### Between sessions: Save and resume

At the end of a session, run `session-save` to create a handoff document. At the start of the next session, run `session-load` to pick up where you left off — it loads the suggested skills and prints a summary of what was accomplished.

## All Skills

### Setup
| Skill | Description |
|-------|-------------|
| [`setup-workflow`](skills/setup-workflow/SKILL.md) | Scaffold framework + config: AGENTS.md, specs, docs/adr, PLAN.md, issue tracker, triage labels, domain docs. Run first. |

### Planning
| Skill | Description |
|-------|-------------|
| [`grill-idea`](skills/grill-idea/SKILL.md) | Brainstorm, ideate, and validate project ideas. |
| [`grill-plan`](skills/grill-plan/SKILL.md) | Stress-test a plan against CONTEXT.md and ADRs. |
| [`write-prd`](skills/write-prd/SKILL.md) | Synthesize PRD from conversation → publish to issue tracker. |
| [`write-todo`](skills/write-todo/SKILL.md) | Break PRD into vertical slice issues with dependency order. |

### Coding
| Skill | Description |
|-------|-------------|
| [`implement`](skills/implement/SKILL.md) | Execute an issue: confirm, worktree, code, tests, AC cross-check, self-review, commit. |
| [`tdd`](skills/tdd/SKILL.md) | Test-driven development: RED-GREEN-REFACTOR with vertical slices. |
| [`dispatch`](skills/dispatch/SKILL.md) | Parallel execution: dispatch independent issues to subagents. |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Diagnose and fix bugs — root cause before fix. |

### Architecture
| Skill | Description |
|-------|-------------|
| [`improve-codebase`](skills/improve-codebase/SKILL.md) | Surface architectural friction, propose deepening opportunities. |
| [`code-review`](skills/code-review/SKILL.md) | Review agent-generated code for spec compliance and test quality. |
| [`adr`](skills/adr/SKILL.md) | Create lightweight Architecture Decision Records. |
| [`context-sync`](skills/context-sync/SKILL.md) | Update CONTEXT.md and ADRs after a feature merge. |

### Git
| Skill | Description |
|-------|-------------|
| [`worktree`](skills/worktree/SKILL.md) | Create, list, and remove git worktrees. |

### Productivity
| Skill | Description |
|-------|-------------|
| [`session-save`](skills/session-save/SKILL.md) | Compact the current conversation into a handoff document. |
| [`session-load`](skills/session-load/SKILL.md) | Load a handoff document and resume context from a previous session. |
| [`manage-skills`](skills/manage-skills/SKILL.md) | Create, review, or improve agent skills. |

## Skill Comparison

When you know one framework, here is how the skills map:

| Phase                       | atalariq/skills        | mattpocock/skills               | Superpowers                                       | OpenSpec         |
|-----------------------------|------------------------|---------------------------------|---------------------------------------------------|------------------|
| Ideation                    | `grill-idea`           | `grill-me`                      | `brainstorming`                                   | `propose`        |
| Domain validation           | `grill-plan`           | `grill-with-docs`               | (none)                                            | (none)           |
| Spec                        | `write-prd`            | `to-prd`                        | `writing-plans`                                   | proposal + specs |
| Task breakdown              | `write-todo`           | `to-issues`                     | (part of writing-plans)                           | `tasks.md`       |
| Implementation              | `implement`            | `tdd`                           | `test-driven-development` + `using-git-worktrees` | `apply`          |
| Implementation (Test-first) | `tdd`                  | `tdd`                           | `test-driven-development` + `using-git-worktrees` | `apply`          |
| Parallel exec               | `dispatch`             | -                               | `subagent-driven-development`                     | -                |
| Code review                 | `code-review`          | -                               | `requesting-code-review`                          | -                |
| Debugging                   | `systematic-debugging` | `diagnose`                      | `systematic-debugging`                            | -                |
| Worktree                    | `worktree`             | -                               | `using-git-worktrees`                             | -                |
| Meta / orientation          | `setup-workflow`       | `setup-matt-pocock-skills`      | `using-superpowers`                               | -                |
| Skill authoring             | `manage-skills`        | `write-a-skill`                 | `writing-skills`                                  | -                |
| Session save                | `session-save`         | `handoff`                       | -                                                 | `archive`        |
| Session load                | `session-load`         | -                               | -                                                 | -                |
| Post-merge sync             | `context-sync`         | -                               | -                                                 | -                |
| Architecture                | `improve-codebase`     | `improve-codebase-architecture` | -                                                 | -                |
| ADR                         | `adr`                  | -                               | -                                                 | -                |

Several skills adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT License):

| Skill | Source |
|-------|--------|
| `setup-workflow` | adapted from `setup-matt-pocock-skills` |
| `grill-idea` | evolved from `grill-me` (direct copy, reworked as ideation tool) |
| `grill-plan` | adapted (added domain-term-only rule) |
| `write-prd` | adapted (`/setup-workflow` + auto-run fallback) |
| `write-todo` | adapted (`/setup-workflow` + auto-run fallback) |
| `implement` | redesigned: continuous execution, self-review, AC cross-check, retry logic |
| `tdd` | original (adapted from mattpocock's TDD principles) |
| `dispatch` | original (parallel subagent dispatch) |
| `improve-codebase` | adapted (cross-refs fixed, Explore generalized) |
| `session-save` | direct copy (already generic) |
| `manage-skills` | expanded from `write-a-skill` (added review + grill modes) |

The pipeline structure and auto-chain convention were inspired by [OpenSpec](https://github.com/Fission-AI/OpenSpec) (spec-driven development) and [Superpowers](https://github.com/obra/superpowers) (7-step agentic methodology).

Original skills: `adr`, `code-review`, `context-sync`, `dispatch`, `session-load`, `systematic-debugging`, `tdd`, `worktree`.
