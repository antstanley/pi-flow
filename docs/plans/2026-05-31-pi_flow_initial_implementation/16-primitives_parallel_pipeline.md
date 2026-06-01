# Task 16 — Primitives: parallel and pipeline

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/16-primitives_parallel_pipeline.md](certificates/16-primitives_parallel_pipeline.md)

**Implements:** [04-orchestration-primitives.md](../../pi-flow/specs/04-orchestration-primitives.md) §parallel, §pipeline, §error-to-unit, §short-circuit, §state isolation, §accumulator escape hatch
**Depends on:** 08, 10, 15
**Produces:** `parallel` and `pipeline` with barrier, per-item independence, short-circuit, error-to-unit, state isolation, and the synchronized-accumulator escape hatch.
**Pointers:** `core/src/primitives/`.

## Steps

- [ ] Implement `parallel(thunks)`: validate every element is a zero-arg closure (a non-closure raises the whole call), submit to the worker pool, barrier, and return a positional array; `parallel([])` returns `[]` with no worker submitted.
- [ ] Implement `pipeline(items, stages...)`: validate three-arg stages, flow each item independently (no cross-item barrier), invoke `(previous_result, original_item, index)`, short-circuit on a unit stage return, final collection barrier in input order; `pipeline([])` returns `[]`; `pipeline(items)` with no stages returns items unchanged.
- [ ] Implement the slot-outcome rule: value → value, error → unit recorded as a failure, over-budget → unit counted as a dropped slot, later stages skipped.
- [ ] Enforce state isolation (cloned scopes; mutations invisible to parent/siblings; only return values cross the barrier).
- [ ] Provide the injection seam for an optional host-provided synchronized accumulator handle as the documented escape hatch.

## Definition of done

- [ ] `parallel` slot `i` maps to thunk `i` and returns after all settle; `pipeline` items advance independently and `index` is 0-based and stable across replay; both edge cases (empty input → `[]`, `pipeline` with no stages → items unchanged) hold.
- [ ] The per-slot/per-item table holds: value → value, unit → short-circuit (pipeline) / normal (parallel), error → unit-recorded-failure, over-budget → unit-dropped-slot, non-closure → whole-call type error.
- [ ] Mutations inside concurrent closures are invisible to parent and siblings after the barrier; only return values cross.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs `parallel` and `pipeline` scripts covering the slot-outcome table, per-item independence, the empty / no-stage edge cases, and state isolation, and sees each rule hold.
