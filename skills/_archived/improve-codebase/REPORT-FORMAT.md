# Report Format — Markdown

The architectural review is written as a Markdown report, presented in the conversation or saved as a file. Diagrams use **Mermaid** (for flow/dependency graphs) or **ASCII art** (for simpler illustrations).

## Header

Repo name, date. No intro paragraph — straight into candidates.

## Candidate section

Each candidate is an `## Candidate N: Title` section:

```markdown
## Candidate 1: Collapse the Order intake pipeline

**Strength:** Strong
**Dependency category:** In-process

**Files:**
- `internal/order/handler.go`
- `internal/order/validator.go`
- `internal/order/repo.go`

**Problem:** Order intake is spread across 3 shallow modules that each pass data to the next with no behaviour change.

**Solution:** Merge `handler → validator → repo` into one `OrderIntake` module. Validation logic inlines into a single public method.

**Before:**
```mermaid
flowchart LR
  Handler --> Validator
  Validator --> Repo
  classDef shallow fill:#fef3c7,stroke:#f59e0b;
  class Handler,Validator,Repo shallow
```

**After:**
```mermaid
flowchart LR
  OI[OrderIntake] --> DB[(DB)]
  classDef deep fill:#0f172a,color:#fff;
  class OI deep
```

**Benefits:**
- Locality: bugs concentrate in one module
- Leverage: one interface, N callers
- Tests hit one public API, not three internal boundaries

**Wins:**
- Delete 2 files
- Tests become integration-style (real behaviour)
- Interface shrinks from 3 types to 1
```

## Diagram patterns

### Mermaid flowchart (for dependencies / call flow)

Use when the point is "X calls Y calls Z." Wrap each diagram before → after.

### Mermaid sequence diagram (for round-trip reduction)

```mermaid
sequenceDiagram
  participant C as Client
  participant A as OldAPI
  participant B as OldAPI2
  C->>A: POST /order
  A->>B: validate()
  B->>A: ok
  A->>C: 201
```

### ASCII art (for simple relationships)

When Mermaid is overkill:

```
Before:                   After:
┌──────────┐              ┌──────────────┐
│ Handler  │──→ Validator │  OrderIntake │──→ DB
│ (shallow)│    ┌───────┐ │   (deep)     │
└──────────┘    │  DB   │ └──────────────┘
┌──────────┐    └───────┘
│  Repo    │──→ DB
│ (shallow)│
└──────────┘
```

## Top recommendation section

After all candidates, add:

```markdown
## Top recommendation

**Candidate 1: Collapse the Order intake pipeline** — strongest signal (deletion test passes, 2 files deleteable), lowest risk (in-process deps), highest win (3 interfaces → 1). Start here.
```

## Tone

- Plain English
- Use glossary terms: **module, interface, depth, deep, shallow, seam, adapter, leverage, locality**
- No hedging ("might consider", "it's worth noting")
- Wins are concrete: "Delete 2 files", "Tests hit one interface", "Bugs concentrate in one place"
