# Adoption Guide

FactoryOS is meant to be copied into a real product repository and adapted in place.

It is tool-aware but not tool-locked. Keep `.specs/`, `.tasks/`, and `AGENTS.md` as the source of truth no matter which AI coding assistant or human workflow you use.

## New Product

1. Copy the workspace into the new repository.
2. Read `AGENTS.md`.
3. Fill `.specs/mission.md` with the product purpose, users, value, and non-negotiables.
4. Fill `.specs/principles.md` with product and engineering principles.
5. Fill `.specs/tech-stack.md` with the actual runtime, app, API, database, validation, testing, and command choices.
6. Fill `.specs/roadmap.md` with now, next, later, and explicit non-goals.
7. Run `/spec "first product intent"` or `/factory "first product intent"`.

## Existing Product

1. Copy `AGENTS.md`, `.codex/`, `.specs/`, `.tasks/`, and `docs/`.
2. Update the spec files from current repository reality.
3. Do not invent future architecture to make the docs look complete.
4. Create a feature spec for the first change you want to manage.
5. Run `/group feature-name` to create the execution tracker.
6. Run `/next feature-name` only after the spec and task group are aligned.

## Keep It Clean

- Delete templates you do not use.
- Do not create duplicate trackers.
- Do not add permanent specialist roles.
- Do not let commands bypass verification.
- Keep examples short and clearly labeled as examples.
- Keep product-specific decisions in `.specs/`, not in chat.
- Keep AI-tool-specific assumptions out of product truth unless they are required.

## Adoption Checklist

- `AGENTS.md` matches the repository's operating rules.
- `.specs/mission.md` is filled with real product facts.
- `.specs/tech-stack.md` lists commands that actually exist.
- `.tasks/` has one current tracker per active feature.
- Verification results are recorded before tasks are marked done.
- Approval gates are explicit for risky changes.
