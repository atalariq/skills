---
name: session-load
description: Load a handoff document and resume context from a previous session. Use when starting a new session that should continue previous work, or when user says "continue where I left off".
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
- What was accomplished
- Next session
- Suggested skills

### 3. Load

Print a structured summary. Load suggested skills if they still exist. Ignore stale references.

### 4. Proceed

Ask: "Ready to continue? If the plan has changed, let me know."
