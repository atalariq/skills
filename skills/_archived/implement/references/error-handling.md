# Error Handling

When the `implement` skill encounters failures, follow this strategy.

## Retry Strategy

**Max 3 retries per failure.** After the third failed attempt, stop and escalate.

| Attempt | Action                                                                             |
| ------- | ---------------------------------------------------------------------------------- |
| 1st     | Re-read the failing test output. Fix the immediate cause.                          |
| 2nd     | Read the relevant source file again. Check imports, interface contracts, edge cases. |
| 3rd     | Step back — re-read the AC and compare with your implementation. Broader fix.       |
| 4th+    | **STOP.** Present the failure, what you tried, and ask the user.                    |

## When to Escalate

Stop and ask the user when:

- **Persistent test failure** — same test fails after 3 fix attempts
- **Ambiguous AC** — the acceptance criteria can be interpreted multiple ways; you need the user to clarify
- **Missing context** — the issue references code, files, or concepts you cannot find
- **Conflicting requirements** — two ACs contradict each other, or the AC contradicts existing behavior
- **Blocked by dependency** — a required package, API, or service is unavailable
- **Architecture decision needed** — the implementation requires a trade-off not covered by existing ADRs; suggest creating an ADR to record the decision

## What to Report

When escalating, include:

1. What you were trying to do
2. What went wrong (exact error message or conflicting AC text)
3. What you tried (all 3 attempts)
4. What you need from the user (clarification, decision, access)
