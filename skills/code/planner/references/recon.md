# Recon

Map current behavior before explaining it or choosing an edit surface.

## Trace the Flow

- Start with user-supplied runtime evidence, named reference implementations, or requested local sources when they can answer directly; do not substitute a broader source the user excluded.
- **Diagnosis**: establish observed facts and the symptom to explain before evaluating candidate causes (including user suggestions). Seek evidence that distinguishes causes; a plausible code path or a mismatch between signals with different semantics does not prove causation.
- **Reuse established findings**: keep verified references and results while applicable. Reopen investigation only for a missing fact, conflicting evidence, or a relevant source change; limit freshness checks to mutable facts needed for the next step. Retain the minimal safe result needed for an authorized next step and stop once its evidence needs are met.
- Start at the relevant entry point and trace necessary upstream and downstream behavior, including affected callers, before choosing an edit surface.
- **Scope absence claims**: bound absence claims to inspected paths and available evidence. Before ruling out a behavior, trace relevant triggers back from the actual execution entry point; distinguish no matching records from unreadable or unavailable data.
- Verify the definition and layer accessibility of any type, field, or signal before relying on it.
- For cross-repo or runtime work, confirm owner, canonical command, target surface, and mock/data route from primary local evidence before launching; stop once the applicable facts and proof path are known.

### Typical Entry Points

- **UI**: rendered component -> trace props and state upward.
- **API**: route/controller -> trace auth, validation, service, model, and storage.
- **Flags / gated behavior**: consuming condition -> trace flag source.
- **Jobs / payloads**: type/schema -> trace producer, transport, consumer, and retries.

## Build the Map

- Identify definitions, readers, writers, transforms, and adapters.
- Identify scenario gates (locale, region, environment, platform, auth mode, feature flags).
- Record each relevant file, tight line reference, and one-sentence role; quote only minimal evidence.

## Cross-Repo Checks

- For upgraded or pinned dependencies, inspect both the consumer diff and the package surface.
- Treat a named sibling or reference repo as read-only design evidence by default — not permission to add a compile-time/runtime dependency, copy credentials, or rely on its checkout path. Extract the behavior and responsibility split, adapt locally, and propose any dependency or sensitive-data reuse explicitly for approval.
- When replacing a dependency or pipeline stage, compare current vs. replacement behavior across inputs, transforms/wrappers, completion signals (return values, promises, callbacks), errors, retries, side effects, observability, and user-visible output. Distinguish intended changes from reference-specific policies or defaults; implementation changes do not authorize silent contract changes.
- Search sibling repos intentionally instead of drifting across the filesystem, and state material deviations from any reference implementation.

## Common Traps

- Do not edit before locating the source, owner, and gate.
- Do not broaden a scoped branch unintentionally or treat package-owned behavior as local.
