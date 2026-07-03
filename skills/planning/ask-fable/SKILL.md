---
name: ask-fable
description: Router for the ideation-to-Fable pipeline. Use when the user wants to plan something end-to-end for Claude Fable 5 — from a raw idea through validation to a loop-ready prompt — and hasn't specified which stage to start at.
disable-model-invocation: true
---

# Ask Fable

Points to the right skill for wherever the user is in the pipeline. Doesn't do the work itself — the named skill does.

## Pipeline

```text
ideation        -> is this a real problem, worth building?
  |
grilling        -> resolve the decision tree, lock the design
  |
steelman / pre-mortem (conditional) -> stress-test before committing
  |
fable-prompt    -> translate the resolved plan into a Fable-ready prompt
```

## Routing logic

Ask the user, if not already clear from context: "Where are you in this — do you have a raw idea, a design that needs stress-testing, or a resolved plan ready to hand to Fable?"

| User's state                                                | Route to                                             |
| ----------------------------------------------------------- | ---------------------------------------------------- |
| Raw idea, unsure if worth pursuing                          | `ideation`                                           |
| Idea validated, need to lock the design                     | `grilling`                                           |
| Design locked, high-stakes or competitive (novelty matters) | `steelman` and/or `pre-mortem` before `fable-prompt` |
| Design locked, low-stakes / personal tool                   | Skip straight to `fable-prompt`                      |
| Plan fully resolved, need the actual prompt                 | `fable-prompt`                                       |

## Completion criterion for the whole pipeline

The user has a Fable prompt (goal / constraints / feedback signal / stop condition) that traces back to a validated problem and a resolved decision tree — not a prompt written from a raw idea with no stress-testing.

Hand off immediately — don't inline the named skill's logic. If the user already knows which skill they want, they invoke it directly.
