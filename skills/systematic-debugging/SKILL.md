---
name: systematic-debugging
description: Diagnose and fix bugs systematically — understand root cause before proposing a fix. Use when encountering unexpected behavior, test failures, or user-reported bugs.
---

# Systematic Debugging — Root Cause Before Fix

Don't guess. Understand the root cause before writing a fix.

## Process

### 1. Reproduce

Run the failing test or reproduce the bug manually. Capture the exact error or unexpected output.

### 2. Isolate

Find the minimal reproduction case. Which input triggers the bug? Which module, function, or state change?

Use binary search on the code path: comment out half, test, repeat until you isolate the responsible lines.

### 3. Understand root cause

Ask: *why* does this happen? Not "what code is broken" but "what assumption was wrong?"

- Was it a boundary condition? (off-by-one, empty state, null)
- A race condition? (async ordering, shared state)
- A misunderstanding of API behavior? (function didn't do what the name implied)
- A regression? (something that worked before, broken by a recent change — check `git log`)

### 4. Fix

Write the minimal fix. Then add a test that would have caught this bug before deployment.

### 5. Verify

- The original test passes
- The new regression test passes
- No existing tests broke
