# atalariq/skills

A personal productivity skills collection for AI assistants. Markdown-based, no runtime required.

Works with OpenCode, Claude Code, Gemini CLI, Cursor, Copilot, and most other AI coding assistants.

Built on the [Agent Skills](https://agentskills.io/) open standard.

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

- **Ideas** — `grill-idea` to explore and validate ideas, `grill-decision` to pick between options
- **Learning** — `teach-me` for structured, mission-based learning
- **Capture** — `note` to save insights and references
- **Session continuity** — `session-save` and `session-load` to pause and resume work
- **Token efficiency** — skills are concise (40-60 lines), with no mandatory ceremony
- **Platform agnostic** — pure markdown works with every major AI assistant

> **For software engineering projects:** I prefer [OpenSpec](https://github.com/Fission-AI/OpenSpec) or [Superpowers](https://github.com/obra/superpowers) for full pipeline SE work. This collection is for productivity, learning, and ideation.

## Active Skills

| Skill | Description |
|-------|-------------|
| [`grill-idea`](skills/brainstorming/grill-idea/SKILL.md) | Explore and validate ideas before committing to a project. |
| [`grill-decision`](skills/brainstorming/grill-decision/SKILL.md) | Help you choose between known options. |
| [`teach-me`](skills/learning/teach-me/SKILL.md) | Learn a topic through structured missions with knowledge, practice, and feedback loops. |
| [`note`](skills/flow/note/SKILL.md) | Capture an insight, thought, or reference to a file. |
| [`session-save`](skills/flow/session-save/SKILL.md) | Save the current session state for later resumption. |
| [`session-load`](skills/flow/session-load/SKILL.md) | Load a handoff document and resume from a previous session. |

## Archived Skills

Software engineering pipeline skills have been archived to `skills/_archived/`:
`setup-workflow`, `grill-plan`, `write-prd`, `write-todo`, `implement`, `tdd`, `dispatch`, `code-review`, `context-sync`, `improve-codebase`, `worktree`.

These are kept for reference but are no longer maintained. I prefer battle-tested external frameworks for SE work.

## Skill Authoring Principles

1. **Do One Thing and Do It Well.** One skill = one job. If you need "and" to describe it, split it.
2. **SKILL.md = protocol only.** Process steps + inline guards. Heavy content goes in `references/`.
3. **Target 40-60 lines.** Over 80 lines = smell. Refactor.
4. **No Pitfalls/Anti-patterns sections.** Fold rules into the process steps where they apply.
5. **No auto-chains.** Skills suggest next steps; user decides.
6. **Frontmatter schema:** `name` + `description` only. Optional: `argument-hint`.

## Origins

Several skills were adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT License):
- `teach-me` — adapted from `teach`
- `session-save` — adapted from `handoff`

Original skills: `grill-idea`, `grill-decision`, `note`, `session-load`.
