# Task 08 — Bounded worker pool, permit limiter, and cancellation

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/08-worker_pool.md](certificates/08-worker_pool.md)

**Implements:** [03-execution-engine.md](../../pi-flow/specs/03-execution-engine.md) §bounded worker pool, §permit pool, §blocking `agent()` bridge, §cooperative cancellation; [architecture-principles.md](../../specs/architecture-principles.md) §7 (concurrency principles)
**Depends on:** 02, 07
**Produces:** a parallel barrier of pure closures runs on cloned engines + cloned scope snapshots under the permit cap; cancellation aborts in-flight work cooperatively while preserving returned results.
**Pointers:** `core/src/sandbox/` (worker pool, permit pool).

## Steps

- [ ] Implement the orchestrator thread owning one engine instance and one scope.
- [ ] Implement the bounded worker pool: each worker evaluates a closure on its own cloned engine and a by-value cloned scope snapshot captured at submission.
- [ ] Implement the permit pool sized to `DEFAULT_CONCURRENCY`: acquire before evaluating, release on settle (success and failure), surplus closures wait.
- [ ] Implement the blocking `agent()` bridge that parks a worker for the call duration holding no lock the host needs, with effective concurrency `min(pool size, in-flight agents)`.
- [ ] Wire cooperative cancellation: abort in-flight agents, trip the progress callback, unblock parked workers into a cancelled state, preserve already-returned results.

## Definition of done

- [ ] A closure mutating a captured variable leaves the parent scope and siblings unchanged after the barrier (clone-by-value).
- [ ] At most `DEFAULT_CONCURRENCY` closures run at once; permits release on both success and failure paths.
- [ ] Cancellation preserves already-returned agent results, unblocks a parked worker into a cancelled state, and halts the orchestrator at its next checkpoint (never mid-operation).
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the state-isolation and permit-cap property tests and a cancellation test, observing isolation, the cap, and preserved-on-cancel results.
