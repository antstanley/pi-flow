# Documentation

This tree holds the canonical design specifications for the Pi agent harness and its extensions. Specs describe what the code does; they are layered into repo-wide globals and per-extension sets.

## Global specs (`specs/`)

Repo-wide, cross-cutting references. Per-extension specs build on these.

| File                                                                   | Topic                                                                                                                                                                                                    |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [specs/architecture-principles.md](specs/architecture-principles.md)   | Hexagonal core/ports/adapters, determinism and bounded-resource principles, dependency direction, errors-as-values, concurrency principles.                                                              |
| [specs/development-guidelines.md](specs/development-guidelines.md)     | Tiger Style + Rust: toolchain, assertions and defensive coding, bounded resources, no `unsafe`, error handling, the testing pyramid (incl. deterministic-replay and property tests), Definition of Done. |
| [specs/canonical-types.schema.json](specs/canonical-types.schema.json) | Shared primitive types (`Id`, `RunId`, `Timestamp`, `Millis`, `TokenCount`, `Bytes`, `NonEmptyString`, `ErrorEnvelope`).                                                                                 |

## Per-extension specs

### Pi Flow (`pi-flow/specs/`)

One extension providing two capabilities: **dynamic workflows** (user-authored orchestration scripts that fan out subagents under hard bounds, with a sandboxed deterministic script engine, journal-based resumable replay, token budgets, an approval surface, and telemetry) and **subagent development** (defining, registering, and delegating to reusable subagents). It ships as a TypeScript adapter shell over a Rust core. Start at [pi-flow/specs/00-overview.md](pi-flow/specs/00-overview.md); the set is indexed in [pi-flow/README.md](pi-flow/README.md).

## Plans

Implementation plans live under `plans/`. A plan is a dependency-ordered, reviewability-biased decomposition of a spec into task packages, each with a definition of done and a done certificate.

| Plan | Source spec | Status |
| --- | --- | --- |
| [Pi Flow — initial implementation](plans/2026-05-31-pi_flow_initial_implementation/plan.md) | [pi-flow/specs/](pi-flow/specs/00-overview.md) | Draft |

## Conventions

- Each markdown spec opens with a status line and closes with an `Assumptions and open questions` block.
- Per-extension pages reference global pages with a "Read first" pointer rather than restating them.
- Machine-readable entity shapes live in `canonical-types.schema.json` sidecars (JSON Schema Draft 2020-12); per-extension schemas reference the global schema for shared primitives.
