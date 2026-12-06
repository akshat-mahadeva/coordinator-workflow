@AGENTS.md
# Project dev environment

Claude Code is the lead. Antigravity (`agy`) is the coworker: it takes bounded, well-scoped coding tasks (see `AGENTS.md`).

## Where things are
- Repo: `<your-repo>`, app/source: `<app-dir>`.
- Worktrees: `<worktrees-dir>` (one branch/worktree per feature or task).
- Read `CODEMAP.md` (if present) before editing code. Never read huge entry-point files whole; search for the lines you need.
- Skills: `.claude/skills/` (`orchestrator`, `agy-handoff`, `build-loop`, and the external `antigravity-cli` skill).

## Build and run
- Build: `<build command>` (for example, `npm run build`, `cargo build`, or `swift build -c release`).
- Checks / tests: `<check command>` (for example, `npm test`, `pytest`, or `cargo test`).
- Always verify the build and relevant checks yourself before committing; never trust an unverified report.

## Rules
- Commits: configure your git identity (`git -c user.name=<your-name> -c user.email=<your-email>`) and follow your repository's commit message conventions.
- One PR per issue. Wait for human review before pushing, opening a PR, or merging (unless explicitly approved).
- Never delete or move production/user data; test on isolated copies or fixtures.
- No downloads without asking. Never invent numbers.
- Every dev request follows the `orchestrator` skill (Antigravity handoffs via `agy-handoff`); shared memory lives in `.ai/` (see `AGENTS.md`).
- Tokens: use cheaper sub-agents only (no Opus sub-agents), at most 2 at once; hand bounded coding to Antigravity. Stop when approaching usage limits. Keep prompts short and point to files. Never poll or sleep.
- Give short, specific answers to the user.

# Compact Instructions
When compacting, always keep: active branch and worktree, exact modified file paths, active task IDs from `.ai/memory/progress.md`, build/compiler errors, and architecture decisions.
