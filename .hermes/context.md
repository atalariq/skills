# Session Context — atalariq/skills

## Active context

This project is a collection of agent skills for OpenCode and Hermes.
Compliant with agentskills.io spec (15 skills, all validated).

When the user asks to create, review, or improve a skill — or says "grill this proposal" — always invoke `manage-skills` first. It handles proposal review, skill creation, and structural changes.

## Domain vocabulary

- **Skill** — a SKILL.md document with YAML frontmatter and markdown instructions
- **Pipeline** — ordered chain of skills from ideation to implementation
- **grill-idea** — brainstorming/ideation/validation (ad-hoc)
- **grill-plan** — contextual plan validation with domain model
- **implement** — execute an issue: worktree → code → test → commit
- **systematic-debugging** — root cause before fix
- **Auto-chain** — convention where one skill loads the next automatically
- **session-save** — compact session into handoff document
- **session-load** — resume from handoff document
- **context-sync** — update CONTEXT.md/ADRs after merge
- **Plan mode** — mode where agent grills before implementing (for tools without native plan mode, `setup-workflow` acts as substitute)
