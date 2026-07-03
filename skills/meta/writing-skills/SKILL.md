---
name: writing-skills
description: Author or review a SKILL.md so it triggers reliably and stays lean. Use when the user is creating a new skill, editing an existing one, or asks whether a skill is well-written. Trigger on "write a skill", "create a skill", "new SKILL.md", "review this skill", "is this skill good", "improve this skill's description", or any time the user is working on the frontmatter or body of a SKILL.md. The description is the highest-leverage part — fix it first.
---

# Writing Skills

Prompt-driven skill. The full cited rationale lives in
[`docs/authoring-skills.md`](../../../docs/authoring-skills.md) — this is the
working protocol. When authoring, follow the numbered process; when reviewing,
run the checklist in step 4 against the existing file.

## Process

### 1. Clarify the one job

Ask what single job the skill does. If it needs "and" to describe it, split it
into two skills. Confirm before writing.

### 2. Write the frontmatter first

The `description` decides whether the skill ever fires — `name` + `description`
are the only text preloaded before the skill triggers. Write it to these rules:

- **Third person**, ≤1024 chars, no XML tags.
- State **what it does AND when to use it**, with the exact **trigger phrases** a
  user would say. Put all "when to use" info here, not in the body.
- Be slightly **pushy** — instruct use even when the user doesn't name the skill
  (Claude tends to under-trigger). Keep triggers specific enough not to fire on
  everything. **Front-load** the key use case.
- `name`: matches the folder slug, lowercase/digits/hyphens, ≤64 chars, no
  `anthropic`/`claude`.
- Only add `argument-hint` or `disable-model-invocation` if functional.

### 3. Write the body as protocol

- State **what to do, not why**. Numbered steps. Declare "prompt-driven skill"
  up front if non-deterministic.
- Fold guards into the step where they apply — no `## Pitfalls` / `## Anti-patterns`
  / `## When NOT to use` sections.
- Suggest next steps; never auto-chain.
- Target 40–60 lines; over 80 is a smell — move heavy detail (templates,
  formats, long examples) into a `references/` file and point to it by name.

### 4. Review checklist

- [ ] `name` matches folder, valid chars, ≤64, no reserved words
- [ ] `description`: third person, what + when, trigger phrases, front-loaded, ≤1024
- [ ] Only functional frontmatter keys
- [ ] Body <80 lines, what-to-do not why, no anti-pattern sections, no auto-chain
- [ ] Heavy detail in `references/`
- [ ] Passes markdownlint

### 5. Register and validate

Add the skill to `skills.sh.json`, the README table, and `CONTEXT.md`. Then run
the checks `.github/workflows/validate-skills.yml` runs in CI (§9 of the
guideline lists them).

### 6. Wrap up

Report the file path and which checklist items passed. Do not auto-chain.
