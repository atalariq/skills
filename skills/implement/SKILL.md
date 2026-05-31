---
name: implement
description: Execute an issue or task — write code to satisfy acceptance criteria, run tests, commit. Use when you have a validated issue from write-todo and are ready to implement.
---

# Implement — Execute an Issue

Take a validated issue from the pipeline and implement it.

## Process

### 1. Read the issue

Fetch the issue body, acceptance criteria, and any related spec. Confirm with the user: "Implementing issue #[N] — correct?"

### 2. Set up worktree

```bash
git worktree add ../<project>-<feature> -b feat/<feature>
cd ../<project>-<feature>
```

### 3. Implement

Follow the issue's acceptance criteria. Write code that satisfies each criterion. Run existing tests to confirm nothing breaks.

**Keep it minimal:** implement the criteria, nothing more. No speculative features.

### 4. Commit

```bash
git add -A
git commit -m "feat: <summary of what was implemented>"
```

### 5. Next steps

- **Local tests pass?** → Suggest `code-review` next.
- **Tests fail?** → Fix until they pass.
- **Architecture question emerged?** → Suggest `adr` to record the decision.
