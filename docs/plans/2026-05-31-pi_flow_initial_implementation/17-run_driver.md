# Task 17 — Run driver and RunOutcome assembly

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/17-run_driver.md](certificates/17-run_driver.md)

**Implements:** [03-execution-engine.md](../../pi-flow/specs/03-execution-engine.md) §Run Driver lifecycle, §`RunOutcome`; [architecture-principles.md](../../specs/architecture-principles.md) §7–8 (one orchestrator per run, unattended execution)
**Depends on:** 07, 08, 11, 16
**Produces:** the driver assembles the sandbox, binds ports + budget + cancellation, loads the journal, runs the orchestrator thread, and returns a `RunOutcome`; a full script runs end to end against fakes.
**Pointers:** `core/src/driver/`.

## Steps

- [ ] Assemble the sandbox: build the configured engine, inject the primitives, bind the budget from `TokenMeter`, wire cancellation into the progress callback, and bind `args`.
- [ ] Load the journal into a `StepKey`-keyed map (empty for fresh runs) and own the `WorkflowRun`.
- [ ] Run the orchestrator thread to completion or cancellation; stamp `duration_ms` from the host `Clock` (never read by the script).
- [ ] Assemble the `RunOutcome` (`result`, `agent_count`, `logs` capped at `LOG_BUFFER_CAP`, `failures`, `duration_ms`); on error/cancellation carry no result with the relevant status.
- [ ] Add an integration test running a full script (`phase`/`log`/`agent`/`parallel`/`pipeline`) against the fake host ports.

## Definition of done

- [ ] On success the `RunOutcome` carries the single return value; on error/cancellation it carries no result with the right status; `agent_count` equals the number of `agent()` calls; `logs` are capped at `LOG_BUFFER_CAP`; `duration_ms` is host-clock stamped and unreachable from the sandbox.
- [ ] A full multi-primitive script runs end to end against the fakes, producing the expected `RunOutcome`, progress stream, and journal.
- [ ] A fresh run and a resume of the same script + args reproduce the same `StepKey` sequence and `RunOutcome.result` with zero new spawns on pure replay.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the end-to-end driver integration test and the fresh-run-then-resume replay test and sees the `RunOutcome`, the journal, and byte-identical replay.
