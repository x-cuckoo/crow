---
name: crow-feedback-optimization
description: Improve crow-code-planner, crow-code-executor, crow-code-reviewer, crow-code-validator, and crow-code-objector when repeated user corrections, missed intent, overreach, poor triggering, or low-value behavior reveals a reusable weakness. Not for editing project code, AGENTS.md, installers, or non-crow-code skills.
---

# Feedback Optimization

Detect recurring skill weaknesses proactively during daily use, then propose and apply the smallest reusable, privacy-safe improvement after required confirmation.

## Scope & Target Resolution

Allowed write targets (strictly limited to these five skills):

- `crow-code-planner` (`skills/code/planner/`)
- `crow-code-executor` (`skills/code/executor/`)
- `crow-code-reviewer` (`skills/code/reviewer/`)
- `crow-code-validator` (`skills/code/validator/`)
- `crow-code-objector` (`skills/code/objector/`)

Resolving the writable source path:
- **Inside the `crow` repository**: edit the corresponding `skills/code/<role>/` directory.
- **In another workspace**: resolve the real source path of the installed skill symlink (for example under `~/.claude/skills/<skill-name>` or `~/.codex/skills/<skill-name>`). If the installed skill is only a detached copy or the canonical source path cannot be confirmed and written safely, present the minimal proposed diff and ask where to apply it instead of silently editing a detached copy.

Everything else is out of scope, including `AGENTS.md`, project files, installers, package metadata, this skill, and non-crow-code skills. Mention outside improvements separately and request explicit authorization on a new target.

## Sensing

- Track repeated corrections, friction, mis-triggering, overreach, and vague wording.
- Treat two similar signals as strong evidence. Generalize an isolated signal only when severe or clearly structural, and still abstract it into a privacy-safe pattern within the allowlist.

## Workflow

1. Abstract the observed failure into a reusable, privacy-safe pattern.
2. Select the target skill and fix class; ask if ambiguous.
3. State the pattern, resolved allowed path, adjustment, and confirmation state; ask before editing unless the user already requested the change.
4. Make the smallest allowed edit and verify it generalizes.

## Guardrails

- Preserve what works; tighten triggers, scope, or wording before adding process or changing structure.
- Keep triggers narrow enough to avoid noise and broad enough to generalize.
- Describe reusable patterns, not incidents; omit repository names, code snippets, tokens or credentials, internal URLs, private identifiers, and sensitive details. Use sanitized examples and stay visibly within the allowlist.

## Output Standard

- Name the failure mode, target skill, resolved allowed path, adjustment, confirmation state, why it is sufficient, and any uncertainty worth watching.
