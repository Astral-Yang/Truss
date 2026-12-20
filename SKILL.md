---
name: truss
description: Truss — minimal, verifiable, agent-native software architecture for AI-led development (vibe coding). Use for minimal architecture design, over-engineering audits, architecture reviews, layering and abstraction trade-offs, verifiable refactoring, project AGENTS.md initialization, and tasks explicitly requesting Truss / agent-native implementation, debugging, or controlled rule experiments. Do not trigger for trivial edits or obvious one-line changes.
---

# Truss

Follow the user's language and project constraints. Pick the shortest matching workflow, or compose workflows in dependency order for mixed requests. Design, audit, and experiment planning are read-only by default; when implementation is explicitly requested, complete and verify within authorized scope. Ask clarifying questions only when missing information changes critical behavior, compatibility, or irreversible operations; for small reversible choices, follow project conventions and state assumptions briefly.

## Core Principles & Change Boundaries

1. **Trace a real path**: Trace one end-to-end acceptance path from entry point through rules, state writes, external side effects, failure returns, and tests. Use a proposed path with explicit assumptions for greenfield projects. Expand to registration points, callers, and compatibility constraints when encountering dynamic binding, async callbacks, or public interfaces.
2. **Context locality first**: Within hard constraints, organize code vertically around co-changing business capabilities so a single change does not bounce across pass-through layers. Let semantically independent implementations evolve separately instead of extracting speculative shared abstractions.
3. **Explicit contracts & verifiable loops**: Prefer strong types, explicit schemas/contracts, and deterministic automated checks (`typecheck`, `lint`, `test`) at module boundaries so regressions surface statically or in fast tests rather than relying on human memory.
4. **Load-bearing rigor, not dogma**: Compare the direct implementation against the strongest alternative (and the status quo for existing projects). Ask which observable guarantee is lost by removing a layer, and which concrete failure mode is blocked by adding one. State revisit triggers for deferred designs. Check migration-heavy decisions upfront (public protocols, persistence formats, auth, concurrency, failure recovery). Never judge architecture by layer, file, or line counts; execute simple reversible tasks directly without formal analysis.

## Workflows

- **Initialize project rules (`AGENTS.md`)**: Read `assets/AGENTS.md` only when asked to write project conventions. Inspect existing root/subdirectory rules, merge missing items, and preserve project-specific limits. Verify manifests, scripts, and CI before adding entry points and commands; mark unexecuted commands `[unverified]`. Never copy the entire skill prompt into project rules.
- **Design**: Use one end-to-end scenario to specify module responsibilities, explicit contracts, data flow, failure paths, acceptance tests, and deferred items. Name the condition most likely to invalidate the design. Add diagrams only when helpful.
- **Implement or fix**: Read `references/coding.md`. Check the baseline and reproduce bugs first. Land the smallest complete change, run targeted checks first, then widen by blast radius. Avoid drive-by refactors. Report changes, actual verification results, and unverified items directly.
- **Audit or refactor**: Read `references/review.md`. Classify findings as `keep`, `simplify`, `tighten`, or `insufficient evidence`. Audits report evidenced findings only; refactors lock observable behavior first and proceed in small reversible steps.
- **Evaluate rules or architecture**: Read `references/experiment.md` only when comparing rule or architecture impact. Separate quality from cost, and keep failed runs and unknown values.

Review the final diff and preserve existing user work. Never present predictions as measured results, and never optimize metrics by dropping needed context, weakening assertions, skipping failures, or hiding errors.
