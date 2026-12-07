---
name: cli-session-checkpoint
description: Keep one native session per coding task, save a useful checkpoint, and manage context and provider quotas without losing work.
---

- Track the task ID, owner, workspace and branch, provider/session ID, last verified action, tests, blocker, and next action. Place the record in a private workspace. Do not commit real session IDs, raw output, credentials, or personal project notes to a public repository.
- Use one live session per task per provider. Resume its exact ID in the same workspace. Compact at a safe boundary with a focus prompt: preserve approved scope, decisions, changed files, test evidence, and the next action. Check the current CLI before using `/compact`; do not interrupt or compact an active worker. When switching providers, start or resume that provider’s task session and pass only the small approved record.
- Context window, rolling quota, and billing are different. Compaction can reduce conversation context; it does not reset quota. Use the actual account’s usage display. Model or effort names are not portable across tools. Start with the lowest effort that meets the work; move up only for a clear reason. If usage is unknown, label it unknown.
- Example team budget, not provider policy: at 80% used in a relevant window, avoid starting a long new task; move a small remaining task only to a provider with clear headroom. At 90% used, stop that provider, save the checkpoint, and ask before any paid fallback or policy change.
- Keep one watchdog per active task. Record actual last activity; distinguish a slow turn from a stopped or permission-blocked run. If there is a timeout, check final status and any partial edits before retrying. A timeout is not permission to use a different account or rerun a write.
