# Multi-Agent Platform Considerations

The user runs **OpenCode**, **Codex CLI**, **Gemini CLI**, **Claude Code**, and **Pi** as coding agents (plus **Hermes** for planning). This affects skill design.

## Platform-specific behaviors

| Feature | OpenCode | Codex CLI | Gemini CLI | Claude Code | Pi |
|---------|----------|-----------|------------|-------------|-----|
| Plugin system | `.opencode/plugins/` (TS/JS) | None | None | Agent skills only | Agent skills only |
| Subagent dispatch | Native | `wait_agent` mapping | `@agent-name/@generalist` | Subagent tool | Unknown |
| Worktree tools | Manual `git worktree` | Manual | Manual | `EnterWorktree` tool | Manual |
| Hook system | `tool.execute.before` | None | None | Hooks system | None |

## Design rules for new skills

1. **Never assume platform-specific features.** If a skill needs a plugin or hook, provide fallback instructions for platforms without them.

2. **Git commands work everywhere.** `git worktree`, `git add`, `git commit` are universal.

3. **Subagent dispatch** varies by platform. If a skill spawns subagents, document all patterns or make it generic.

4. **File operations** (read, write, patch) work identically across all platforms.

5. **Testing commands** vary. Note the tool-appropriate command in skill instructions or write "Run tests with your test runner" to stay generic.

## When reviewing existing skills

Flag any assumption like "only works in OpenCode" or code that references one platform's APIs. Prefer cross-platform instructions.
