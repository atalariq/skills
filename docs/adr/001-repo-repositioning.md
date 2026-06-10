# ADR-001: Repo Repositioning — From SE Pipeline to Personal Productivity

## Status

Accepted

## Context

The repo started as a multi-agent software engineering pipeline: `grill-idea` → `grill-plan` → `write-prd` → `write-todo` → `implement`/`tdd`/`dispatch` → `code-review` → `context-sync`. This was ambitious but carried significant mental overhead:

- **Maintenance burden**: 16 skills with cross-references, auto-chains, and documentation drift
- **Cognitive load**: Remembering pipeline stages, auto-chain rules, and skill boundaries
- **Quality concerns**: Several skills were home-grown SE workflows that duplicate battle-tested external tools (OpenSpec, Superpowers)
- **Skill bloat**: The collection accumulated skills that were rarely used or partially implemented

The user prefers external SE frameworks for software work and wants the repo to focus on what matters most: productivity, learning, and session continuity.

## Decision

Reposition the repo from a multi-agent SE pipeline to a personal productivity skills backup.

## Consequences

### What was deleted
- `gitlab-pages-publisher` — Hermes-specific, no longer relevant
- `hermes-profile-hygiene` — Hermes-specific, no longer relevant

### What was archived
- 11 SE skills moved to `skills/_archived/`: `code-review`, `context-sync`, `dispatch`, `grill-plan`, `implement`, `improve-codebase`, `setup-workflow`, `tdd`, `worktree`, `write-prd`, `write-todo`
- `docs/agents/` moved to `skills/_archived/agents/`

### What was refactored
- `grill-idea` — cut from 81 to 45 lines. Removed dual-mode structure, Pitfalls section, and deep-research tangent.
- `session-save` — rewritten to 30 lines. Added numbered Process, removed Hermes references.
- `session-load` — cut from 61 to 40 lines. Removed verbose staleness logic and outdated examples.

### What was added
- `teach-me` — adapted from mattpocock/skills (MIT). Structured learning with missions, practice, and feedback.
- `teach-me-web` — web-based companion for Gemini Gems and ChatGPT GPTs. Manual LOAD→TEACH→SAVE sync protocol.

### What changed
- No more auto-chains. No more pipeline. Skills are independent.
- README, CONTEXT, AGENTS, CLAUDE, PLAN all rewritten.
- Skill Authoring Principles added to AGENTS.md (KISS + Do One Thing).

## Active skills

- `grill-idea` — explore and validate ideas
- `teach-me` — structured learning
- `teach-me-web` — learning via web chatbots
- `session-save` — pause and save
- `session-load` — resume from handoff

## Date

2026-06-10
