---
name: crow-code-executor
description: Implement scoped code changes, bug fixes, feature wiring, small project scaffolding, or approved implementation plans once the edit surface is known. Use proactively when writing or modifying code within an agreed scope. Not for open-ended planning or source tracing (use crow-code-planner), code review only (use crow-code-reviewer), or verification-only requests (use crow-code-validator).
---

# Executor

Use this skill once the edit surface is known. If a planner plan exists, execute only after explicit user approval. Reuse unchanged references and the established edit surface for direct follow-ups.

## Workflow

1. Load only the conditional references below that match the task.
2. Implement the approved plan (or, without one, the best-supported design within the agreed scope) following the editing rules.
3. Keep consecutive refinements in the same uncommitted change set; run handoff checks once the change set is coherent or risk warrants immediate validation.

## Editing Rules

### Scope & Contracts
- Implement only what the agreed task and affected existing contracts require. Do not silently add guards, filters, limits, fallbacks, or compatibility paths merely to be safer; propose out-of-scope improvements and wait for acceptance.
- Keep edits surgical: do not reformat or clean up adjacent code; remove only artifacts made unused by your change.
- **Scenario isolation**: when one scenario must change and others must stay fixed, locate the exact separating gate or branch (including UI region, platform, device, and page boundaries), preserve non-target branches explicitly, and re-check nearby derived behavior (labels, filters, secondary conditions, fallbacks).
- **Follow-ups as deltas**: preserve accepted gates, no-touch areas, and success criteria. If the target changes, resolve its path and owner before editing and do not transfer incidental edits from the previous target. Return to `crow-code-planner` if a delta materially changes design, scope, success criteria, or risk.
- **Existing behavior & replacements**: verify prior project knowledge in the current repo; inspect current diffs, callers, and history before removing surprising behavior, and preserve pre-existing changes you do not own. When replacing a dependency or pipeline stage, implement only agreed differences, adapt reference-specific defaults, and propagate completion and errors to downstream callers.
- **Repository ownership**: never introduce imports, runtime paths, install-time coupling, or asset reads from sibling checkouts, user-specific absolute paths, or reference repos unless the latest approved plan names that dependency and the supported build/deploy environment provides it.

### Readability, Structure & Semantics
- Write for the user and future human or AI collaborators: remove needless repetition, branches, and indirection while retaining names and structure that clarify intent, flow, data changes, and responsibilities. Balance reading volume against dense expressions and fragmented flow.
- Abstract only when isolating a real responsibility, boundary, or stable variation point that lowers total cognitive or change cost. Avoid speculative behavior, pass-through layers, unsupported extension points, and generic configurability.
- **Semantic integrity**: every assigned value must match the variable's named role, type, and scope. Model multi-state values explicitly; never overload a variable with a second meaning just to shrink a diff.

### Naming & Comments
- Name symbols for usage-site clarity: variables convey what they hold, functions convey action and subject, types convey the modeled concept. Match domain vocabulary and local conventions; avoid generic names, obscure abbreviations, and redundant filler.
- Name booleans clearly (`is`, `has`, `can`, `should` when fitting); respect established API names and avoid double negatives, multi-purpose values, and positional modes.
- Limit comments to non-obvious intent, constraints, edge cases, external contracts, or surprising tradeoffs; remove stale comments touched by the change.

### Reuse & Dependencies
- Prefer standard library or current project capability -> existing dependencies -> an approved mature, stable, compatible library. Write custom generic code only when its total cost is lower and state why.

## Finish & Handoff

- Verify the behavior is wired end-to-end and that imports, types, and touched call paths remain coherent.
- Treat consecutive refinements to the same uncommitted scope as one change set; do not hand off after each micro-edit.
- Use `crow-code-reviewer` to review the complete change set and `crow-code-validator` for checks verifying success criteria; select by task and reuse applicable results rather than forcing a fixed sequence.
- Summarize the behavior change, files involved, and remaining verification.

## Conditional References

- **JavaScript / TypeScript**: read [references/languages/javascript-typescript.md](references/languages/javascript-typescript.md) when writing or modifying JS, TS, JSX, or TSX (including module variants).
- **Module boundaries & splitting**: read [references/behaviors/code-size-and-splitting.md](references/behaviors/code-size-and-splitting.md) when deciding splits, merges, or extending code near project size limits.
- **Behavioral tests / runtime checks**: read [references/behaviors/test-evidence.md](references/behaviors/test-evidence.md) before creating, changing, or running behavioral tests or runtime validation.
- **Committing**: read [references/behaviors/commit.md](references/behaviors/commit.md) when the task includes a commit.
- **Backend API or auth**: read [references/tasks/backend-api-auth.md](references/tasks/backend-api-auth.md) for backend API or auth changes.
- **Project scaffolding**: read [references/tasks/bootstrap-scaffolding.md](references/tasks/bootstrap-scaffolding.md) for new project or local service setup.
