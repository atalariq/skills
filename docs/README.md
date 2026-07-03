# docs/ — conventions, ADRs, playbooks

**Artifact type:** reference material for humans — decision records, authoring
rules, worked walkthroughs, and conventions. Nothing here is pasted into a chat
or invoked by an agent.

**Use when** you need the reasoning behind a repo decision (`adr/`), the house
rules for writing a skill (`authoring-skills.md`), the pipeline walkthrough
(`playbook-ideation-to-fable.md`), or an output convention (`safe-md.md`).

## Why there is no tutor / force-fundamentals skill

Learning mode — no answer-dumping, retrieval before correction, hints not
fixes, staying in the zone of proximal development, one concept at a time — is
deliberately not a skill. One skill = one job, and a tutor posture is not a job
you invoke; it's an always-on behavior. It therefore lives as a Learning-mode
block in every `llm-settings/*.md`, where it shapes every session. The learning
skills (`teach-me`, `feynman`, `quiz-me`) each do one concrete task on top of
that baseline.
