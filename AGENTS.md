# Project rules for Antigravity (coworker agent)

You build parts of this project under Claude Code's lead. Take one task at a time from `.ai/handoff/<id>.md` or from the lead, finish it, and report. You write code only: the lead owns all git operations.

## Paths
- Repo: `<your-repo>`, app/source: `<app-dir>`, worktrees: `<worktrees-dir>`.
- Read `CODEMAP.md` (if present) first. Never read very large entry-point files whole; search for the exact symbol or section you need.
- Project skills live in `.agents/skills/` (mirrored from `.claude/skills/`).

## Shared memory (read first, write after every subtask)
- `.ai/memory/progress.md` (active tasks, blockers, log) and `.ai/memory/architecture.md` (architecture decisions and boundaries).
- Task ledger: `.ai/tasks.jsonl` (one JSON object per line: `id`, `title`, `status`, `files`, `notes`).
- Your task spec: `.ai/handoff/<id>.md`.
- When a subtask is done, append a log line to `.ai/memory/progress.md` and update the task's status in `.ai/tasks.jsonl`. Write your report at the end of the handoff file. Do this as you go so a rate limit loses nothing.

## Do
- Work only in the worktree you are given and edit only the files listed in your handoff spec.
- Build with `<build command>` (for example, `npm run build`, `cargo build`, or `swift build -c release`).
- Run `<check command>` for the area you touched (unit tests, linter, typecheck, or UI/integration checks).
- Report: files changed, checks run with exact results, and anything not verified.

## Allowed commands (headless; anything else is auto-denied)
- Read-only inspection: `ls`, `cat`, `head`, `tail`, `grep`, `rg`, `find`, `wc`, `pwd`, `diff`, `echo`, `printf`, `sed`, `tr`, `sort`, `uniq`, `mkdir -p`, `file`.
- Project build and checks: `<build command>`, `<check command>`.
- Read-only git: `git diff`, `git status`, `git log`, `git show`.
- Run commands from inside your assigned folder (avoid `git -C` or chained `cd x && ...`).
- Use file tools for edits. Headless Antigravity auto-denies reads outside its allow-list (`read_file(<path>)` rules in `~/.gemini/antigravity-cli/settings.json`), so rely on files staged inside your workspace. If you need another command or read path, stop and name it in your report.

## Never
- Run any git command that changes state (`add`, `commit`, `checkout`, `branch`, `stash`, `reset`, `push`, `merge`).
- Edit files outside your assigned worktree or outside the allowed list in your handoff spec.
- Delete or move user data or fixtures. Download anything from the network without explicit instruction. Invent numbers or claim unverified checks passed.
