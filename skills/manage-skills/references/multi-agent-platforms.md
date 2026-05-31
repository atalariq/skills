# Multi-Agent Platform Considerations

The user runs **OpenCode**, **Codex CLI**, and **Gemini CLI** as coding agents (in addition to Hermes for planning). This affects skill design.

## Platform-specific behaviors

| Feature | OpenCode | Codex CLI | Gemini CLI |
|---------|----------|-----------|------------|
| Plugin system | `.opencode/plugins/` (TS/JS) | None (instructions only) | None (instructions only) |
| Subagent dispatch | Native | `wait_agent` mapping | `@agent-name/@generalist` |
| Worktree tools | Manual `git worktree` | Manual `git worktree` | Manual `git worktree` |
| Hook system | `tool.execute.before` | None | None |

## Design rules for new skills

1. **Never assume OpenCode-only features.** If a skill needs a plugin or hook, provide fallback instructions for Codex/Gemini.

2. **Git commands work everywhere.** `git worktree`, `git add`, `git commit` are universal. No platform-specific git handling needed.

3. **Subagent dispatch** is platform-specific. Codex uses `wait_agent`, Gemini uses `@agent-name/@generalist`. If a skill spawns subagents, document all three patterns.

4. **File operations** (read, write, patch) work identically across all three.

5. **Testing commands** vary: `bun test` (OpenCode), `python -m pytest` (Codex), `go test` (all). Note the tool-appropriate command in skill instructions.

## When reviewing existing skills

Flag any assumption like "only works in OpenCode" or code that references OpenCode-only APIs. Prefer cross-platform instructions: "Run tests with your test runner" over "Run `bun test`".
