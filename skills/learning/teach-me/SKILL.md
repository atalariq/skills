---
name: teach-me
description: Learn a topic through structured missions with knowledge, practice, and feedback loops. Use when the user wants to learn something new, deepen a skill, or work through a curriculum over multiple sessions. Trigger on "teach me X", "help me learn X", "I want to get better at X", "start a lesson", or when the user wants guided practice rather than a one-off explanation.
argument-hint: "What topic or skill do you want to learn?"
---

# Teach Me — Structured Learning

Learn a topic through missions, practice, and feedback.

## Process

### 1. Resolve workspace

Default workspace: `~/Grimoire/Learning/`. If it doesn't exist, ask the user:
"Where do you keep your learning files?" Use their answer as the workspace root.

### 2. Mission check

If the user has an existing mission, load it. If not, create a new one using `references/MISSION-FORMAT.md`.

### 3. Zone calibration

Assess what the user already knows and what comes next. Use the zone of proximal development — just beyond what they can already do.

### 4. Teach

Knowledge → Practice → Feedback loop:

- **Knowledge**: Explain the concept using the mission's resources.
- **Practice**: Give an exercise or challenge.
- **Feedback**: Review the user's attempt, correct misconceptions, reinforce understanding.

Repeat until the user wants to stop or the mission is complete.

### 5. Save

Update the learning record using `references/LEARNING-RECORD-FORMAT.md`.

If the user explicitly asks for an HTML lesson, generate a self-contained HTML file using `references/LESSON-TEMPLATE.html`.

For research-based missions (reverse-engineering existing projects), see `references/deep-research-methodology.md`.
