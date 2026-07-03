---
name: session-load
description: Load a handoff document and resume context from a previous session. Use when starting a session that should continue earlier work. Trigger on "continue where I left off", "resume", "load the handoff", "pick up from last time", or when the user references prior unfinished work at the start of a session.
argument-hint: "Path to handoff file (optional — defaults to newest /tmp/handoff-*.md)"
---

# Session Load — Resume From Handoff

Load a `session-save` handoff and set up context to continue.

## Process

### 1. Find the handoff file

If the user passed a path, use it. Otherwise find the newest `/tmp/handoff-*.md`:

```bash
ls -t /tmp/handoff-*.md 2>/dev/null | head -1
```

If none exists, say so and ask for context.

### 2. Parse

Extract:

- `## Accomplished`
- `## Next`
- `## Suggested Skills`

### 3. Load

Print a structured summary. Load suggested skills if they still exist. Ignore stale references.

### 4. Proceed

Ask: "Ready to continue? If the plan has changed, let me know."
