# AI Coding Habits & Anti-Patterns

When writing or editing code, resist legacy horizontal-layering habits designed for human org charts. Keep every change path locally visible, statically traceable, and directly verifiable. Each rule includes explicit exceptions to prevent dogma.

1. **Co-locate vertically by capability**
   - **Default**: Place input validation, core business rules, data access, and feature tests together in the same feature directory or module to minimize cross-file jumps.
   - **Avoid**: Scaffolding empty `controllers / services / repositories / dto / mappers` folders before complexity justifies them.
   - **Exception**: In mature repositories with established, stable directory conventions where a local change should not disrupt consistency, follow existing boundaries.

2. **Skip load-free single-implementation wrappers & mechanical DTOs**
   - **Default**: Use concrete types and direct functions when only one implementation exists; reuse explicit types within the same trust boundary.
   - **Avoid**: Extracting `IXxxService` / `BaseXxx` for a single class, or writing boilerplate `Entity -> DTO -> VO` mappers that only copy identically named fields.
   - **Exception**: Keep the wrapper when it carries real load—external API redaction, auth enforcement, transactions, retry mapping, platform isolation, or external I/O test seams.

3. **Prefer controlled duplication over flag-driven utility helpers**
   - **Default**: Keep two superficially similar implementations separate when they evolve for different reasons.
   - **Avoid**: Extracting a `common/utils` helper stuffed with boolean or enum branch flags just to eliminate two similar blocks.
   - **Exception**: Core business rules (pricing, authorization, state-machine invariants) must keep a single authoritative source.

4. **Keep dependencies and control flow explicit**
   - **Default**: Wire dependencies through explicit parameters, strong types, and direct calls so static search traces callers and callees cleanly.
   - **Avoid**: Implicit DI auto-scanning, string-based reflection, global event buses, or hidden middleware that mutates context invisibly.
   - **Exception**: Where a framework or plugin architecture requires dynamic registration, maintain an explicit index at the registration point.

5. **Fail explicitly at boundaries—never swallow errors silently**
   - **Default**: Expose failure paths through typed errors, explicit `Result` types, or clear exceptions so callers and typecheckers must handle them.
   - **Avoid**: Catching exceptions in middle layers and returning `null`, empty collections, or fake defaults that mask failures.
   - **Exception**: Explicitly degraded non-critical external dependencies, which must log structured context and document fallback semantics.

6. **Test observable behavior, not internal mock choreography**
   - **Default**: Test real inputs, outputs, state transitions, and failure paths at module boundaries; prefer in-memory implementations or lightweight fakes for external I/O.
   - **Avoid**: Brittle mock tests asserting "Service called Repo.save once"—they break on harmless refactors while missing real bugs.
   - **Exception**: Asserting mandatory external side-effect contracts (e.g., idempotent billing calls, audit event emission) at system boundaries.
