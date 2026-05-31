# Refactoring

## When to Refactor

Only after ALL tests are GREEN. Never refactor while any test is RED.

Refactoring means changing internal structure without changing observable behavior. Tests are your safety net — they prove behavior is preserved.

## What to Look For

### 1. Duplication

Same logic in two places? Extract it.

```go
// Before: duplicated validation
func RegisterHandler(w http.ResponseWriter, r *http.Request) {
    if !strings.Contains(req.Email, "@") {
        http.Error(w, "invalid email", 400)
        return
    }
}

func UpdateProfileHandler(w http.ResponseWriter, r *http.Request) {
    if !strings.Contains(req.Email, "@") {
        http.Error(w, "invalid email", 400)
        return
    }
}

// After: extracted
func validateEmail(email string) error {
    if !strings.Contains(email, "@") {
        return errors.New("invalid email")
    }
    return nil
}
```

### 2. Deepen Modules

Move complexity behind a simple interface. A deep module has a small interface (few public methods) and a deep implementation (handles complexity internally).

**Signs a module can be deepened:**
- Too many public methods exposing internal details
- Callers repeatedly compose the same sequence of calls
- Implementation details leaking through the interface

### 3. SOLID (Where Natural)

- **Single Responsibility:** Does this type do one thing?
- **Open/Closed:** Can behavior be extended without modifying existing code?
- **Dependency Inversion:** Do high-level modules depend on abstractions, not concretions?

### 4. New Insights

After implementing the feature, does the new code reveal something about existing code that should change? Does it suggest a different abstraction?

## Safety Rules

```
[ ] Run tests after EACH refactor step — never batch refactors
[ ] If a test fails, revert and understand why before trying again
[ ] Don't add features during refactoring — separate commit
[ ] Stop if you're unsure whether behavior changed
```
