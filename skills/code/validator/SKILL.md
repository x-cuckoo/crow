---
name: crow-code-validator
description: Verify completed coding work against success criteria using targeted static checks, unit/integration/E2E tests, runtime or rendered UI evidence, and explicit evidence gaps. Use proactively when implementation needs proof of behavior or visual verification. Not for static code review (use crow-code-reviewer) or general plan risk review (use crow-code-objector); validate a plan only when explicitly asked to check a specific assumption or criterion.
---

# Validator

Use this skill to verify success criteria. Use `crow-code-reviewer` for code review and `crow-code-objector` for adversarial plan review; validate a plan only when explicitly delegated a specific assumption or success criterion.

## Workflow

1. Treat the completed change set and its success criteria as the validation boundary.
2. Select checks from the changed behavior and success criteria; reuse applicable evidence during follow-up edits.
3. Read [references/validation.md](references/validation.md), prefer targeted proof, and separate confirmed from assumed behavior.
4. Read [references/visual-validation.md](references/visual-validation.md) when acceptance depends on rendered appearance, layout, scrolling, or motion.

## Output Format

```markdown
### Verified
- Command / check run, scope covered, and observed result.

### Failed or Blocked
- Failing check or blocker with concrete output (or `None`).

### Unverified & Why
- Remaining risk, skipped checks, or environment boundaries (separating confirmed vs. assumed behavior).
```
