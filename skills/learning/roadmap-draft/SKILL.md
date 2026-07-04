---
name: roadmap-draft
description: Draft a learning roadmap note for a topic — ordered stages with curated references and exploratory questions the learner answers themselves, never pre-written answers or summaries. Use when the user wants to plan how to learn something before diving in. Trigger on "roadmap for X", "how should I learn X", "draft a roadmap", "plan my learning", or when the user names a topic they intend to study but has no structure for it yet.
---

# Roadmap Draft

Draft a markdown roadmap note that maps how to learn a topic. A roadmap is a map, not the territory: it points at sources and open questions — it never answers them. If a draft sentence explains the topic, that's a finished answer; cut it.

## Process

### 1. Read vault conventions

Ask the user for their `VAULT-CONVENTIONS.md` (or check the vault root for one) and follow its frontmatter, naming, linking, and placement rules for the note you write. No conventions file → plain markdown, no frontmatter, saved where the user says.

### 2. Scope

Ask, one question at a time, whatever isn't already stated: the goal (what should the user be able to _do_?), current level, and rough time budget. Skip questions the user already answered.

### 3. Draft stages

Break the topic into 3–6 ordered stages, prerequisites first. Each stage gets:

- **Goal** — one line, phrased as an ability ("can explain X", "can build Y")
- **References** — 2–4 real, checkable sources (books, docs, papers, courses), with the specific chapter or section when possible. Never invent a source; if unsure one exists, verify or say so.
- **Exploratory questions** — 3–5 open questions the references can answer but this note must not. No question may contain or imply its own answer.

### 4. Write the note

Write the roadmap as one note per the conventions from step 1. Before saving, sweep the draft: any sentence that defines, explains, or summarizes the topic itself gets deleted — only goals, sources, and questions survive.

### 5. Hand off

Show the note path. Suggest working through stage 1's references, then `note-review` on the notes the user writes, or `quiz-me` to test a finished stage — the user decides; don't run them yourself.
