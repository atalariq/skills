# skills/ — agent-invoked skills

**Artifact type:** Agent Skills ([agentskills.io](https://agentskills.io/) spec) — interactive,
often tool-aware protocols that an AI agent loads on demand (slash command or
auto-trigger from the `description`).

**Use when** the job is multi-step and interactive: the agent asks questions,
reads files, or runs a protocol over several turns. For one-shot text you paste
into any chat yourself, use [`prompts/`](../prompts/) instead.

Categories: `planning/`, `critique/`, `learning/`, `flow/`, `meta/`.
Retired SE-pipeline skills live in `_archived/`.

One skill = one job. Authoring rules: [`docs/authoring-skills.md`](../docs/authoring-skills.md).
