# Code Review Criteria

Apply the checks relevant to the agreed scope and changed behavior.

## Scope & Contracts
- **Strict scope**: every changed line must trace to the agreed task. Flag unapproved defensive guards or restrictions (even if well-intentioned), unrelated refactors, formatting churn, debug code, temporary files, secrets, or generated noise.
- **Replacement contracts**: when a dependency or pipeline stage is replaced, verify only agreed behavior changed — including transforms/wrappers, downstream propagation of completion and errors, retries, side effects, observability, and user-visible output.
- **Impact & compatibility**: keep changes within intended scenarios; verify APIs, data shapes, migrations, flags, old clients, historical data, and existing behavior stay intact unless explicitly changed.

## Behavior & Risk
- **Full path & state lifecycle**: verify the full execution path. For stateful behavior, check ownership and the set/read/clear lifecycle, including repeated entry, stale data, and source-specific state.
- **Risk boundaries**: inspect trust boundaries, permissions, data integrity, rollback safety, privacy, external contracts, and operational failure modes.

## Readability, Structure & Semantics
- **Collaborative readability**: primary design criterion after correctness and explicit constraints — can collaborators understand the code without conversation context? Flag needless verbosity, dense compression, or fragmented flow with concrete examples while preserving helpful explanatory structure.
- **Abstraction & splitting**: follow project size and linter limits. Each layer should own coherent rules or design decisions and lower caller knowledge or change cost (counting call order, state assumptions, and failure behavior). Flag compressed coupling, pass-through layers, unsupported extension points, and unrelated legacy cleanup; otherwise do not flag length or execution-phase grouping without concrete comprehension or change cost.
- **Naming & variable semantics**: symbols should be clear at the usage site without tracing implementations; flag vague names, redundant filler, ambiguous booleans, double negatives, and positional modes. Type compatibility alone is insufficient — flag assigned values that overload a variable with a hidden second meaning or implicit sentinel state.

## Dependencies, Ownership & Disclosure
- **Reuse cost**: prefer supported mature libraries when they improve total quality; reject dependencies whose compatibility, maintenance, size, or supply-chain cost outweighs the benefit.
- **Repository & deployment ownership**: reject unapproved imports, runtime paths, install-time coupling, or asset reads from sibling checkouts, reference repos, or user-specific absolute paths.
- **Safe disclosure**: sanitize command evidence and final summaries; never expose secrets, credentials, private URLs, or sensitive identifiers unless exact values are required and safe to share.
