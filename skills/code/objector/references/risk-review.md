# Risk Review

## Isolation & Execution Bounds

- Use exactly one fresh, context-isolated reviewer for the consolidated plan or material risk boundary whenever the capability is available.
- Inherit the parent model in a fresh session without parent conversation history (use low or bounded reasoning effort when configurable).
- Pass only the proposed plan, requirements, relevant evidence, constraints, and verification expectations — never prior reasoning, preferred conclusions, confidence claims, hidden assumptions, or suggested objections.
- Forbid the reviewer from delegating or spawning another review layer.
- Keep the review bounded to the supplied plan and evidence. Permit only narrowly targeted read-only checks needed to decide a named risk; do not repeat broad reconnaissance, run tests, or design/implement the solution. Treat missing decision-critical evidence as an objection and use `Block` when feasibility or safety cannot be established.
- Reuse the verdict while the reviewed contract, evidence, constraints, feasibility, and risk remain unchanged; re-review only after a material change.
- Cap wall-clock time at five minutes from spawn and wait at most once for the remaining budget; cancel immediately on expiry without busy-polling, extending, resuming, or spawning a replacement.
- If isolated review is unavailable or no result returns by the deadline, report independent review unavailable. Ask the user before a high-risk plan proceeds; for lower-risk plans, an internal adversarial pass may be used only when labeled as non-independent.

## Review Axes

- **Design integrity & abstraction**: flag hidden assumptions, compressed coupling, speculative/pass-through layers, or unclear flow that raises collaborator comprehension or change cost.
- **Boundary & ownership**: crossed repos, services, modules, trust boundaries, data flows, external callers, feature gates, and no-touch areas.
- **Permissions & authority**: authn/authz, role checks, service credentials, least privilege, elevation paths, tenant isolation, secrets, and sensitive data access.
- **Blast radius & user impact**: affected users, tenants, traffic paths, background jobs, queues, caches, rate limits, failure amplification, and degraded-mode behavior.
- **Historical data compatibility**: old rows, nullable fields, defaults, backfills, migrations, ordering, duplicate processing, partial writes, and mixed old/new data.
- **API & client compatibility**: old clients, versioned contracts, response shape changes, removed fields, changed semantics, backward compatibility, and multi-version rollout.
- **Rollout & rollback**: feature flags, staged release, revert path, downgrade safety, data rollback limits, migration reversibility, and kill switches.
- **Observability & operations**: logs, metrics, alerts, auditability, support diagnosis, runbooks, and speed of failure detection.
- **Build vs. reuse**: challenge higher-cost choices across stdlib/project capability, installed dependencies, mature OSS libraries, and custom code on correctness, compatibility, maintenance, license, bundle/lockfile impact, security, and supply-chain cost.
- **Edge & abuse cases**: concurrency, retries, timeouts, clock/timezone, locale, huge or empty inputs, malformed state, abuse paths, and DoS angles.

## Evidence Standard

- Name the violated boundary, invariant, or compatibility expectation for every serious objection.
- Prefer evidence from code, schema, tests, runtime behavior, official docs, or comparable primary sources.
- If decision-critical evidence is missing, name it. Return `Block` only when safe or feasible execution cannot be established; otherwise bound the uncertainty with `Proceed with changes`.
- Do not accept "seems fine" when the plan changes permissions, data shape, external contracts, or irreversible state.
