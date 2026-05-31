# Verification

After all tasks are implemented, run these checks before committing.

## Self-Review Checklist

### Acceptance Criteria Cross-Check

Go through each AC in the issue and verify:

```
AC 1: "Users can register with email and password" → ✅ RegisterHandler in auth.go:42
AC 2: "Invalid emails return 400"              → ✅ validateEmail in auth.go:67
AC 3: "Duplicate emails return 409"            → ✅ Check in RegisterHandler line 58
```

- Each AC must map to at least one concrete code location
- If an AC has no matching implementation, it was missed — implement it now
- If you implemented something not covered by any AC, remove it

### Scope Check

Scan for code outside the issue scope:

- [ ] No speculative features (code for future ACs not in this issue)
- [ ] No unnecessary refactors of unrelated code
- [ ] No additional dependencies added without AC justification
- [ ] No API surface changes beyond what the ACs require

### Code Quality Quick Scan

- [ ] Naming follows existing conventions in the project
- [ ] Error handling is consistent with neighboring code
- [ ] No commented-out code or debug logging left in
- [ ] Imports are used (no unused imports)

### Commit Check

- [ ] Commit message follows conventional commit format (`feat:`, `fix:`, `refactor:`, etc.)
- [ ] Commit message summarizes WHAT was done, not HOW
- [ ] Only intended files are staged (`git status` review)

## Running Tests

After self-review passes, run the full test suite one final time before committing:

```bash
# Examples — use the project's test command
go test ./...          # Go
vitest run             # Vite/JS-TS
pytest                 # Python
cargo test             # Rust
```

If any test fails, go back to the error handling strategy in [error-handling.md](error-handling.md).
