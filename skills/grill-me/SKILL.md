---
name: grill-idea
description: Brainstorm, ideate, and validate project ideas — from "what should I build?" to "is this idea worth it?" Use when user wants to generate ideas, explore opportunities, validate a concept, or decide what to work on next.
---

# Grill Idea — Brainstorming & Validation

Explore, generate, and validate ideas before committing to a project or plan.

Two modes detected from user input:

- **Generative** — user doesn't know what to build. Explore interests, pain points, opportunities.
- **Validation** — user has an idea. Stress-test it, check competition, assess viability.

## Process

### 1. Understand the user's state

Determine which mode based on how the user frames the request:

- "What should I build?" / "Ideas for..." / "Bingung mau bikin apa" → **Generative**
- "I'm thinking of building X" / "Apakah X worth it?" / "Is X a good idea?" → **Validation**

Ask **one question** to clarify direction:

- For generative: "What's your primary goal? (earning money, learning, portfolio, solving your own problem)"
- For validation: "What problem does this solve? Who is it for?"

### 2. Explore (when applicable)

Depending on the idea, do light research:

- Search for existing solutions: "who else is doing this?"
- Check market signals: "is this growing, saturated, or dead?"
- For generative ideas: suggest 2-3 directions based on user's skills and goals

Use web search for market research. Keep it concise — don't write essays.

### 3. Propose or Validate

**Generative mode:** Present 2-3 concrete ideas with:

- Brief description
- Why it fits the user's goal
- Rough effort estimate (weekend project? month-long?)
- Potential revenue / learning value

Let the user pick one, then explore deeper.

**Validation mode:** For the user's specific idea:

- What problem does it solve? Is the problem real?
- Who's the target audience? Are they reachable?
- Existing alternatives? How is this different/better?
- Biggest risks (technical, market, time)
- Recommendation: build, pivot, or skip

### 4. Wrap up

Summarize the outcome:

```
## Concept Note

**Idea:** [name]
**Status:** [validated / needs more research / just exploring]
**Next step:** [grill-plan / setup-workflow / research more / done]
**Notes:**
- Key insight
- Open questions
```

Save this to a file? Ask the user: "Want me to save this as a concept note?" If yes, save to `.hermes/ideas/<slug>.md`.

**Next action suggestions:**

| Scenario | Suggestion |
|----------|-----------|
| Validated idea + existing project | "Want to run `/grill-plan` against your project to stress-test this?" |
| Validated idea + new project | "Want to create a new repo and run `/setup-workflow` first?" |
| Non-technical / learning idea | "Here's your summary. Happy to explore more anytime." |
| Needs more research | "I can dig deeper into [specific area]. Just ask." |

Do NOT auto-chain to any skill. Wait for the user to decide.
