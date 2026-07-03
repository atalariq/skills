# prompts/ — paste-ready snippets

**Artifact type:** reusable, platform-agnostic prompt snippets — human-triggered
(Espanso `:ai`), one-shot, paste into any chat or coding agent (Claude, ChatGPT,
Gemini, CLI agents). Copy the body, fill the input slot at the bottom, send.

**Use when** you want to fire one prompt at any chat yourself. For interactive,
agent-loaded protocols, use [`skills/`](../skills/); for always-on platform
behavior, [`llm-settings/`](../llm-settings/).

## Two modes

Each snippet assumes one of:

- **Blind (webchat)** — no tool/filesystem access. The model reasons only
  from what you paste. These end with a paste marker (`Input:`, `[PASTE]`)
  and never tell the model to "explore" or "run" anything. Blindness is
  intentional, so they work the same across platforms.
- **Tooled (coding agent)** — the agent has repo/tool access and is told to
  explore and verify before asserting. Only use these where an agent can
  actually read the codebase.

When adding a snippet, decide its mode first — it changes the wording.

## Relationship to `skills/`

Skills are **agent-invoked**; these snippets are **human-triggered**. When a
snippet duplicates a skill, the skill is canonical:

- **Skill body is exactly what you'd paste** → the snippet is a symlink to the
  skill's `SKILL.md`. Espanso strips the YAML frontmatter on paste.
  Current symlinks: `decide.md`, `grill-me.md`, `resume.md`.
- **Paste content must differ from the skill body** → keep a separate plain
  file, with an HTML comment at the top justifying the divergence (Espanso
  strips the comment too). Current: `checkpoint.md`, `cli-prompt.md`.

Before adding a snippet that smells like an existing skill, pick one of those
two shapes. If the only difference would be format, symlink it.

Espanso reads this directory directly (`match/snippet.yaml` in the espanso
config: `find -L` over `prompts/*.md`, frontmatter/comments stripped via awk).

## Index

| File                      | Mode   | What it does                                                            |
| ------------------------- | ------ | ----------------------------------------------------------------------- |
| `audit-codebase.md`       | tooled | Audit a repo + review your proposals, compile a ranked follow-up list   |
| `review.md`               | blind  | Strict senior review of a plan/code chunk, with a verdict               |
| `decide.md` →             | blind  | Symlink to `decide` skill: compare options, committed recommendation    |
| `unstuck.md`              | blind  | Step back when going in circles: continue / reset / pivot               |
| `grill-me.md` →           | blind  | Symlink to `grilling` skill: one-at-a-time interview to pin down a plan |
| `cli-prompt.md`           | blind  | Generate an actionable prompt for a CLI coding agent                    |
| `checkpoint.md`           | blind  | Capture a state checkpoint for handoff to another model                 |
| `resume.md` →             | blind  | Symlink to `session-load` skill: resume from a state checkpoint         |
| `humanization.md`         | blind  | Full academic-essay humanization prompt                                 |
| `humanization-concise.md` | blind  | Compact version of the above                                            |

`safe-md.md` (copy-safe Markdown output) is a convention, not a prompt — it
moved to [`docs/safe-md.md`](../docs/safe-md.md).

## Conventions

- One file = one prompt. Name in kebab-case after the job it does.
- Open with an imperative line stating the job in one sentence.
- Use `## headers` only when the prompt is long; short ones stay flat.
- End with the input slot: `Input:`, `Task:`, `Checkpoint:`, or `[PASTE]`.
- Keep it tight. Cut filler; every line should earn its place.
- Bias toward leverage and the smallest change — don't write prompts that
  invite maximalist rewrites or overengineering.
