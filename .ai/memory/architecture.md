# Architecture

Keep short, durable notes on module boundaries, invariants, and decisions so both Claude Code (lead) and Antigravity (coder) stay aligned without re-reading the entire codebase.

## Modules
- `<app-dir>/core/` — domain logic and state (lead-owned for high-risk changes).
- `<app-dir>/ui/` — views, styling, and templates (good fit for bounded Antigravity handoffs).
- `<app-dir>/tests/` — automated checks and unit tests.

## Invariants
- Document invariants that must never be broken (e.g., data formats, API contracts, concurrency rules).

## Decisions
- Record non-obvious technical choices with a one-line rationale so future runs do not undo them.
