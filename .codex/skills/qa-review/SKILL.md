---
name: qa-review
description: Verify implementation against .specs validation and .tasks acceptance criteria. Use for /qa and /review.
---

# QA Review Skill

## Purpose

Run focused verification and update task status.

## Rules

- Read `.specs/{feature}/validation.md`.
- Read `.tasks/*{feature}*TASKS.md`.
- Run only relevant verification commands.
- Record failures exactly and concisely.
- Do not mark done without proof.
- Do not fix implementation unless explicitly asked.

## Output

- Commands run.
- Pass/fail result.
- Task status updates needed.
- Release readiness.
