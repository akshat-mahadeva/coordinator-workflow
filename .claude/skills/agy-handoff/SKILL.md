---
name: agy-handoff
description: Hand a bounded coding task to Antigravity (`agy`) as a background sub-agent and gate its result - slice the context, write the handoff spec, pick the Gemini model, run agy, review the diff, build, and update shared memory. Use when the user says Antigravity, agy, "hand this off", "delegate", or a task in .ai/tasks.jsonl is marked for Antigravity.
---

# Hand off a coding task to Antigravity (`agy`)

Claude Code = lead: slices context, writes specs, reviews, owns git. Antigravity = coder: one bounded task at a time.
Shared memory: `.ai/memory/progress.md`, `.ai/tasks.jsonl`, `.ai/handoff/<id>.md` (see `AGENTS.md`).

## 1. Branch
- Never edit `main`. Use the feature/task worktree and branch named by the plan, or create `feat/<task-slug>` in a new worktree under `<worktrees-dir>`.

## 2. Slice the context (saves `agy` quota)
- Find the exact 1–5 files yourself (code search, `CODEMAP.md`). `agy` should never scan the whole repository.
- Headless Antigravity auto-denies reads outside its allow-list (`read_file(<path>)` rules in `~/.gemini/antigravity-cli/settings.json`), so stage any external inputs or reference specs inside the target workspace before starting `agy`.

## 3. Write the spec `.ai/handoff/<id>.md`
Keep it self-contained and concise:
- Goal and done-when criteria. Worktree path + branch name.
- Files it may edit (exact relative paths); everything else is read-only.
- Requirements, constraints, and pointers to any relevant project docs or skills.
- Build and verification: `<build command>` and `<check command>` for the area touched (for example, `npm run build && npm test` or `swift build -c release`).
- Closing instruction: "Append to `.ai/memory/progress.md` after each subtask; write your report at the end of this file; no mutating git commands (the lead commits)."
- Add or update the task line in `.ai/tasks.jsonl` (`status`: `open` -> `agy`).

## 4. Run `agy` in the background (Gemini models only, never Claude ones)
Use the [`antigravity-cli`](https://github.com/scarletkc/agents) skill's runner (provides task id, wait, reply, cancel, and surfaces permission denials):

```bash
R="<your-repo>/.claude/skills/antigravity-cli/scripts/agy.py"
python3 "$R" start \
  --cwd "<worktree-path>" \
  --prompt-file "<your-repo>/.ai/handoff/<id>.md" \
  --model "<model-id>" \
  --mode accept-edits
```

Then run `python3 "$R" wait <task_id> --timeout 30` (or `--timeout 600` in background) only when you need the result (never poll in a loop); use `reply`, `cancel`, `close` as needed.
Never pass `--dangerously-skip-permissions`. Allowed commands live under `permissions.allow` in `~/.gemini/antigravity-cli/settings.json` (summarized in `AGENTS.md`). On a `blocked` result: inspect `tool_errors`, either stage the missing file inside the workspace, add one narrow allow-list rule if permitted, or perform that step as lead.

| Task | Model |
|---|---|
| Single-file tweak, known fix, copy, constants, small layout | `gemini-4-hydrogen-low` |
| Multi-file changes, UI views, styling, templates, larger fixes | `gemini-4-neon-medium` |
| Complex multi-file logic, tricky specified work | `gemini-4-neon-high` |

**Quota rule (Antigravity):** Gemini models share one 5-hour window and a weekly cap; heavier models and higher effort burn it faster. Use low thinking (`hydrogen-low`, or `neon-low` for UI) when the exact code and bug are known. Use medium (`neon-medium`) for changes across several files and for large fixes. Use `-high` only when the user explicitly asks. Never use `xhigh`. Split big specs: mechanical rows go to `hydrogen-low`, multi-file/visual rows go to `neon-medium`. Resume a stopped task with `--conversation <session_id>` instead of restarting it. Check remaining quota with `/usage` in `agy`; ask before a long `-high` run when quota is low.
Check `agy models` if a model id is refused. Follow-ups: `reply <task_id>`; a closed session: `start --conversation <session_id>`.

## 5. Gate the result
- Read the report at the end of `.ai/handoff/<id>.md` and inspect `git diff` (did only allowed files change?).
- Run `<build command>` and `<check command>` yourself.
- Fix minor issues directly or send one follow-up with the exact fix. Mark the task `done` in `.ai/tasks.jsonl` and log it in `.ai/memory/progress.md`.
- Lead commits (see `orchestrator` step 5). No push, PR, or merge until the user has reviewed.
