# Session Context — atalariq/skills

## Active context

This project is a collection of agent skills for OpenCode and Hermes.
Current focus: reshaping grill- skills into `grill-idea` and `grill-plan`.

## Domain vocabulary

- **Skill** — a SKILL.md document with YAML frontmatter and markdown instructions
- **Pipeline** — ordered chain of skills from ideation to implementation
- **grill-idea** — brainstorming/ideation/validation (ad-hoc)
- **grill-plan** — contextual plan validation with domain model
- **Auto-chain** — convention where one skill loads the next automatically
- **Plan mode** — mode where agent grills before implementing (for tools without native plan mode, `setup-workflow` acts as substitute)
