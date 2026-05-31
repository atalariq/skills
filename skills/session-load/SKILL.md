---
name: session-load
description: Load a handoff document and resume context from a previous session. Use when starting a new session that should continue previous work, or when user says "continue where I left off" or "load last session."
argument-hint: "Path to handoff file (optional — defaults to newest /tmp/handoff-*.md)"
---

# Session Load — Resume From Handoff

Load a `session-save` handoff document and set up context to continue work.

## Process

### 1. Find the handoff file

If the user passed a path as argument, use it directly.

Otherwise, find the newest file matching `/tmp/handoff-*.md`:

```bash
ls -t /tmp/handoff-*.md 2>/dev/null | head -1
```

If no handoff file exists, say so and ask the user for context about what they want to continue.

### 2. Parse the handoff

Read the file. Extract these sections:

- **What was accomplished** — what's already done
- **Next session** — what needs to happen now
- **Suggested skills** — which skills to load

### 3. Load context

Print a structured summary:

```
## Session Resume

**Previous focus:** [what was being worked on]
**Completed:**
- [item 1]
- [item 2]

**Next step:** [what to do now]
**Skills loaded:** [list]
```

Load any suggested skills listed in the handoff.

### 4. Proceed

Ask the user: "Ready to continue? If the plan has changed, let me know what's different."
