# Authoring good SKILL.md files

The single source of truth for how skills are written in this repo. Grounded in
Anthropic's official guidance and Matt Pocock's `mattpocock/skills`, reconciled
with this repo's house rules. Every rule below traces to a primary source (see
[References](#references)).

> House rules that are **stricter** than the platform (line cap, no
> anti-pattern sections, no auto-chains) are marked **[house]**. Everything else
> is platform guidance you should not violate.

## 1. What a skill is

A skill is a **self-contained directory**: a required `SKILL.md` (YAML
frontmatter + markdown body) plus optional bundled folders (`references/`,
`platforms/`, scripts, assets) that the agent loads only when needed. [1][2]

## 2. Frontmatter: two required fields, nothing speculative

```yaml
---
name: skill-name
description: <what it does> + <when to use it, with trigger phrases>
---
```

- **`name`** — must match the skill's folder slug. Lowercase letters, numbers,
  and hyphens only; ≤64 chars; cannot start/end with a hyphen; must not contain
  `anthropic` or `claude`. [1][3]
- **`description`** — non-empty, ≤1024 chars, no XML tags. This is the highest-
  leverage line in the file (see §3). [1][3]
- **Optional, only when functional:** `argument-hint` (user-invoked skills that
  take an argument) and `disable-model-invocation: true` (router/terminal skills
  that must run _only_ on explicit user invocation, e.g. `ask-fable`,
  `fable-prompt`). Don't add optional keys speculatively. **[house]**

> The "max 200 chars" figure some older Help Center copy shows is **stale** —
> the current limit is 1024. [3]

## 3. The description is the product

`name` + `description` are the _only_ text preloaded into the system prompt; the
body is not read until the skill triggers. [2][4] So the description alone
decides whether the skill ever fires. Write it to these rules:

1. **Third person.** "Assume a plan has already failed and work backwards…" not
   "I help you find failure modes." [4]
2. **State both what it does AND when to use it.** Put _all_ "when to use"
   information here, not in the body. [2][5]
3. **Load it with trigger phrases** — the exact words a user would naturally
   say. `pre-mortem`'s description is the model: it lists `"pre-mortem"`,
   `"what could go wrong"`, `"red team this"`, `"find the holes"`. [4][6]
4. **Be a little pushy.** Claude has a measured tendency to _under_-trigger
   skills. Instruct use even when the user doesn't say the skill's name
   ("…even if they don't explicitly ask for an audit"). Balance with specificity
   so it doesn't fire on everything. [4][7]
5. **Front-load the key use case.** The combined description text is truncated
   around 1,536 chars in the skill listing; trailing keywords get dropped, so
   lead with the most important trigger. [8]

**Weak vs. strong:**

> ❌ `Help you choose between known options.`
> ✅ `Compare known alternatives and pick one with a structured trade-off
analysis. Use when the user has two or more concrete options and needs to
choose. Trigger on "help me decide", "which should I pick", "X vs Y",
"compare these options".`

## 4. Progressive disclosure: the cost model that drives every layout choice

Skills load in three levels. Author to keep the always-on cost tiny: [2][7]

| Level | What                                   | When loaded                  | Budget                         |
| ----- | -------------------------------------- | ---------------------------- | ------------------------------ |
| 1     | `name` + `description`                 | Always, at startup           | ~100 tokens                    |
| 2     | `SKILL.md` body                        | On trigger                   | <500 lines / <5k tokens [5][7] |
| 3     | Bundled files (`references/`, scripts) | Only when referenced by name | Effectively unbounded [1]      |

**Implication:** the body persists in context across turns — every line is a
_recurring_ cost, not a one-time read. [9] Keep it lean; push heavy reference
detail (templates, formats, long examples) into `references/` and point to it by
name.

## 5. The body: protocol, not prose

- **State what to do, not why.** Skip motivation and narration — the agent
  doesn't need to be convinced. [9]
- **For prompt-driven skills, declare the mode and lay out a numbered process.**
  Matt Pocock's `setup-matt-pocock-skills` is the canonical example: it says
  it's prompt-driven, then walks Explore → Present → Confirm → Write → Done. [6]
- **Fold guards into the step where they apply.** No standalone `## Pitfalls`,
  `## Anti-patterns`, `## When NOT to use`, or `## Calibration` sections —
  inline the rule where it bites. **[house]** [ADR-004]
- **Suggest next steps; never auto-chain.** The skill recommends what to run
  next; the user decides. **[house]**

## 6. Scope: do one thing

One skill = one job. If you need "and" to describe it, split it. **[house]**
This mirrors Anthropic's "small, composable" design principle. [7]

## 7. Size: tighter than the platform max

Platform soft cap is <500 lines. **This repo targets 40–60 lines; >80 lines is a
smell — refactor.** **[house]** These prompt-driven productivity skills are
simple enough that the stricter cap keeps them sharp and cheap, consistent with
the "keep the body concise" principle in §4. The CI validator fails above 80.
Line count is the only enforced size budget — this repo doesn't define a
separate word cap.

## 8. Checklist before you ship

- [ ] `name` matches folder, valid chars, ≤64, no reserved words
- [ ] `description`: third person, what + when, trigger phrases, front-loaded, ≤1024
- [ ] Only functional frontmatter keys present
- [ ] Body under 80 lines, states what-to-do not why
- [ ] Numbered process; execution mode declared if prompt-driven
- [ ] No `## Pitfalls`, `## Anti-patterns`, `## When NOT to use`, or
      `## Calibration` sections; guards inlined
- [ ] No auto-chaining
- [ ] Heavy detail moved to `references/`
- [ ] Registered in `skills.sh.json`, README table, and `CONTEXT.md`

## 9. Automated enforcement

`.github/workflows/validate-skills.yml` runs on every push/PR and fails the
build on: missing/invalid frontmatter, `name` not matching its folder or
failing the charset/length/reserved-word rule, `description` empty or over
1024 chars, a skill directory with no `SKILL.md`, a body over 80 lines, a
banned section header, markdownlint errors, or a skill missing from
`skills.sh.json`/README/`CONTEXT.md`. This is the enforceable subset of the
checklist above, not a replacement for it — if you add a rule to this doc,
add its check to the workflow too.

## References

Primary (Anthropic + Matt Pocock), all cross-verified:

1. anthropics/skills — https://github.com/anthropics/skills
2. Agent Skills overview — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
3. Frontmatter spec / skill-development — https://github.com/anthropics/claude-code/blob/main/plugins/plugin-dev/skills/skill-development/SKILL.md
4. Skill authoring best practices — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
5. skill-creator SKILL.md — https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md
6. Matt Pocock — https://github.com/mattpocock/skills (`setup-matt-pocock-skills/SKILL.md`)
7. Engineering blog: Equipping agents for the real world with Agent Skills — https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
8. Claude Code skills docs — https://code.claude.com/docs/en/skills
9. Claude Code skills docs (per-turn token cost) — https://code.claude.com/docs/en/skills

Video referenced in the research brief (Matt Pocock, https://www.youtube.com/watch?v=UNzCG3lw6O0)
was not directly citable from transcript; his guidance here rests on his repo's SKILL.md files.
