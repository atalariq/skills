# atalariq/skills

My complete personal AI workflow, as markdown — not just skills. Everything an
assistant needs to work the way I work: agent-invoked skills, paste-ready
prompts, platform custom instructions, and the conventions behind them. No
runtime required.

Works with OpenCode, Claude Code, Gemini CLI, Cursor, Copilot, and most other AI coding assistants.

Skills are built on the [Agent Skills](https://agentskills.io/) open standard.

## Four artifact types

| Directory                        | Artifact                                         | Triggered by                              |
| -------------------------------- | ------------------------------------------------ | ----------------------------------------- |
| [`skills/`](skills/)             | Agent Skills — interactive, multi-step protocols | the agent (slash command or auto-trigger) |
| [`prompts/`](prompts/)           | one-shot snippets, pasted into any chat          | me (Espanso `:ai`)                        |
| [`llm-settings/`](llm-settings/) | always-on custom instructions per platform       | pasted once into platform settings        |
| [`docs/`](docs/)                 | conventions, ADRs, playbooks                     | humans reading                            |

Skills are canonical: where a prompt duplicates a skill and the skill body is
paste-ready, the prompt is a symlink to the `SKILL.md` (Espanso strips the
frontmatter). Each directory's README says when to reach for it.

The core loop for anything non-trivial: **`ideation` → `grilling` →
`fable-prompt`** — validate the idea, interview until every decision is
explicit, then compile the resolved plan into an agent prompt with a goal,
constraints, feedback signal, and stop condition. Worked walkthrough:
[`docs/playbook-ideation-to-fable.md`](docs/playbook-ideation-to-fable.md).

## Installation

**Claude Code plugin marketplace** — installs all skills as `/skills:<name>`:

```bash
/plugin marketplace add atalariq/skills
/plugin install skills@atalariq
```

Then invoke, e.g. `/skills:ideation`, `/skills:pre-mortem`, `/skills:writing-skills`.

**Any other agent** — via the [Agent Skills](https://agentskills.io/) standard:

```bash
npx skills add atalariq/skills
```

Or clone and copy the `skills/` directory to your agent's skills folder:

```bash
git clone https://github.com/atalariq/skills
cp -r skills/* /path/to/your/agent/skills/
```

## What It Is Used For

- **Planning** — go from a raw idea to an executable prompt: `ideation` → `grilling` → `fable-prompt`, with `decide` for concrete choices and `ask-fable` to route you
- **Critique** — stress-test before you commit: `steelman`, `pre-mortem`, `source-audit`
- **Learning** — `teach-me` for mission-based curricula, `feynman` to understand deeply, `quiz-me` to test recall, `roadmap-draft` to plan the path, `note-review` to audit a note by retrieval, `flashcard-draft` to turn notes into Anki cards
- **Capture** — `note` to save insights and references
- **Session continuity** — `session-save` and `session-load` to pause and resume work
- **Token efficiency** — skills are concise (40-60 lines), with no mandatory ceremony
- **Platform agnostic** — pure markdown works with every major AI assistant

> **For software engineering projects:** I prefer [OpenSpec](https://github.com/Fission-AI/OpenSpec) or [Superpowers](https://github.com/obra/superpowers) for full pipeline SE work. This collection is for productivity, learning, and ideation.

## Active Skills

### Planning — shape, lock, and translate a plan

| Skill                                                   | Description                                                                                                        |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [`ideation`](skills/planning/ideation/SKILL.md)         | Explore and validate an idea before committing to a project.                                                       |
| [`decide`](skills/planning/decide/SKILL.md)             | Choose between known options with a structured comparison.                                                         |
| [`grilling`](skills/planning/grilling/SKILL.md)         | Interview you one question at a time until every design decision is explicit.                                      |
| [`fable-prompt`](skills/planning/fable-prompt/SKILL.md) | Translate a resolved plan into a Claude Fable 5 agent prompt (goal, constraints, feedback signal, stop condition). |
| [`ask-fable`](skills/planning/ask-fable/SKILL.md)       | Router that points you to the right stage of the ideation-to-Fable pipeline.                                       |

### Critique — stress-test a plan or source

| Skill                                                   | Description                                                                        |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [`steelman`](skills/critique/steelman/SKILL.md)         | Build the strongest version of the opposing argument, then give an honest verdict. |
| [`pre-mortem`](skills/critique/pre-mortem/SKILL.md)     | Assume the plan already failed and work backwards to find the causes.              |
| [`source-audit`](skills/critique/source-audit/SKILL.md) | Audit an article, study, or source for reliability before you rely on it.          |

### Learning — build and test understanding

| Skill                                                         | Description                                                                              |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [`teach-me`](skills/learning/teach-me/SKILL.md)               | Learn a topic through structured missions with knowledge, practice, and feedback loops.  |
| [`feynman`](skills/learning/feynman/SKILL.md)                 | Explain a concept as simply as possible, then find and fix where understanding is fuzzy. |
| [`quiz-me`](skills/learning/quiz-me/SKILL.md)                 | Run a Socratic quiz to test and solidify understanding of any topic.                     |
| [`roadmap-draft`](skills/learning/roadmap-draft/SKILL.md)     | Draft a learning roadmap of references and exploratory questions — never answers.        |
| [`note-review`](skills/learning/note-review/SKILL.md)         | Review one note by retrieval practice: quiz from memory first, then reveal gaps.         |
| [`flashcard-draft`](skills/learning/flashcard-draft/SKILL.md) | Turn a note into an Anki-import-ready flashcard file (tab-separated, zero hand-editing). |

### Flow — capture and session continuity

| Skill                                               | Description                                                 |
| --------------------------------------------------- | ----------------------------------------------------------- |
| [`note`](skills/flow/note/SKILL.md)                 | Capture an insight, thought, or reference to a file.        |
| [`session-save`](skills/flow/session-save/SKILL.md) | Save the current session state for later resumption.        |
| [`session-load`](skills/flow/session-load/SKILL.md) | Load a handoff document and resume from a previous session. |

### Meta — author the skills themselves

| Skill                                                   | Description                                                         |
| ------------------------------------------------------- | ------------------------------------------------------------------- |
| [`writing-skills`](skills/meta/writing-skills/SKILL.md) | Author or review a SKILL.md so it triggers reliably and stays lean. |

## Archived Skills

Software engineering pipeline skills have been archived to `skills/_archived/`:
`setup-workflow`, `grill-plan`, `write-prd`, `write-todo`, `implement`, `tdd`, `dispatch`, `code-review`, `context-sync`, `improve-codebase`, `worktree`.

These are kept for reference but are no longer maintained. I prefer battle-tested external frameworks for SE work.

## Skill Authoring

How to write a good SKILL.md is documented in
[`docs/authoring-skills.md`](docs/authoring-skills.md) — cited to Anthropic's
official guidance and Matt Pocock's [`mattpocock/skills`](https://github.com/mattpocock/skills).
The [`writing-skills`](skills/meta/writing-skills/SKILL.md) skill applies it
interactively when you create or review a skill.

House rules in brief: one skill = one job; SKILL.md is protocol only (heavy
detail → `references/`); target 40–60 lines (>80 = smell); no
Pitfalls/Anti-patterns sections; no auto-chains; frontmatter is `name` +
`description`, plus `argument-hint` / `disable-model-invocation` only when
functional.

## Origins

Several skills were adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT License):

- `teach-me` — adapted from `teach`
- `session-save` — adapted from `handoff`
- `session-load` — adapted from `handoff`

The planning, critique, and remaining learning skills (`grilling`, `steelman`, `pre-mortem`, `fable-prompt`, `ask-fable`, `feynman`, `quiz-me`, `source-audit`) were authored via Claude Web and adapted to this repo's authoring principles.

Original skills: `ideation`, `decide`, `note`.
