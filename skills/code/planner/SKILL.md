---
name: crow-code-planner
description: Plan coding changes, trace non-trivial code paths, or evaluate uncertain technical directions before editing. Use proactively for cross-file or cross-boundary work, architecture or dependency choices, multi-step plans, and source-tracing explanations. Not for trivial single-file edits with an obvious fix, implementing an already-approved plan (use crow-code-executor), or reviewing finished code (use crow-code-reviewer).
---

# Planner

Use this skill for non-trivial planning, source tracing, or technical decisions. Reuse unchanged references already loaded; reload only when their source or task scope changes.

## Routing

- **Explanation-only source tracing**: read [references/recon.md](references/recon.md).
- **Implementation or mixed tasks**: follow Frame -> Recon -> Decide -> Handoff below.

Execution begins only after explicit user approval of the latest consolidated plan.

## 1. Frame

- Identify the target repo, package, or service and the exact mode, stage, and artifacts to change. Shared code or parameters do not expand scope.
- When a follow-up names another target, resolve its actual path and owner before carrying work across; a matching name is insufficient. Carry over the intended outcome, not incidental edits from the previous target.
- Preserve constraints, no-touch areas, success criteria, required or forbidden evidence, and explicit domain guarantees.
- Separate the user request from what is needed to solve it, state material assumptions, and define what proves completion.
- If target, constraints, interpretations, or success criteria remain unclear, present the options and ask the user before continuing.

## 2. Recon

- Read [references/recon.md](references/recon.md) to map current behavior, owners, gates, and primary evidence before choosing an edit surface.

## 3. Decide

- Eliminate options that fail correctness, explicit constraints, or required compatibility.
- **Optimize for collaborative comprehension**: among viable paths, make future human and AI collaborators' ability to understand, review, and continue the work without conversation context the primary goal. Balance reading volume, logic density, navigation, and retained state for the lowest total comprehension cost; use diff size and speed only as tie-breakers.
- **Distill rules before choosing code structure**: collapse related scenarios into the fewest clear rules that preserve agreed meaning and necessary business distinctions (simplify redundant state or inconsistent representations, then verify rules against cases). Keep code structure separate: a shared rule may need only a direct condition, not a new abstraction. Add layers or expand interfaces only to close a concrete gap and lower cognitive or change cost.
- **Preserve semantic integrity**: never overload an existing variable, field, or abstraction with a second meaning just to shrink a diff; model distinct concepts explicitly.
- **Build vs. reuse**: compare in order — standard library or current project capability -> existing dependencies -> mature, stable, compatible open-source library -> custom code — on correctness, maintenance, compatibility, security, size, and adoption cost.
- **Challenge existing proposals**: when a design is already proposed, treat it as a hypothesis, compare viable alternatives against actual code and constraints, and proactively propose a materially better design (or explain why the proposal fits best).
- **Respect boundaries and scope**: for multi-repo work, separate owning repos from adapters/consumers; for gated behavior, verify gate origin and non-target scenarios. Require only changes needed for agreed requirements and affected contracts; propose optional defenses, restrictions, or compatibility separately with benefit and cost, and implement only after user acceptance.
- If direction remains uncertain with no clear winner, ask the user instead of guessing.

## 4. Handoff

- **Maintain a compact contract ledger**: original outcome, accepted decisions, preserved/no-touch behavior, superseded proposals, unresolved decisions, and approval state. Treat follow-ups as deltas unless the user clearly replaces the request; never let a sub-decision displace the active deliverable.
- Resolve referential phrases ("unchanged", "the previous plan", "the others") against the ledger before revising; if they could mean either current behavior or the latest proposal, ask instead of choosing silently.
- **Plan contents**: summarize current flow, evidence vs. assumptions and user decisions, files to change, intended behavior, scenario boundaries, and implementation-time validation. Match each validation claim to the cheapest proving evidence (external runtime semantics require a controlled real dependency or scoped conformance evidence, not mocks alone).
- **Risk review gate**: invoke `crow-code-objector` once after consolidating a plan when unresolved uncertainty or failure cost is material (auth, data, migrations, compatibility, rollout, dependencies, or operations). Non-trivial, multi-file, or user-proposed work alone does not require it. Reuse the verdict while contract, evidence, constraints, feasibility, and risk remain unchanged.
- Apply and summarize any objector verdict before user review: stop on `Block`, revise for `Proceed with changes`, keep only for `Proceed as planned`.
- Reconcile every ledger item into the plan (or mark it explicitly superseded/out of scope), present the full consolidated plan, re-present after any correction, and execute only after explicit approval of the latest version.

## Conditional References

- **Multi-source / async state**: read [references/behaviors/multi-source-state.md](references/behaviors/multi-source-state.md) when behavior combines multiple sources, async responses, caching, or state lifecycles.
- **Parallel investigation**: read [references/behaviors/parallel-recon.md](references/behaviors/parallel-recon.md) when at least two independent, material evidence questions can run concurrently.
- **External research**: read [references/behaviors/research-when-unsure.md](references/behaviors/research-when-unsure.md) when unfamiliar tech, ecosystem facts, or build-vs-reuse could materially affect the plan or explanation.
- **Behavioral tests / runtime validation**: follow `references/behaviors/test-evidence.md` in `crow-code-executor` to map success criteria to proposed checks in the plan for user approval.
- **React web UI selection**: read [references/frameworks/react.md](references/frameworks/react.md) when choosing a React UI component library.
