---
name: orchestrator
description: Orchestrator for building a project over a long run - the working loop with Claude Code as lead and Antigravity as coder - triage every request, plan it into subtasks, route each subtask to the cheapest model that can do it (lead model, Sonnet sub-agents, Antigravity Gemini models), execute one subtask at a time and wait for it, review, then Claude alone does git. Use at the start of every development request (feature, fix, refactor, UI), and whenever the user says plan, delegate, Antigravity, agy, or sub-agent.
---

# Orchestrator: plan -> execute -> review, watched

Lead = this Claude Code session. It plans, decides, reviews, and owns all git. Other agents only write code or report.
Shared memory: `.ai/memory/progress.md`, `.ai/tasks.jsonl`, `.ai/handoff/<id>.md`. Rules: `CLAUDE.md`, `AGENTS.md`.

## 0. Triage (every request, before anything)
| Size | What | Do |
|---|---|---|
| Quick | Question, 1 read, a few-line edit | Lead does it inline. No plan, no agents. |
| Task | 1 feature/fix, a few files | Plan (short) -> execute -> review. |
| Big | Many files, several parts | Plan with subtasks; one subtask at a time. |

Never spawn an agent for something the lead can do in a few tool calls.

## 1. Plan (lead)
- Read `CODEMAP.md` (if present) and locate the exact files using search/grep. Never read huge entry-point files whole.
- Write `.ai/handoff/<id>.md`: goal, done-when, worktree + branch, then subtasks. Each subtask lists the files it may edit, the executor (table below), and the `<check command>` to run. Add task lines to `.ai/tasks.jsonl`.
- Lead creates the branch/worktree before any executor runs (`feat/<slug>` or `fix/<slug>`, never `main`).

## 2. Route each subtask to the cheapest executor that can do it
| Executor | Model | Use for |
|---|---|---|
| Lead (this session) | Lead Claude model | Logic-heavy core code: state machines, persistence, concurrency, security boundaries; anything where a mistake is costly or hard to spot; plans, reviews, merges, git. |
| Sonnet sub-agent | `Agent` with model `sonnet` | Wide code search, second review of a big diff, medium changes that need reasoning but are well specified. Max 2 at once. |
| Lookup agent | Fast/small search agent | "Who calls X", symbol lookups, change impact. |
| Antigravity | `gemini-4-hydrogen-low` | One file, small edit: copy, constants, known bug fix, rename. |
| Antigravity | `gemini-4-neon-medium` | Multi-file changes, UI views, styling, templates, larger fixes. Default for `agy`. |
| Antigravity | `gemini-4-neon-high` | Complex multi-file work or tricky logic that is still fully specified. |

**Quota rule (Antigravity):** Gemini models share one 5-hour window and a weekly cap; heavier models and higher effort burn it faster. Use low thinking (`hydrogen-low`, or `neon-low` for UI) when the exact code and bug are known. Use medium (`neon-medium`) for changes across several files and for large fixes. Use `-high` only when the user explicitly asks. Never use `xhigh`. Split big specs: mechanical rows go to `hydrogen-low`, multi-file/visual rows go to `neon-medium`. Resume a stopped task with `--conversation` instead of restarting it. Check remaining quota with `/usage` in `agy`; ask before a long `-high` run when quota is low.
Never use: Opus sub-agents, any `*-xhigh` model, `agy`'s Claude models (`claude-*`), or orchestrator models. If `agy` refuses a model id, run `agy models`.

## 3. Execute: one subtask at a time, wait for each
- Lead subtasks: do them directly. Sonnet: `Agent` with a short prompt that points to the handoff file and the subtask number.
- Antigravity: follow the `agy-handoff` skill (runner, flags). Run it in the background; do other lead work meanwhile; read the result with one `wait` when needed. Never poll or sleep.
- Next subtask starts only after the last one is reviewed (step 4). Run two at once only if they touch strictly disjoint files.
- After each subtask: append one log line in `.ai/memory/progress.md` and update status in `.ai/tasks.jsonl`.

## 4. Review (lead, every subtask)
- `git diff` in the worktree: did only the allowed files change? Were no mutating git actions run by the executor?
- Run `<build command>` and `<check command>` for what changed. Read the executor's report; trust nothing unverified.
- Wrong -> send one follow-up to the same executor with the exact fix; still wrong -> lead fixes it.
- Big diff -> run one Sonnet review sub-agent before committing.

## 5. Git (lead only)
- Commit per subtask or per task on the branch using your project's commit conventions from `CLAUDE.md`.
- No push, PR, or merge until the user has reviewed. Then one PR per issue.

## 6. Close
- Update `.ai/memory/progress.md`: what is done, what is not verified. Report to the user with a short table (subtask, executor, result, checks).

## 7. Watch running work (no polling)
- Start each `agy` task with the runner, then run in the background: `python3 $R wait <task_id> --timeout 600`.
  It returns when the task ends OR after 10 min: that return is your stuck check.
- At the 10-min return: run `status` -> inspect `turn`, last tools, `tool_errors`, and `git diff --stat` in the worktree.
  - Moving (new files/edits since last check): start another 10-min wait. At most 3 waits (30 min), then treat as stuck.
  - Stuck (same tool failing, loop, no diff change, blocked): `cancel`, read partial diff + errors, write a NEW plan in the handoff file (smaller steps, exact fix, files), then `start` the same model with `--conversation <session_id>`.
  - Second failure on the same subtask: lead does it.
- Sonnet agents: run in background; you are notified when they finish. If no result arrives after ~20 min, send a status check message.
- Never sleep, never loop `status`.

## 8. Budget first
- Check both before each slot: Claude usage (`/usage`, or ask the user) and `agy usage`. When Claude usage is approaching the 5-hour or weekly cap: move all bounded coding and mechanical edits to Antigravity; lead only reviews and commits; pause recurring check-ins until the reset (schedule one one-shot check-in just after reset).
- Prefer Gemini for anything a clear spec can describe, including structured data/JSON edits. Reserve Sonnet sub-agents for multi-step judgement.

## 9. Day runs (long jobs)
- Write the day plan in `.ai/memory/progress.md` under `## Today`: hourly slots, subtask ids, executor, done-when.
- Use one hourly heartbeat (off-minute, session-only) to re-enter this skill: read `.ai/memory/progress.md`, check running tasks, start the next slot if the last one is reviewed. Delete the schedule when the day plan is done.
- Concurrency cap: at most 1 `agy` task + 1 Sonnet agent running at once. Lead keeps its own reads short (`CODEMAP.md` slices, grep).
- Before stopping or when context grows large: ensure `.ai/memory/progress.md` and `.ai/tasks.jsonl` are current so compaction loses nothing.
