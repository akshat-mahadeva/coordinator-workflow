# Sample handoff: DEMO-001
All details here are fictional. Replace them in your own private workspace.

- Goal: make the heading in a disposable sample README sentence case.
- Owner: coordinator. Worker: one approved CLI. Reviewer: coordinator or a second approved CLI.
- Allowed scope: README.md in the sample worktree only. Do not access other files, publish, or use external tools.
- Acceptance: the heading reads “Quick start”; no other line changes.
- Last verified result: baseline heading is “Quick Start”.
- Next action: change that line, then report the exact diff.
- Worker response format: status; changed paths; check and result; blocker (if any).
- Coordinator review: inspect the diff independently. Stop after the check; no push or merge.

## Try the handoff with two CLIs (read-only)

From a disposable folder with only this example, run the following after choosing an Antigravity model with `agy models`. The first CLI proposes a one-line edit; the second reviews your proposal text. Neither needs to touch the file.

```sh
agy --mode plan --sandbox --model "$AGY_MODEL" \
  --settings '{"useG1Credits":false}' --print-timeout 75s --output-format json \
  -p 'Task DEMO-001: propose changing the README heading Quick Start to sentence case. Reply with only the proposed heading. Do not use tools or write files.'

# Copy only the proposed heading into proposal (shown with the expected value).
proposal='Quick start'
codex exec --sandbox read-only --skip-git-repo-check --json \
  "Review DEMO-001. Original: Quick Start. Proposal: $proposal. Acceptance: sentence case, wording unchanged. Report pass or fail and why. Do not use tools or write files."
```

Claude Code can substitute for either role using the [provider commands](../skills/cli-provider-commands/SKILL.md). On a real task, verify the actual diff and run the task's check. A model's “pass” is not the acceptance evidence by itself.
