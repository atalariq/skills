# llm-settings/ — platform custom instructions

**Artifact type:** always-on custom instructions, pasted once into a platform's
settings (ChatGPT custom instructions, Claude profile/CLAUDE.md, Gemini personal
context). Not invoked per-task — they shape every response.

**Use when** you set up a new platform or revise your baseline behavior there.
For per-task text, use [`prompts/`](../prompts/); for agent protocols,
[`skills/`](../skills/).

| File          | Target                                  |
| ------------- | --------------------------------------- |
| `original.md` | Canonical full version, my voice        |
| `chatgpt.md`  | ChatGPT custom instructions (condensed) |
| `CLAUDE.md`   | Claude web/profile instructions         |
| `gemini.md`   | Gemini personal context + Gem variant   |

Every file carries the Learning-mode block (no answer-dumping, retrieval before
correction, hints not fixes, ZPD, one concept at a time) — see
[`docs/README.md`](../docs/README.md) for why that lives here and not in a skill.
