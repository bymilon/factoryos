# {Feature} Tasks

## Scope

Track execution for `{feature}`.

This file is the single source of truth for execution status, ownership, priorities, dependencies, verification, and progress.

## Source Artifacts

- `.specs/{feature}/spec.md`
- `.specs/{feature}/plan.md`
- `.specs/{feature}/tasks.md`
- `.specs/{feature}/validation.md`

## Runtime Roles

- Main Integrator: sequencing, integration, conflict resolution, release readiness.
- Explorer: read-only discovery when file ownership is unclear.
- Worker: one bounded implementation task.
- QA: verification against acceptance criteria.

## Status Legend

- `todo`
- `doing`
- `waiting`
- `blocked`
- `review`
- `done`

## Milestones

- M1 Foundation
- M2 Implementation
- M3 Verification
- M4 Release

## Tasks

| ID | Status | Priority | Owner | Dependencies | Task | Acceptance Criteria | Progress |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FEAT-001 | todo | P0 | Explorer | none | Map current ownership | Files, tests, risks identified | Not started |
| FEAT-002 | todo | P0 | Worker | FEAT-001 | Implement first bounded slice | Spec acceptance criteria pass | Not started |
| FEAT-003 | todo | P0 | QA | FEAT-002 | Run verification gates | Gates pass or failures recorded | Not started |
| FEAT-004 | todo | P0 | Main Integrator | FEAT-003 | Final review | Ready for human approval | Not started |

## Dependencies

- `FEAT-002` depends on `FEAT-001`.
- `FEAT-003` depends on `FEAT-002`.
- `FEAT-004` depends on `FEAT-003`.

## Risks

| Risk | Severity | Owner | Mitigation | Status |
| --- | --- | --- | --- | --- |
| Unknown code ownership | Medium | Explorer | Run read-only map first | Open |

## Verification Commands

```bash
bun run format:check
bun run lint
bun run typecheck
bun run test
bun run build
```

## Verification Results

- Not run yet.

## Progress Log

- YYYY-MM-DD: Created task tracker.
