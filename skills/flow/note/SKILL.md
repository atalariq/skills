---
name: note
description: Capture an insight, thought, or reference to a file. Use when you want to save something for later without losing context.
argument-hint: "What would you like to capture? (optional — defaults to ~/Grimoire/Inbox/YYYY-MM-DD-[slug].md)"
---

# Note — Capture Insight

Save a thought or reference to a file.

## Process

### 1. Determine target

If the user passed a path as argument, use it. Otherwise default to `~/Grimoire/Inbox/YYYY-MM-DD-[slug-from-title].md`.

### 2. Write

Create the file with a timestamp:

```markdown
## YYYY-MM-DD HH:MM

[Content]

**Source:** [where it came from]
**Tags:** [relevant tags]
```

### 3. Confirm

Say: "Saved to [path]."
