---
name: cli-provider-commands
description: Run bounded Codex, Claude Code, and Antigravity CLI checks, dispatch approved work, and resume native sessions with exact IDs.
---

Check the installed CLI’s help before relying on a flag. Run commands in a clean, authorized project/worktree. A prompt is a scope instruction, not a permission boundary; use each CLI’s native sandbox and approvals. Treat logs as potentially sensitive. The examples use separate provider sign-ins; they do not reuse, export, or broker credentials.

## One small response

Use a fresh disposable directory with no private files, no untrusted project instructions, and no sensitive tool connections. Sign in to each CLI normally. Check which account or billing context is active before a run.

```sh
# Codex: read-only, JSON lines. Pass stdin with “-” for a longer approved brief.
codex exec --sandbox read-only --skip-git-repo-check --json \
  'Reply with READY. Do not use tools or change files.'

# Claude Code: no built-in tools and no configured MCP servers for this check.
claude -p --model sonnet --effort low --tools '' \
  --strict-mcp-config --mcp-config '{"mcpServers":{}}' --output-format json \
  'Reply with READY. Do not use tools or change files.'

# Antigravity: choose a model ID that your installed CLI lists.
agy models
agy usage
agy --mode plan --sandbox --model "$AGY_MODEL" \
  --settings '{"useG1Credits":false}' --print-timeout 75s --output-format json \
  -p 'Reply with READY. Do not use tools or change files.'
```

Set AGY_MODEL to an installed model ID before running the last example. If flags differ, use the local help and keep the permission and billing limits; do not drop safeguards just to get a reply. When ready, replace READY with one narrow task that reads only the approved record. Keep reads small; add write access only if the assignment calls for it.

## Resume

- Codex: `codex resume VERIFIED_ID` interactively, or `codex exec resume --help` for local headless flags.
- Claude Code: `claude --resume VERIFIED_ID`; in interactive mode, `/usage` and `/context` distinguish quota from context.
- Antigravity: `agy --conversation VERIFIED_ID`; for an approved headless follow-up, use the same verified ID with `-p` and the same restrictions. Check `agy usage` for quota.
- ChatGPT/Dot: give it the handoff, and run commands only through an attached approved terminal or relay the result yourself. This pack does not install native cross-provider messaging, auto-discovery, or a custom MCP.

Confirm the final result event, exit status, exact session/conversation ID if needed, and the diff when a change is requested. “Process finished” is not the same as “task passed.”

Official references: [Codex CLI](https://developers.openai.com/codex/cli/reference), [Claude Code CLI](https://code.claude.com/docs/en/cli-reference), [Antigravity CLI](https://antigravity.google/docs/cli/reference/).
