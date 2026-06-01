# Done Certificate — Task 08: Bounded worker pool, permit limiter, and cancellation

**Task:** [08-worker_pool.md](../08-worker_pool.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 08. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 08) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** A parallel barrier of pure closures runs on cloned engines plus cloned scope snapshots under the permit cap; cancellation aborts in-flight work cooperatively while preserving already-returned results.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 08 adds the worker pool and permit pool into `core/src/sandbox/`, extending Task 07's engine. It must not break: Task 07's engine-config-and-limits behaviour — the orchestrator engine and every cloned worker engine carry identical hard limits and identical registered surface (cloning a worker engine yields the same ceilings and the same §02 surface), and the progress callback remains the single cooperative checkpoint that stops at a boundary, never mid-operation. It must also preserve Task 02's single-source-of-truth for `DEFAULT_CONCURRENCY` and its [2, 16] clamp.

## Obligations

- **O1 — Clone-by-value scope isolation across the barrier.**
  - *Claim:* a closure that mutates a captured variable leaves the parent (orchestrator) scope and all sibling closures unchanged after the barrier; each worker observes only its own by-value scope snapshot captured at submission.
  - *Evidence to collect:* read the worker-submission and scope-capture path in `core/src/sandbox/` and confirm each worker evaluates its closure on its own cloned engine and a by-value cloned scope snapshot taken at submission time (not a shared reference). Run the state-isolation property test (Step/DoD-required) that submits closures mutating a captured variable and asserts, after the barrier, that the orchestrator scope and every sibling closure's view are unchanged.
  - *Checks:* resolution — confirm the snapshot is captured at submission and is by value, so a worker mutation cannot reach the parent scope or another worker; confirm results are combined into the orchestrator scope only after the barrier.
  - *Status:* ☐ unverified

- **O2 — At most `DEFAULT_CONCURRENCY` closures run at once; permits release on success and failure.**
  - *Claim:* the permit pool is sized to `DEFAULT_CONCURRENCY`; a worker acquires a permit before evaluating and releases it when the closure settles on both the success and the failure path; surplus closures wait for a free permit, so peak concurrency never exceeds the cap.
  - *Evidence to collect:* read the permit-pool acquire/release path in `core/src/sandbox/` and confirm the pool size resolves through the Task 02 `DEFAULT_CONCURRENCY` named constant (not an inline literal). Run the permit-cap property test (Step/DoD-required) that submits more closures than permits and asserts observed peak in-flight count is ≤ `DEFAULT_CONCURRENCY`. Run the release-on-failure test asserting a closure that errors still frees its permit so a waiting closure proceeds.
  - *Checks:* resolution — confirm release happens on settle for both outcomes (success and failure/budget-trip), so a failing closure cannot strand a permit; confirm the cap value is the clamped `DEFAULT_CONCURRENCY` from Task 02, not a competing literal.
  - *Status:* ☐ unverified

- **O3 — Cancellation preserves returned results, parks-then-cancels a worker, and halts the orchestrator at a checkpoint.**
  - *Claim:* a cancellation signal aborts in-flight agents while preserving results that already returned, unblocks a parked worker into a cancelled state, and halts the orchestrator at its next checkpoint (never mid-operation).
  - *Evidence to collect:* read the cancellation wiring and the blocking `agent()` bridge in `core/src/sandbox/` and confirm: the bridge parks a worker for the call duration while holding no lock the host needs; cancellation trips the progress callback; a parked worker is unblocked into a cancelled state; already-returned agent results are retained. Run the cancellation test (Step/DoD-required) that returns one agent result, then cancels with a worker parked on an `agent()` call, and assert the already-returned result is preserved, the parked worker resumes in a cancelled state, and the orchestrator stops at its next checkpoint rather than mid-operation.
  - *Checks:* resolution — confirm the orchestrator stop point is a progress-callback checkpoint boundary (Task 07 cooperative-checkpoint behaviour), not a preemptive mid-statement abort; confirm the parked worker holds no host-needed lock while blocked.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the worker-pool module meets the repo baseline — clean stable-Rust build with zero warnings, formatting and lint clean, no unsafe, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in force for the crate. Grep the new `core/src/sandbox/` worker-pool and permit-pool library paths for `unwrap(`/`expect(`/`panic!`/`unreachable!` and confirm none on non-test paths. Confirm the pool-size bound references the Task 02 `DEFAULT_CONCURRENCY` named constant rather than an inline literal, and that public pool/limiter functions assert their pre/postconditions over both within-cap and over-cap (positive and negative) inputs.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the isolation, permit-cap, and cancellation tests and observes each property (Reviewable).**
  - *Claim:* a reviewer can run the state-isolation and permit-cap property tests and the cancellation test and observe scope isolation across the barrier, the `DEFAULT_CONCURRENCY` cap, and results preserved on cancel.
  - *Evidence to collect:* run the state-isolation property test, the permit-cap property test, and the cancellation test (via `cargo test` or the named test harness) and observe: the parent and sibling scopes unchanged after a mutating closure; observed peak concurrency ≤ `DEFAULT_CONCURRENCY` with surplus closures waiting; and an already-returned agent result still present after cancellation with the parked worker resumed in a cancelled state.
  - *Status:* ☐ unverified

## Regression check

- **Task 07 (execution engine, hardening, and limits).** Trace that a cloned worker engine carries the identical hard limits (max operations, nesting depth, string/array/map caps) and the identical §02 registered surface as the orchestrator engine, and that the progress callback remains the sole cooperative checkpoint stopping at a boundary (not mid-operation) when the pool is in use. Outcome: ☐ (PRESERVED / REGRESSION).
- **Task 02 (named constants and concurrency clamp).** Trace that the permit-pool size resolves through the `DEFAULT_CONCURRENCY` named constant clamped to [2, 16], with no competing literal introduced by the pool. Outcome: ☐ (PRESERVED / REGRESSION).

## Residue

- The `agent()` runtime semantics consumed by the bridge (host-port spawn, abort, stall handling, structured return) are owned by Tasks 13–15; this task wires only the parking/limiter bridge and the cancellation handoff.
- `parallel` / `pipeline` primitive surface and result-combination semantics at the script level are owned by Task 16; O1 here covers the underlying clone-and-barrier mechanism, not the primitive's user-facing shape.
- Wall-time-bound enforcement at the checkpoint is owned by Task 07; this task relies on that checkpoint for the orchestrator halt but does not redefine the wall-time ceiling.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
