# Done Certificate — Task 10: Budget handle and the two spawn guards

**Task:** [10-budget_guards.md](../10-budget_guards.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 10. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 10) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The read-only `budget` global and the two guards (agent-call cap then budget) trip at the exact thresholds, block only new launches, preserve in-flight work, and emit telemetry once per trip.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** The prior surfaces this task extends must not regress: task 04's `TokenMeter` port (the sole source of `total`/`spent()`) and its `FakeTokenMeter` (controllable total/spent) continue to compile object-safe `Send + Sync` and resolve as `Arc<dyn Trait>`; task 09's `Telemetry` port stays fire-and-forget (a slow/absent/erroring fake never blocks or fails the run) and its one-event-per-occurrence guard for cap/budget telemetry holds; task 02's named constants (notably `MAX_AGENT_CALLS`) remain the single source of every bound, referenced by name with no competing inline literal.

## Obligations

- **O1 — Tally counts live launches only; cap raises `AgentCallCapExceeded` when the next launch would exceed `MAX_AGENT_CALLS`; budget raises `BudgetExceeded` when `spent() >= total`; cap is checked before budget on every spawn.**
  - *Claim:* under `core/src/budget/` a per-run tally advances on a live launch and not on a cached replay hit; the cap guard raises `AgentCallCapExceeded` exactly when launching the next call would push the tally past `MAX_AGENT_CALLS` (task 02's named constant); the budget guard raises `BudgetExceeded` exactly when `spent() >= total`; and on every spawn the cap guard runs first, then the budget guard.
  - *Evidence to collect:* read `core/src/budget/` and confirm (a) the tally increments only on a live launch path, not on a cached-replay-hit path; (b) the cap comparison uses `MAX_AGENT_CALLS` by name from task 02's constants module, with the unbounded-loop remediation message on `AgentCallCapExceeded`; (c) the budget guard compares `spent() >= total`; (d) the two guards are sequenced cap-then-budget for every spawn. Run `cargo test` and confirm the threshold tests pass: the cap trips on the launch that would exceed `MAX_AGENT_CALLS` and not before, the budget trips at `spent() >= total` and not before, and the guard-order test observes the cap raised first when both would trip.
  - *Checks:* resolution — confirm the threshold figures are read from the `TokenMeter` port (task 04) for `spent()`/`total` and from task 02's `MAX_AGENT_CALLS` for the cap, not from inline literals. Regression — a cached replay hit (the hit path the runner will drive in task 13) does not advance the tally; confirm the increment sits on the live-launch branch only.
  - *Status:* ☐ unverified

- **O2 — `remaining()` is unbounded when `total` is unit and `max(0, total − spent())` otherwise; reading `remaining()` is side-effect-free.**
  - *Claim:* the read-only `Budget` handle exposes `total` (number-or-unit), `spent()`, and `remaining()`; `remaining()` returns unbounded when `total` is unit and `max(0, total − spent())` otherwise; reading `remaining()` mutates nothing and consumes no budget.
  - *Evidence to collect:* read the `Budget` handle in `core/src/budget/` and confirm `total`/`spent()`/`remaining()` read figures from the `TokenMeter` port (task 04) and that the handle holds no mutable state it writes on a read. Run `cargo test` and confirm: with `total` unit (`FakeTokenMeter` reporting no target) `remaining()` is unbounded; with a numeric `total` and `spent() <= total`, `remaining()` equals `total − spent()`; with `spent() > total`, `remaining()` is `0` (the `max(0, …)` floor); and a test that reads `remaining()` twice with no intervening `agent()` call shows the read itself caused no spend change.
  - *Checks:* resolution — `spent()` and `total` resolve through the `TokenMeter` port (task 04), confirming the handle reads the host figures and never accounts tokens itself.
  - *Status:* ☐ unverified

- **O3 — A trip blocks new launches while in-flight agents settle and return; a top-level trip yields a `Failed` `RunOutcome` with completed agents counted.**
  - *Claim:* a cap or budget trip is block-new-preserve-in-flight, distinct from cancellation: the next launch does not spawn, already-spawned agents finish and their results are preserved and returned through the normal paths, and the in-barrier error-to-unit hook converts an over-guard thunk/item to unit in its slot; a guard raised by a bare top-level `agent()` call propagates to a `Failed` `RunOutcome` with the agents that did complete counted in `agent_count`.
  - *Evidence to collect:* read `core/src/budget/` for the block-new-preserve-in-flight path, the in-barrier error-to-unit hook, and the top-level propagation to a `Failed` `RunOutcome`. Run `cargo test` and confirm: a block-new-preserve-in-flight test where, after a trip, no new agent spawns while a still-running agent settles and returns its result; an error-to-unit test where an over-guard slot inside a barrier yields unit and is counted as a dropped slot rather than aborting the call; and a top-level-trip test where a bare `agent()` trip yields a `Failed` `RunOutcome` carrying the error and the count of agents that completed.
  - *Checks:* resolution — confirm the trip path does not cancel in-flight agents (it must not invoke the cancellation teardown from the execution engine); the distinction is preserve-and-block, not abort. Regression — completed agents recorded before the trip are still journaled/counted so the prefix remains replayable.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the task satisfies the repo baseline: clean stable-Rust build with zero warnings; `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass; `#![forbid(unsafe_code)]` holds; typed errors with no `unwrap`/`expect`/`panic` on library paths; every new bound is a named constant; and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` holds for the crate and grep `core/src/budget/` for any `unwrap`/`expect`/`panic!` on non-test library paths (expect none). Confirm the cap bound is `MAX_AGENT_CALLS` referenced by name from task 02 with no competing inline literal, and that `AgentCallCapExceeded`/`BudgetExceeded` are typed errors. Confirm the public guard/handle functions assert pre/postconditions across positive space (under threshold) and negative space (at/over threshold, `total` unit).
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the guard-order, threshold, and block-new-preserve-in-flight tests, including the `while budget.remaining() > 0` with-no-target case stopping at `MAX_AGENT_CALLS` (Reviewable).**
  - *Claim:* a reviewer can run the guard-order, threshold, and block-new-preserve-in-flight tests — including the `while budget.remaining() > 0 { agent(...) }` case with no token target set — and observe each pass, with the no-target loop stopping at `MAX_AGENT_CALLS` by raising `AgentCallCapExceeded` (because `remaining()` is unbounded when `total` is unit).
  - *Evidence to collect:* run `cargo test` for the named guard-order, threshold, block-new-preserve-in-flight, and no-target-loop tests. Observe each pass; in particular observe the `while budget.remaining() > 0` no-target test launch exactly `MAX_AGENT_CALLS` live agents and then raise `AgentCallCapExceeded`, never the budget guard.
  - *Status:* ☐ unverified

## Regression check

- **Task 04 (Host Port traits + fakes — `TokenMeter`).** Trace: after `core/src/budget/` reads `total`/`spent()` through the `TokenMeter` port, the port still compiles object-safe `Send + Sync` and `FakeTokenMeter` still drives controllable total/spent through `Arc<dyn Trait>`; the budget handle never accounts tokens itself. ☐ (PRESERVED / REGRESSION)
- **Task 09 (observability — `Telemetry` and the once-guard).** Trace: emitting `agent_cap_exceeded`/`budget_cap_exceeded` on a trip uses task 09's fire-and-forget emission and its one-event-per-occurrence guard, so a slow/absent/erroring `Telemetry` fake never blocks or fails the run and each ceiling fires exactly one telemetry event. ☐ (PRESERVED / REGRESSION)
- **Task 02 (named constants).** Trace: the cap guard references `MAX_AGENT_CALLS` by name; no competing inline literal for the cap is introduced in `core/src/budget/`. ☐ (PRESERVED / REGRESSION)

## Residue

- The exact place the two guards sit inside the spawn lifecycle (after the cancellation check, before index assignment and journal lookup) is owned by the agent runner (tasks 13/14); this task proves the guards and their fixed order, not their wiring into the live spawn sequence.
- Whether `budget` should expose a per-run subtotal alongside the harness-wide `spent()`, and whether an over-budget `parallel` slot should be distinguishable from an over-call-cap slot in `failures`, are spec-level open questions (spec page 06) deferred and not exercised here.
- The 85% core-coverage floor is a task 25 gate, not asserted here.
- None further noted at authoring.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
