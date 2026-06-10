# Batch Git Operations via execute_code

When you need to rename/reorganize many files across a repo, use `execute_code`
with the `hermes_tools` API. Don't shell-loop — Python handles edge cases better.

## Pattern

1. **Scan** — use `terminal()` to `find` all files
2. **Diff** — determine tracked vs untracked (`git ls-files`)
3. **Plan** — generate old→new pairs in Python, validate before executing
4. **Sort by depth** — shallow first for directories (parent before child)
5. **Execute** — `git mv` for tracked, `shutil.move()` for untracked

## Key pitfalls

### git mv fails silently on mixed states

If a folder rename crashes mid-batch, some files may be staged as deleted while
others are already moved. Fix with `git reset HEAD -- .` then `git checkout -- .`
before retrying. Always verify state between batches.

### git mv requires the source to exist in the index

Untracked files/dirs will fail with `fatal: source directory is empty`. Fall back
to `shutil.move()` for those. Check tracking with `git ls-files <path>`.

### Rename ordering matters

Directories must be renamed shallow-first, or child paths become invalid.
Sort by `path.count('/')` ascending.

### Edge cases to skip

- `.venv/`, `bin/`, `node_modules/`, `__pycache__/` — ecosystem dirs
- `pyproject.toml`, `pom.xml`, `uv.lock` — ecosystem files
- Third-party content (e.g., downloaded slide decks, reference books) — normalize
  the container folder only, preserve internal filenames if they carry semantic
  meaning from the source

## Normalization function

For kebab-case normalization with zero-padded numeric prefixes and ISO dates:

```python
import re

def normalize_name(name):
    """lowercase, kebab-case, no parens, zero-padded, ISO dates"""
    base, ext = os.path.splitext(name)
    new = base.lower()
    new = re.sub(r'[()]', '', new)
    new = re.sub(r'\s+', '-', new)
    new = re.sub(r'[,\'&+:;!]', '', new)
    new = re.sub(r'--+', '-', new)
    new = new.strip('-')

    # ISO date: 20250213 → 2025-02-13
    m = re.match(r'^(\d{4})(\d{2})(\d{2})(.*)', new)
    if m:
        new = f"{m.group(1)}-{m.group(2)}-{m.group(3)}{m.group(4)}"

    # Zero-pad: "p1-xxx" → "p01-xxx", "1-xxx" → "01-xxx"
    m = re.match(r'^(p?)(\d+)(-.*)?$', new)
    if m and len(m.group(2)) == 1 and m.group(3):
        new = f"{m.group(1)}0{m.group(2)}{m.group(3)}"

    return new + ext.lower()
```

## After execution

- `git status --short | wc -l` for overview
- `git status --short | grep "^?"` to spot untracked files needing `git add`
- `git add -A` to stage everything, then commit
