# Contributing

Thanks for helping improve FactoryOS. This repository is a reusable workspace and operating model, so contributions should keep it small, clear, and easy to adopt.

## Scope Of Contributions

Good contributions include:

- Clearer specs, task templates, validation templates, and status templates.
- Improvements to `.codex/commands/` or `.codex/skills/` that reduce ambiguity.
- Documentation that helps teams adopt the workspace honestly.
- Repo hygiene for open-source distribution.
- Bug fixes in templates or workflow instructions.
- Examples that make the software factory workflow easier to evaluate.

Avoid:

- Product or app code in the base scaffold.
- New dependencies without a clear need.
- Vendor-specific assumptions unless optional and clearly documented.
- Claims about features that are not implemented.
- Duplicate plans, trackers, or competing workflow files.
- Personal-brand or sponsor links that are not official or clearly marked as TODO.

## How To Propose Changes

1. Open an issue for changes that affect workflow, templates, security posture, or public docs.
2. For small typo or clarity fixes, a pull request is enough.
3. Explain the problem the change solves.
4. Keep the proposed change scoped.
5. Include before and after examples when changing templates.

## Keep Templates Lean

- Prefer a short required section over a long optional form.
- Remove fields that do not drive decisions, execution, or verification.
- Do not add process just because another project uses it.
- Use placeholders only when contributors must replace them.
- Keep examples concise and clearly marked.

## Documentation Quality Rules

- Be factual and direct.
- Do not market unbuilt features.
- Do not imply hosted services, integrations, CI, or automation that does not exist.
- Prefer repository paths and concrete commands.
- Record limitations and non-goals when they matter.
- Keep headings skimmable.
- Write for GitHub readers, search engines, and AI-answer citations without stuffing keywords.

## Pull Request Checklist

- [ ] The change is within FactoryOS scope.
- [ ] The change is small enough to review.
- [ ] Templates remain lean.
- [ ] Documentation is factual and avoids hype.
- [ ] No unnecessary dependencies were added.
- [ ] Verification notes are included in the PR.
- [ ] Security-sensitive changes are called out.
