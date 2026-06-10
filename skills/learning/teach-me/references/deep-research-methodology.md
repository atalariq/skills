# Deep Research Methodology — Reverse-Engineering for Mastery

Use when the user wants to deeply *understand* a domain before building anything. The goal is mastery, not speed.

## The Pattern

### 1. Anchor on Concrete Examples

Don't start with abstract theory. Pick 2-3 existing artifacts the user already admires and reverse-engineer their decisions.

For a design system: pick colorschemes (Flexoki, Gruvbox, Everforest).
For a codebase: pick libraries in the same space.
For a product: pick competitors the user respects.

### 2. Reverse-Engineer, Don't Just Describe

For each example, ask:

- **What's the philosophy?** What explicit constraint or metaphor does the author state?
- **What's the anchor decision?** The one choice everything else radiates from (the paper color, the green accent, the retro mood).
- **What's the architecture?** How are the pieces organized? Naming conventions, tier systems, scale structures.
- **What tradeoffs did they make?** Contrast vs comfort? Flexibility vs simplicity? Warm vs cool?
- **What inspired them?** Trace their influences — visible DNA from prior work.

### 3. Cross-Analyze for Patterns

After individual deep-dives, compare across examples:

- What do they all do? (Universal principles)
- What do they disagree on? (Taste, philosophy, audience)
- What naming conventions work at scale?
- What portability strategies succeed?

### 4. Extract Applicable Principles

Turn observations into questions the user must answer for their own work:

- "What's YOUR metaphor?"
- "What's YOUR anchor?"
- "Warm or cool? And why?"
- "Configurable or opinionated?"

### 5. Scaffold Before You Write

Before the first research document:

- Create repo structure (README, research/, tokens/)
- Set up a kanban board with dependency-linked tasks
- Write a research index mapping all tracks
- Install relevant tooling (skills, taps, CLI tools)

This turns research from "I'm just reading" into "I have a project with visible progress."

### 6. Write One Deep Document as Anchor

The first research document should be substantial (15-20KB, 400+ lines). It sets the bar for the rest of the research. It also gives the user immediate value — they can read it, share it, reference it.

### 7. Map Remaining Tracks as Stubs

List all remaining research tracks with:
- Priority (high/medium/low)
- Dependencies
- Kanban task links

This communicates scope and lets the user choose what's next.

## Example: Design System Research

```
1. Anchor: Flexoki, Everforest, Gruvbox (3 colorschemes user loves)
2. Reverse-engineer: philosophy, anchor, architecture, tradeoffs, inspirations
3. Cross-analyze: warmth strategies, contrast philosophies, naming conventions
4. Extract: "What's our metaphor? Warm or cool? Single or configurable contrast?"
5. Scaffold: repo + README + kanban with 14 linked tasks
6. Anchor doc: research/colorscheme-analysis.md (429 lines, 20KB)
7. Stubs: 7 remaining research tracks mapped in research/README.md
```

## Pitfalls

- **Don't start with theory.** "Color theory" as a first document is abstract and unmotivated. Start with *reverse-engineering something they love*, then backfill theory as needed.
- **Don't skip scaffolding.** Without a kanban and research index, the project feels like reading, not building. Visible structure = sustained momentum.
- **One deep doc > five shallow ones.** The first document should be substantial enough to reference later. It sets quality expectations.
