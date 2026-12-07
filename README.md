# CLI coordination skills for Codex, Claude Code and Antigravity

Use a shared task note to hand off work without re-briefing every agent from scratch. You can coordinate from a terminal, or from ChatGPT/Dot when it has approved access to that terminal. Each CLI keeps its own login and session. There is no automatic cross-provider messaging or one-click Dot connector.

## Start here

1. Check that `codex`, `claude`, and `agy` are available where you intend to run them. Use the native sign-in and permission prompts. You can start with any two.
2. Read or copy the three standalone `SKILL.md` folders into your chosen agent's supported skill location. If your client does not load these as skills, point it at the relevant file directly. Keep private task records in your own workspace, not in this public repo.
3. Try the READY commands in a disposable directory, then run [one tiny handoff](examples/cli-handoff.md). Give one CLI the task and a second CLI the diff and acceptance check. The coordinator verifies the result before marking it complete.

| Skill | Use it for |
| --- | --- |
| [CLI coordination](skills/cli-coordination/SKILL.md) | Task briefs, scope, switching workers, and independent review |
| [Provider commands](skills/cli-provider-commands/SKILL.md) | CLI flags, read-only smoke checks, and exact session resume |
| [Session checkpoints](skills/cli-session-checkpoint/SKILL.md) | Context, quota, model effort, and stopping a stalled run |

The original Claude-led setup is kept below for users of the earlier two-tool layout. It is not required for the coordination skills above.

## Original Claude Code + Antigravity workflow

**In plain words:** Claude Code acts as the team lead. It plans the work, checks it and saves it. Antigravity is the helper that writes the code. Simple jobs go to Antigravity's cheaper models, and Claude does the thinking and the checking. That saves your Claude usage and keeps the quality high.

## Quick start: let Claude set it up for you

You don't need to know how any of this works. You need:
1. [Claude Code](https://claude.com/claude-code), installed and signed in.
2. [Antigravity](https://antigravity.google), installed and signed in, so the `agy` command works in your terminal.

Open Claude Code in your project folder and paste this:

```text
Set up the Claude Code + Antigravity workflow from
https://github.com/akshat-mahadeva/claude-antigravity-workflow in this project.

1. Read that repo's README, then copy AGENTS.md, CLAUDE.md, the .ai/ folder and the
   .claude/skills/ folder into this project. If a file with the same name already
   exists, show me the difference and ask before changing it.
2. Install the antigravity-cli skill from https://github.com/scarletkc/agents into
   .claude/skills/antigravity-cli (tell me what you download first).
3. Look at this project and fill in every placeholder for me (<your-repo>, <app-dir>,
   <build command>, <check command>, <your-name>, <your-email>). Ask me about
   anything you can't work out.
4. Check that `agy` works. Then show me the exact permission lines Antigravity needs
   in ~/.gemini/antigravity-cli/settings.json for this project, and let me approve or
   add them myself.
5. Try it: give Antigravity one tiny, harmless task (for example, add a comment to a
   README). Then review its change, explain each step to me in simple words and undo
   the test change.
Explain what you are doing as you go, in plain language.
```

After that, ask Claude for things as usual ("add a dark mode", "fix this bug"). Claude plans, hands the coding to Antigravity, checks the result and tells you what changed.

## How it works

A lightweight multi-agent workflow template for running **Claude Code as lead** and **Antigravity CLI (`agy`) as coder** on any codebase, coordinated through shared memory in `.ai/`.

- **Claude Code (lead):** triages requests, slices context, writes bounded handoff specs, reviews diffs, runs final verification, and owns all git operations (branching, committing, PRs, merges).
- **Antigravity CLI (coder):** executes one bounded coding task at a time from a handoff spec, runs build/checks inside its assigned worktree, and writes a report. It never runs mutating git commands.
- **Shared memory (`.ai/`):** keeps task state, progress logs, architecture notes, and handoff specs on disk so context compaction or rate limits lose nothing.

## Architecture

```text
User request
     │
     ▼
┌─────────────────────────────────┐
│       Claude Code (Lead)        │
│  triage · plan · review · git   │
└───────────┬────────────▲────────┘
            │            │
  handoff   │            │ diff + report
  spec      ▼            │
┌─────────────────────────────────┐
│      Shared Memory (.ai/)       │
│  tasks.jsonl · progress.md ·    │
│  architecture.md · handoff/*.md │
└───────────┬────────────▲────────┘
            │            │
   agy run  ▼            │ status + report
┌─────────────────────────────────┐
│     Antigravity CLI (Coder)     │
│  edits allowed files · builds   │
│  runs checks · no mutating git  │
└─────────────────────────────────┘
```

## Requirements

- [Claude Code](https://claude.com/claude-code)
- Antigravity CLI (`agy`)
- The [`antigravity-cli` skill](https://github.com/scarletkc/agents) (Apache-2.0, by scarletkc), installed into `.claude/skills/antigravity-cli` in your repository. Install it from the upstream repository rather than copying it from here.

## Manual setup (if you prefer to do it yourself)

1. Copy the contents of this repository into the root of `<your-repo>`:
   - `AGENTS.md` and `CLAUDE.md`
   - `.claude/skills/{orchestrator,agy-handoff,build-loop}/SKILL.md`
   - `.ai/` (`memory/progress.md`, `memory/architecture.md`, `tasks.jsonl`, `handoff/EXAMPLE.md`)
2. Install the [`antigravity-cli` skill](https://github.com/scarletkc/agents) into `.claude/skills/antigravity-cli`.
3. Replace placeholders in `AGENTS.md`, `CLAUDE.md`, and the skills:
   - `<your-repo>`, `<app-dir>`, `<worktrees-dir>`
   - `<build command>` and `<check command>`
   - `<your-name>` and `<your-email>` in `CLAUDE.md`
4. Configure headless Antigravity permissions in `~/.gemini/antigravity-cli/settings.json` (`permissions.allow`) with the read-only shell tools, build/check commands, and workspace paths your project needs. Never pass `--dangerously-skip-permissions`.
5. Optionally mirror `.claude/skills/` to `.agents/skills/` if you want Antigravity to load the same project skills.

## How one task flows

```text
triage → handoff spec → agy run → review → build/check → commit
```

1. **Triage:** Claude Code classifies the request (`Quick`, `Task`, or `Big`). Quick edits happen inline without spawning agents.
2. **Handoff spec:** Claude Code creates a branch/worktree, identifies the exact 1–5 files to touch, writes `.ai/handoff/<id>.md`, and logs the task in `.ai/tasks.jsonl`.
3. **agy run:** Claude Code launches Antigravity in the background via the `antigravity-cli` runner (`agy.py start ... --mode accept-edits`) and waits for completion without polling or sleeping.
4. **Review:** Claude Code inspects `git diff` to confirm only allowed files changed and reads the report appended to the handoff spec.
5. **Build/check:** Claude Code runs `<build command>` and `<check command>` directly—nothing unverified is trusted.
6. **Commit:** Claude Code updates `.ai/memory/progress.md` and `.ai/tasks.jsonl`, then commits on the branch. Pushes, PRs, and merges wait for human review.

## Token and quota rules

Route every subtask to the cheapest model that can reliably finish it:

| Work type | Model / tier |
|---|---|
| Small single-file fix, known bug, constants, copy, rename | Cheap / low-thinking model (`gemini-4-hydrogen-low` or `neon-low`) |
| Multi-file changes, UI views, styling, templates, larger fixes | Medium model (`gemini-4-neon-medium`, default for `agy`) |
| Complex multi-file logic or tricky specified work | High model (`gemini-4-neon-high`) — only when explicitly requested |
| Architecture, high-risk core logic, planning, reviews, git | Lead model (Claude Code) |
| Wide code search, diff review, well-specified medium reasoning | Sonnet sub-agent (max 2 at once; never Opus sub-agents) |

Additional guardrails:
- **Never** use `*-xhigh` models, Antigravity's Claude models (`claude-*`), or Opus sub-agents.
- Split large specs so mechanical edits go to the cheap low-thinking model and multi-file/visual work goes to the medium model.
- Resume stopped Antigravity runs with `--conversation <session_id>` instead of restarting from scratch.
- Check usage before starting a long run (Claude `/usage` and `agy usage`) and shift bounded coding to Antigravity when approaching lead limits.

## Lessons learned

- **Stage inputs inside Antigravity's workspace:** Headless Antigravity auto-denies file reads outside its allow-list (`read_file(<path>)` rules in `~/.gemini/antigravity-cli/settings.json`). If your handoff spec or reference files live outside the worktree, stage them inside the workspace (or add narrow `read_file(<path>)` rules) before starting `agy`.
- **Keep handoff specs tightly scoped:** Slice the exact 1–5 files as lead before invoking `agy`. Letting a coder agent scan a whole repository wastes quota and invites unrelated edits.
- **No polling, no sleeping:** Use a single background wait with a timeout (`agy.py wait <task_id> --timeout 600`) as your stuck check instead of looping `status`.
- **Separate git ownership:** Keeping all mutating git commands with the lead prevents branch accidents, dirty merges, and partial commits from background workers.
- **Persist state as you go:** Writing to `.ai/memory/progress.md` and `.ai/tasks.jsonl` after every subtask means hitting a rate limit or compacting context loses nothing.

## License

MIT — see [LICENSE](LICENSE). The external [`antigravity-cli` skill](https://github.com/scarletkc/agents) is licensed under Apache-2.0 by scarletkc.
