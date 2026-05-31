# agentskills.io Compliance Checklist

From the [official specification](https://agentskills.io/specification).

## Structure

```
skill-name/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
├── assets/           # Optional: templates, resources
```

File references must use **relative paths from the skill root**.

## SKILL.md Frontmatter

### Required Fields

| Field | Constraint |
|-------|-----------|
| `name` | Max 64 chars. Lowercase alphanumeric + hyphens only. **Must match parent directory name.** |
| `description` | Max 1024 chars. Non-empty. Describes WHAT + WHEN to use. Include trigger keywords. |

### Optional Fields

`license`, `compatibility` (max 500 chars), `metadata` (arbitrary key-value), `allowed-tools` (experimental).

### `name` Rules

- ✅ `pdf-processing`, `data-analysis`, `code-review`
- ❌ `PDF-Processing`, `-pdf`, `pdf--processing`
- Must not start or end with hyphen
- Must not contain consecutive hyphens
- Must match parent directory name exactly

### Description Quality

- **Good:** `Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction.`
- **Poor:** `Helps with PDFs.`

## Body Content Recommendations

- Under **500 lines** and under **5000 tokens**
- Step-by-step instructions
- Examples of inputs and outputs
- Common edge cases
- Move detailed reference material to separate files for progressive disclosure

## Progressive Disclosure

| Tier | Token Budget | Content | When Loaded |
|------|-------------|---------|-------------|
| 1. Metadata | ~100 tokens | `name`, `description` | At startup |
| 2. Instructions | <5000 tokens | Full SKILL.md body | When activated |
| 3. Resources | As needed | scripts/, references/, assets/ | On demand |

## Verification

Use `skills-ref validate ./my-skill` from the [agentskills reference library](https://github.com/agentskills/agentskills/tree/main/skills-ref).
