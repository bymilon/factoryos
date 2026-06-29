# /review

Use `$qa-review`.

Feature: $ARGUMENTS

Review current diff against:
- `.specs/{feature}/spec.md`
- `.specs/{feature}/plan.md`
- `.specs/{feature}/validation.md`
- `.tasks/*{feature}*TASKS.md`

Return:
- blocking issues
- non-blocking issues
- missing tests
- release readiness
