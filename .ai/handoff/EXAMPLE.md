# Handoff: `example-01` — Add empty-state banner to settings panel

## Goal
Display a clear empty-state banner in the settings panel when no custom presets are configured, with a button that opens the "Create preset" dialog.

## Done-when
- When `presets.length === 0`, the settings panel renders an empty-state banner with title "No presets yet" and a "Create preset" button wired to `onCreatePreset`.
- When `presets.length > 0`, existing preset list rendering is unchanged.
- `<build command>` succeeds with zero errors.
- `<check command>` passes, including a new test covering the empty state.

## Workspace & Branch
- Worktree: `<worktree-path>`
- Branch: `feat/settings-empty-state` (already created by lead; do not run mutating git commands)

## Allowed files (edit only these; everything else is read-only)
- `src/ui/settings.tsx`
- `src/ui/settings.test.tsx`

## Requirements
- Reuse the existing banner component and spacing tokens already imported in `src/ui/settings.tsx`.
- Do not add new dependencies or modify files outside the allowed list.
- Keep the empty-state button keyboard-accessible (`type="button"`).

## Build and checks
- Build: `<build command>`
- Check: `<check command>`

## Closing instructions
- Append a one-line log entry to `.ai/memory/progress.md` when finished.
- Update `example-01` status in `.ai/tasks.jsonl`.
- Write your report under `## Report` below: files changed, checks run with exact results, and anything not verified.
- Do not run any mutating git commands (`add`, `commit`, `checkout`, `push`, etc.)—the lead reviews and commits.

## Report
<!-- Coder appends report here -->
