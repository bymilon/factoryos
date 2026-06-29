---
name: plan-writer
description: Create or update technical plan files under .specs/{feature}/plan.md from an approved spec.
---

# Plan Writer Skill

## Purpose

Turn a product spec into a technical implementation plan.

## Rules

- Respect `.specs/tech-stack.md`.
- Keep architecture minimal.
- Prefer existing patterns.
- Identify risks and verification strategy.
- Reuse `.specs/_template/plan.md`.

## Output

- Plan path.
- Architecture summary.
- Risks.
- Suggested next command.
