# Project Context — atalariq/skills

## Active context

This project is a personal productivity skills collection.
Compliant with agentskills.io spec (18 active skills across 5 categories, all validated).

Categories: `planning/`, `critique/`, `learning/`, `flow/`, `meta/`.

When the user asks to create, review, or improve a skill — use the `writing-skills`
skill; authoring rules live in `docs/authoring-skills.md`.

## Domain vocabulary

- **Skill** — a SKILL.md document with YAML frontmatter and markdown instructions

### Planning

- **ideation** — explore and validate an idea before committing
- **decide** — compare known alternatives and pick the best one
- **grilling** — interview the user one question at a time to lock every design decision
- **fable-prompt** — translate a resolved plan into a Claude Fable 5 agent prompt
- **ask-fable** — router pointing to the right stage of the ideation-to-Fable pipeline

### Critique

- **steelman** — build the strongest opposing argument, then give an honest verdict
- **pre-mortem** — assume the plan failed and work backwards to find causes
- **source-audit** — evaluate an article/study/source for reliability

### Learning

- **teach-me** — structured learning through missions, practice, and feedback
- **feynman** — explain a concept simply, then diagnose and fix fuzzy understanding
- **quiz-me** — Socratic quiz that tests recall from simple to edge cases
- **roadmap-draft** — draft a learning roadmap of references and exploratory questions, never answers
- **note-review** — retrieval-first review of one note: quiz from memory, then reveal gaps
- **flashcard-draft** — turn a note into an Anki-import-ready tab-separated flashcard file

### Flow

- **note** — capture an insight to a file
- **session-save** — compact session into handoff document
- **session-load** — resume from handoff document

### Meta

- **writing-skills** — author or review a SKILL.md against the repo's authoring rules

### Shared concepts

- **ideation-to-Fable pipeline** — ideation → grilling → steelman/pre-mortem (conditional) → fable-prompt; see `docs/playbook-ideation-to-fable.md`
- **Mission** — a learning curriculum with objectives, milestones, and resources
- **Learning record** — documented evidence of learning progress
- **Zone of proximal development** — teaching just beyond what the learner can already do
