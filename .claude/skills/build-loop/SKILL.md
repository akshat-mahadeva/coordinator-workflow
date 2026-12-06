---
name: build-loop
description: How to build, debug, and ship a project cheaply - task weights that pick the model (Haiku / Sonnet / Lead), when and how to use sub-agents, the debug loop, build/test/merge steps, working memory, and the local security gate. Load first in any sprint run or session that changes application code.
---

# Build loop

Read in this order, and nothing else unless needed: this skill -> `.ai/memory/progress.md` -> the active handoff spec in `.ai/handoff/<id>.md` -> relevant `CODEMAP.md` rows for the area.

## 1. Task weight (pick the model before you start)
The lead model is the expensive model: it plans, decides, and writes high-risk code. Everything else goes to a cheaper sub-agent (or Antigravity via `agy-handoff`).

| Weight | Examples | Who |
|---|---|---|
| **W1 lookup** | find a symbol, list files, read a log, count, grep `CODEMAP.md`, check PR state | `haiku` sub-agent, or a single quick shell command yourself |
| **W2 gather** | web references, API docs, read 5+ files and summarize, run all checks and report failures | `sonnet` sub-agent (Explore or general-purpose) |
| **W3 build** | a contained change in 1–3 files with a clear spec (a view, a component, a test, a check) | Antigravity (`agy-handoff`) or `sonnet` sub-agent with an exact brief, OR lead if under ~40 lines |
| **W4 decide** | architecture, core state/persistence, concurrency, security boundaries, anything that hit a bug twice, merging | Lead only |

Rules: write the weight next to each plan step. Never read a huge file whole at lead-model cost—send a W1 lookup for exact line numbers. Use one sub-agent per independent question; launch independent ones in parallel in a single turn. Sub-agents return conclusions with `file:line`, never raw file dumps. If a step runs well past its expected effort, stop and log why in `.ai/memory/progress.md`.

## 2. Sub-agent briefs (copy and fill)
- **Refs (sonnet):** "Find N references for `<topic>` (docs, libraries, examples). For each: link, 1 line on what it does, and what `<your-repo>` should adopt. Write `.ai/memory/refs-<topic>.md`. Max 300 words + links."
- **Find (haiku):** "In `<your-repo>/<app-dir>`, find `<symbol/behavior>`. Reply with `file:line` and 1 line each. Do not edit."
- **Verify pass (sonnet):** "Run `<check command>` across the affected modules. Reply with failing lines verbatim and summarize each failure in 1 line. Do not edit code."
- **Build (sonnet):** "Implement `<spec>` in `<files>`. Constraints: `<rules>`. Run `<build command>` and `<check command>` and fix until clean. Do not commit. Reply with the diff summary."

Lead reviews every sub-agent diff before committing.

## 3. Debug loop
1. **Reproduce:** find the smallest command that triggers the bug (`<check command>`, a targeted unit test, or a minimal CLI/API call against an isolated copy).
2. **Inspect logs & state:** check application logs, test output, and state files before guessing.
3. **Find the cause:** use grep + `CODEMAP.md`, not whole-file reads. State the root cause in one line before editing code.
4. **Test-first fix:** write or extend a focused test/check that fails, apply the fix, confirm it passes, and re-run neighboring checks.
5. **Manual-only verification:** anything that cannot be automated (hardware, OS permissions, live external services) goes under "Needs human review" in `.ai/memory/progress.md` with an exact 1-minute test.

## 4. Build and ship
- Build: `<build command>` (for example, `npm run build`, `cargo build`, or `swift build -c release`).
- Verify: `<check command>` (for example, `npm test`, `pytest`, or `cargo test`).
- Branch from `main`, one PR per issue, commit using the conventions in `CLAUDE.md`, and merge only after checks pass and human review approves.
- Update `CODEMAP.md` and any affected project docs/skills in the same PR.
- Never modify or delete user data/fixtures; never download external assets without asking.

## 5. Working memory (`.ai/memory/progress.md`)
Read `.ai/memory/progress.md` at the start of every run and update it at the end (keep it concise, under ~80 lines):
- **Active / Now** (current tasks in priority order, with task/issue IDs)
- **Next** (queued work)
- **Needs human review** (exact short manual tests or decisions, newest first)
- **Known bugs** (cause if known, `file:line`)
- **Log / Done** (one line per completed subtask or PR)

## 6. Security gate (every feature, before merge) and no pending merges
- Before pushing: run a local security review on the branch diff (a `sonnet` sub-agent may run it). Check for: auth/token bypass, path traversal outside project folders, shell/command argument injection, unsafe deletion, secrets in code or logs, unintended network listeners, and unvalidated external input.
- Fix every HIGH and MEDIUM finding in the same PR; record LOW findings in `.ai/memory/progress.md`. Summarize the result ("Security: no findings" or findings + fixes) in the PR description.
- No pending merges: at the start and end of each run, check open PRs (`gh pr list --state open`). Review (diff + security gate + checks) and merge or close anything open with a clear reason. Never leave an unmerged PR unexplained; if a check failed, log why under Known bugs.
