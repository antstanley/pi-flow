# Done Certificate — Task 16: Primitives: parallel and pipeline

**Task:** [16-primitives_parallel_pipeline.md](../16-primitives_parallel_pipeline.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 16. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 16) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** `parallel` and `pipeline` are script-callable with a barrier, per-item independence, short-circuit on a unit stage return, error-to-unit, state isolation, and the optional synchronized-accumulator escape hatch.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 16 adds the `parallel` and `pipeline` primitives into `core/src/primitives/`, building on Task 15's primitive surface and reaching down to Task 08's worker pool and Task 10's guards. It must not break: Task 15's already-registered primitive bindings (`agent`, `phase`, `log`, `args`, the read-only `budget` handle) and the `workflow`-absent-in-child rule; Task 08's clone-by-value barrier and `DEFAULT_CONCURRENCY` permit cap; and Task 10's two spawn guards (cap then budget) blocking only new launches while preserving in-flight work.

## Obligations

- **O1 — Slot/item mapping, independent advance, stable 0-based index, and the two edge cases.**
  - *Claim:* in `parallel`, slot `i` of the returned positional array maps to thunk `i` and the call returns only after all slots settle; in `pipeline`, items advance independently with no cross-item barrier, the per-stage `index` argument is 0-based and stable across replay, the final collection barrier yields results in input order; `parallel([])` and `pipeline([])` both return `[]`, and `pipeline(items)` with no stages returns items unchanged.
  - *Evidence to collect:* read the `parallel` and `pipeline` implementations in `core/src/primitives/`. Confirm `parallel` submits thunk `i` to the worker pool and assembles a positional array indexed by submission slot, and that `parallel([])` returns `[]` with no worker submitted. Confirm `pipeline` flows each item through its stages independently (no shared barrier between items), invokes each stage as `(previous_result, original_item, index)` with a 0-based `index`, and applies a final collection barrier in input order. Run the Step/DoD-required tests covering: positional slot↔thunk mapping; per-item independent advance; `index` 0-based and identical under deterministic replay; `parallel([])` → `[]`; `pipeline([])` → `[]`; `pipeline(items)` with no stages → items unchanged.
  - *Checks:* resolution — confirm `parallel` reaches Task 08's worker pool for submission and the barrier (not an ad-hoc local loop); confirm the `pipeline` final collection orders by original input index, not completion order.
  - *Status:* ☐ unverified

- **O2 — The per-slot / per-item outcome table holds, including the non-closure whole-call error.**
  - *Claim:* for each slot/item the outcome rule holds: value → value; unit → short-circuit (pipeline) / normal value carried (parallel); error → unit recorded as a failure; over-budget → unit counted as a dropped slot with later stages skipped; a non-closure element raises a type error for the whole call.
  - *Evidence to collect:* read the slot-outcome handling in `core/src/primitives/`. Confirm: `parallel` validates every element is a zero-arg closure and a non-closure raises the whole call (no partial submission); `pipeline` validates three-arg stages; a stage/thunk error becomes unit recorded as a failure; an over-budget result becomes unit counted as a dropped slot and skips later stages for that item; a unit return short-circuits the pipeline item. Run the Step/DoD-required slot-outcome-table tests asserting each transition: value→value, unit→short-circuit (pipeline) / normal (parallel), error→unit-recorded-failure, over-budget→unit-dropped-slot, non-closure→whole-call type error.
  - *Checks:* resolution — confirm the over-budget outcome originates from Task 10's budget/cap guard signal (the in-barrier error-to-unit hook), not a primitive-local re-implementation of the threshold; confirm the non-closure validation rejects before any worker is submitted.
  - *Status:* ☐ unverified

- **O3 — State isolation: concurrent-closure mutations invisible to parent and siblings; only return values cross.**
  - *Claim:* mutations performed inside concurrent closures (parallel thunks or pipeline stages) are invisible to the parent scope and to sibling closures after the barrier; only return values cross the barrier.
  - *Evidence to collect:* read the scope-isolation path in `core/src/primitives/` and confirm each concurrent closure runs against a cloned scope (delegating to Task 08's clone-by-value worker pool) so a mutation cannot reach the parent or a sibling. Run the Step/DoD-required state-isolation test that mutates a captured variable inside concurrent closures and asserts the parent scope and every sibling view are unchanged after the barrier, with only the returned values present.
  - *Checks:* resolution — confirm isolation is achieved through Task 08's cloned-scope barrier rather than a primitive-local copy that could share a reference; confirm the documented synchronized-accumulator escape hatch (Step 5) is the only sanctioned cross-closure shared state and is host-provided through an injection seam, not implicit.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the `parallel`/`pipeline` module meets the repo baseline — clean stable-Rust build with zero warnings, formatting and lint clean, no unsafe, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in force for the crate. Grep the new `core/src/primitives/` `parallel`/`pipeline` library paths for `unwrap(`/`expect(`/`panic!`/`unreachable!` and confirm none on non-test paths. Confirm any new bound (e.g. arity for the three-arg stage check, or worker-submission limits) references a Task 02 named constant rather than an inline literal, and that the public `parallel`/`pipeline` entry points assert pre/postconditions over both positive (closures / three-arg stages, non-empty input) and negative (non-closure element, wrong stage arity, empty input) space.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs `parallel` and `pipeline` scripts covering the table, independence, edge cases, and isolation and sees each rule hold (Reviewable).**
  - *Claim:* a reviewer can run `parallel` and `pipeline` scripts covering the slot-outcome table, per-item independence, the empty / no-stage edge cases, and state isolation, and observe each rule hold.
  - *Evidence to collect:* run the Reviewable `parallel` and `pipeline` scripts (via `cargo test` or the named script harness) that exercise: each slot-outcome transition (value, unit/short-circuit, error→unit failure, over-budget→dropped slot, non-closure→whole-call error); pipeline per-item independence; `parallel([])` and `pipeline([])` → `[]` and `pipeline(items)` with no stages → items unchanged; and a mutating concurrent closure. Observe the positional/input-ordered results, the recorded failures and dropped slots, the short-circuited items, the unchanged parent/sibling scopes, and each edge-case return value.
  - *Status:* ☐ unverified

## Regression check

- **Task 15 (primitives: agent, phase, log, args, budget).** Trace that adding `parallel` and `pipeline` to `core/src/primitives/` leaves the previously registered bindings (`agent`, `phase`, `log`, `args`, and the read-only `budget` handle) callable and unchanged, and that `workflow` remains absent inside a child scope. Outcome: ☐ (PRESERVED / REGRESSION).
- **Task 08 (worker pool, permit limiter, cancellation).** Trace that `parallel` submission runs through the bounded worker pool under the `DEFAULT_CONCURRENCY` permit cap with clone-by-value scope snapshots, and that cancellation still preserves already-returned slot results. Outcome: ☐ (PRESERVED / REGRESSION).
- **Task 10 (budget handle and the two spawn guards).** Trace that the over-budget slot outcome is driven by the cap-then-budget guard sequence blocking only new launches (in-flight slots settle and return), with the in-barrier error-to-unit hook mapping the trip to a dropped slot. Outcome: ☐ (PRESERVED / REGRESSION).

## Residue

- The synchronized-accumulator escape hatch is provided as an injection seam only; the host-side accumulator implementation and its concurrency guarantees live with the host adapter (Bridge / shell tasks), not this task.
- The runtime `agent()` spawn semantics invoked from within parallel thunks or pipeline stages are owned by Tasks 13–15; this task composes those calls under a barrier but does not redefine spawn, nudge, or stall handling.
- End-to-end deterministic-replay of full parallel and pipeline scripts as a corpus is consolidated in the run-driver and DoD-gate tasks (17, 25); O1's `index`-stable-across-replay evidence here is the per-primitive slice, not the whole corpus.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
