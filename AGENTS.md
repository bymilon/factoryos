# AGENTS.md

## Purpose

Single source of truth for coding agents in this repo.

Agents optimize for:

```text
shipped value / token cost / human review time
```

## Core Principles

- Prefer the simplest solution that satisfies the requirement.
- KISS, YAGNI, DRY.
- Make the smallest safe change.
- Do not refactor unrelated code.
- No new abstraction without proven need.
- Maintainable beats clever.
- Preserve existing architecture unless explicitly told otherwise.

## Source of Truth

Use this order:

1. User request
2. `.specs/`
3. `.tasks/`
4. Existing code
5. Tests
6. Chat history

Rules:

- `.specs/` defines product truth.
- `.tasks/` defines execution truth.
- Code is implementation.
- Tests are proof.
- Do not create competing TODO, plan, or tracker files.

## Factory Workflow

For non-trivial work:

1. Read relevant `.specs/` and `.tasks/`.
2. Pick next unblocked task.
3. Plan before editing.
4. Use Explorer only if file ownership is unclear.
5. Use one Worker for one bounded implementation task.
6. Use QA after implementation.
7. Run verification.
8. Update task tracker progress log.
9. Stop at approval gate.

Allowed runtime roles:

- Main Integrator
- Explorer
- Worker
- QA

Do not create permanent specialist roles. Specialization belongs in the task prompt.

## Communication

- Be concise.
- Do not explain obvious implementation details.
- No long reasoning.
- Ask only when requirement is ambiguous, unsafe, or blocked.
- If multiple approaches are valid, choose the simplest.
- Do not create unrequested work.

## Code Changes

- Touch only files required for the task.
- Reuse existing patterns before adding new ones.
- Prefer existing dependencies.
- Add packages only when clearly justified.

## Verification

Default gates:

```bash
bun run format:check
bun run lint
bun run typecheck
bun run test
bun run build
```

If unavailable, record why.

Never mark a task `done` without proof.

## Token and Cost Control

- Keep context small by default.
- Use targeted search before opening files.
- Read full files only when editing or exact text is required.
- Do not dump full diffs, lockfiles, generated files, task trackers, or long logs into chat unless requested.
- Summarize findings instead of pasting raw command output.
- Keep task trackers concise.
- Use cheapest capable model.
- Escalate only after concrete failure, conflict, or high-risk work.

## User Preferences

- For completed implementation tasks, respond only: `**DONE**`
- For reviews and planning, be concise and action-focused.
- Avoid bloat, fluff, and unnecessary explanation.
