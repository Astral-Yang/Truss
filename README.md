<div align="center">
  <img src="./assets/icon.svg" alt="Truss" width="96" height="96" />
  <h1>Truss</h1>
  <p><strong>Minimal, verifiable, agent-native software architecture.</strong></p>
  <p>
    English · <a href="./README.zh-CN.md">简体中文</a> ·
    <a href="./SKILL.md">Agent Skill</a> ·
    <a href="./LICENSE">MIT License</a>
  </p>
  <p>
    <a href="#why-truss">Why Truss</a> ·
    <a href="#core-principles">Principles</a> ·
    <a href="#workflows">Workflows</a> ·
    <a href="#installation--usage">Installation</a> ·
    <a href="#usage-playbooks">Playbooks</a> ·
    <a href="#repository-layout">Structure</a>
  </p>
</div>

## Why Truss

Traditional horizontal layering (`controllers / services / repositories / DTOs`) was largely invented to coordinate human teams and match human reading habits. When LLMs write and maintain most of the code (vibe coding / agent-led development), those horizontal layers often become pure friction: they scatter a single change across half a dozen files, dilute context windows, hide side effects behind pass-through wrappers, and slow down verification.

**Truss** is an Agent Skill that treats codebase architecture like a structural truss—**every member must carry real load**. Instead of mechanically minimizing file counts or blindly preserving legacy layers, it optimizes for context locality, explicit contracts, and fast, machine-verifiable feedback loops.

> [!NOTE]
> **Always-on vs. On-demand**: `$truss` runs on demand when invoked. To make Truss coding habits apply automatically in every session, initialize your repository's `AGENTS.md` (and reference or mirror it in `CLAUDE.md` if you use Claude Code).

## Core Principles

- **Context locality over horizontal layering**: Group code vertically by co-changing behavior so an agent can trace, edit, and verify a complete path without jumping across pass-through layers.
- **Explicit contracts & verifiable loops**: Prefer strong types, explicit schemas/contracts, and deterministic automated checks (`typecheck`, `lint`, `test`) at module boundaries so regressions fail fast and loudly.
- **Restrained abstraction**: Let semantically independent implementations evolve separately instead of forcing premature DRY. Defer speculative abstractions and state clear triggers for revisiting them.
- **Load-bearing rigor, not dogma**: Never judge architecture by file count, layer count, or line count. Before removing a layer, verify which observable guarantee (auth, transactions, retry, concurrency, platform isolation) would be lost; before adding one, name the concrete failure mode it blocks.
- **Read-only by default & honest verification**: Design, audits, and experiment plans never mutate the workspace unless explicitly requested. Never weaken assertions, skip failing tests, or present predictions as measured results.

## Workflows

Truss uses progressive disclosure—`SKILL.md` stays compact, and detailed guides load only when the matching workflow runs:

| Workflow | Purpose | Loaded File |
|---|---|---|
| **Initialize `AGENTS.md`** | Merge project conventions and populate verified entry points and build/test commands from manifests & CI | `assets/AGENTS.md` |
| **Minimal Design** | Trace one end-to-end acceptance path with explicit contracts, failure paths, deferred items, and invalidation triggers | `SKILL.md` |
| **Implement or Fix** | Reproduce bugs first, apply Truss coding habits, land minimal complete changes, and avoid drive-by refactors | `references/coding.md` |
| **Audit or Refactor** | Run deletion analysis, surface implicit contracts, and refactor in small reversible steps locked by tests | `references/review.md` |
| **Evaluate Impact** | Design single-variable controlled comparisons separating pass rate & regressions from token/time cost | `references/experiment.md` |

## Installation & Usage

### Option 1: Install via Skills CLI

```bash
npx skills add <owner>/truss
```

### Option 2: Clone into your local Skills directory

Replace `<repo-url>` with your GitHub repository URL:

```bash
# Codex
git clone <repo-url> ~/.codex/skills/truss

# Claude Code
git clone <repo-url> ~/.claude/skills/truss
```

In environments that support explicit skill invocation:

```text
$truss audit this module for over-engineering and unnecessary layers
```

## Usage Playbooks

> [!TIP]
> Design, audit, and experiment prompts are **read-only by default**—Truss will not modify files until you explicitly ask it to implement or apply changes. Skip invoking `$truss` for trivial typo fixes or single-line edits.

### 1. Greenfield Project (Starting from Scratch)

The goal on a new repo is to avoid scaffolding empty horizontal layers (`controllers/`, `services/`, `repositories/`) before real requirements demand them.

1. **Initialize `AGENTS.md`** once your toolchain and manifests (`package.json`, `Cargo.toml`, `pyproject.toml`, CI) exist:
   ```text
   $truss Initialize AGENTS.md for this repo. Inspect our manifests and CI to fill in real entry points and build/typecheck/lint/test commands.
   ```
2. **Design the first vertical slice (read-only)** before writing boilerplate:
   ```text
   $truss Design the minimal architecture for the user checkout flow. Trace one end-to-end path, define explicit module contracts, list deferred abstractions, and state what would invalidate this design.
   ```
3. **Implement and verify** the agreed slice without speculative abstractions:
   ```text
   $truss Implement the checkout flow we agreed on with minimal complete changes, and verify it with typecheck and targeted tests.
   ```

### 2. Long-Maintained / Legacy Codebase

On a mature repository, **never blindly flatten existing layers**—a single-implementation wrapper may silently enforce auth checks, transactions, retry mapping, concurrency control, or public contracts. Use Truss incrementally:

1. **Merge `AGENTS.md` safely** while keeping existing team rules and subdirectory conventions intact:
   ```text
   $truss Review our existing AGENTS.md (and subdirectory rules) plus CI scripts, then merge missing Truss verification and boundary rules without dropping project-specific constraints.
   ```
2. **Audit one concrete change path first (read-only)** instead of reviewing the entire repo at once:
   ```text
   $truss Audit the order-refund path for over-engineering, pass-through wrappers, and implicit contracts. Read-only: classify each finding as keep, simplify, tighten, or insufficient evidence.
   ```
3. **Refactor one boundary at a time** with behavior locked beforehand:
   ```text
   $truss Simplify the pass-through wrapper we audited: lock observable behavior with characterization tests first, migrate callers in small reversible steps, and re-run typecheck and tests after each step.
   ```
4. **Land everyday features or bug fixes** without drive-by refactors:
   ```text
   $truss Reproduce the duplicate-webhook bug first, fix it with the smallest complete change, verify the affected failure paths, and leave unrelated layers untouched.
   ```

### 3. Evaluating Architecture or Rule Impact (Optional)

If you want evidence—not intuition—on whether Truss rules or a flatter vertical-slice structure actually improves pass rate and maintenance cost:

```text
$truss Design a single-variable controlled experiment comparing our current layered module against a behavior-equivalent vertical slice across 4 maintenance tasks.
```

## Repository Layout

Single-skill root layout—directly discoverable by Agent Skills CLIs and ready to clone into local skill directories:

```text
truss/
├── SKILL.md                  # Skill entry point, core principles, and workflow router
├── agents/
│   └── openai.yaml           # OpenAI / Codex Skill metadata and invocation policy
├── assets/
│   ├── AGENTS.md             # Project-level AGENTS.md starter template
│   └── icon.svg              # Vector skill icon
├── references/
│   ├── coding.md             # Day-to-day AI coding habits & anti-patterns
│   ├── review.md             # Architecture audit & incremental refactoring guide
│   └── experiment.md         # Controlled evaluation protocol for rules & architectures
├── README.md                 # English README
├── README.zh-CN.md           # Simplified Chinese README
├── LICENSE
├── .gitignore
└── .gitattributes
```

## Contributing

Issues and pull requests are welcome—especially real-world counterexamples where a Truss rule broke down, or controlled experiment results comparing layered vs. vertical-slice architectures.

## License

Released under the [MIT License](./LICENSE).
