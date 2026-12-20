# Project Engineering Conventions

<!-- If you also use Claude Code, reference or mirror this file in CLAUDE.md so these coding habits apply automatically in every session. -->

## Entry Points & Verification Commands
<!-- Replace placeholders after verifying manifests (package.json / Cargo.toml / pyproject.toml / Makefile / CI); mark commands not actually run as [unverified]. -->
- **Core entry points**: `<to-verify: app entry / router / main modules>`
- **Build**: `<to-verify>`
- **Typecheck & lint**: `<to-verify>`
- **Tests**: `<to-verify: unit / targeted test command>`

## Scope & Execution
- Confirm observable acceptance criteria, explicit exclusions, and invariants before editing. Audits and designs are read-only by default; implement and verify directly when explicitly requested.
- Read local rules, entry points, callers, and tests first. Expand inspection along state writes, error propagation, and external dependencies to avoid cross-module surprises. Preserve existing user edits.
- Separate hypotheses from verified facts. Ask only when missing information changes key behavior, compatibility, or irreversible operations; for small reversible choices, follow project conventions and note assumptions briefly.

## Architecture Decisions (Truss / Agent-Native)
- **Locality first**: Among options meeting correctness, security, data integrity, compatibility, and performance budgets, prefer the one easiest to locate, edit locally, verify independently, and revert. Group code vertically by co-changing behavior rather than scattering pass-through layers for human org-chart conventions.
- **Explicit contracts**: Make state ownership, mutation points, resource cleanup, and external side effects explicit. Use strong types and explicit schemas/contracts at module boundaries, keep a single source of truth for core business rules, and keep naming and control flow readable by both humans and agents.
- **Restrained abstraction**: Before adding or removing an interface, layer, framework, or dependency, state the current problem, the simplest alternative, and the guarantee gained or lost. Let semantically independent implementations evolve separately; defer speculative abstractions and record when to revisit them.
- **Respect load-bearing boundaries**: Single-implementation wrappers may enforce auth, transactions, platform isolation, concurrency control, or test seams—verify call paths before removing them. Design high-migration-cost boundaries (public protocols, persistence formats) upfront.
- **No mechanical metrics**: Never split or merge code solely by line count, layer count, duplication count, or token budget. Avoid hidden dependencies and god modules. Skip formal architecture write-ups for small changes.

## Coding Habits (Always-On Guardrails)
- **Vertical co-location**: Place validation, core logic, data access, and feature tests together by capability; do not scaffold empty `controllers / services / repositories / dto / mappers` folders upfront.
- **No empty pass-through wrappers**: Skip single-implementation interfaces (`IXxxService`) and mechanical `Entity -> DTO -> VO` mappers when there is no real isolation, auth, transaction, or redaction boundary.
- **No flag-driven premature DRY**: Keep superficially similar code separate when change reasons differ; do not merge into `common/utils` with boolean or enum mode flags.
- **Explicit dependencies & control flow**: Prefer explicit parameters, strong types, and direct calls over implicit DI scanning, string reflection, or global event buses that break static tracing.
- **Fail explicitly at boundaries**: Surface failure paths via typed errors, explicit `Result` types, or clear exceptions; do not swallow errors in `try/catch` and return `null` or fake defaults.
- **Test behavior, not mock choreography**: Verify observable inputs, outputs, state transitions, and failure paths at module boundaries rather than asserting internal mock call sequences.

## Verification & Delivery
- Use the verified build, typecheck, lint, and test commands above. Reproduce bugs before fixing; lock observable behavior before refactoring; cover affected success, failure, and boundary paths.
- Check callers and contracts for cross-module changes, verify migration and recovery for data changes, and require matched benchmarks for performance claims. Never weaken assertions, skip failures, or pass simulated output off as real runs.
- Inspect the final diff and strip unrelated edits. Report changes, commands actually run with results, unverified items, and residual risks. Include compatibility and rollback steps for major changes. Never expose secrets or user data.
