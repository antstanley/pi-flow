# Done Certificate — Task 17: Run driver and RunOutcome assembly

**Task:** [17-run_driver.md](../17-run_driver.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 17. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 17) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The driver assembles the sandbox, binds ports + budget + cancellation, loads the journal, runs the orchestrator thread, and returns a `RunOutcome`; a full script runs end to end against fakes.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 17 builds a new module `core/src/driver/` that orchestrates prior tasks and must not regress them. From Task 07 (`core/src/sandbox/`, `core/src/script/`): the once-configured engine surface still equals exactly the §02 script surface (no clock/RNG/filesystem/network), the body still compiles once to a cached AST reused on replay, and the progress callback still checkpoints cooperatively (never mid-operation). From Task 08 (`core/src/sandbox/` worker pool, permit pool): the orchestrator thread owns one engine and one scope, concurrency stays bounded at `DEFAULT_CONCURRENCY`, and cancellation preserves already-returned results while unblocking parked workers. From Task 11 (`core/src/journal/`): the loaded completed map keyed by `StepKey` and the divergence rule still replay a cached prefix and diverge at the first changed call. From Task 16 (`core/src/primitives/`): `parallel`/`pipeline` per-slot/per-item outcomes (value/unit/error/over-budget) and state isolation still hold.

## Obligations

- **O1 — On success the `RunOutcome` carries the single return value; on error/cancellation it carries no result with the right status; `agent_count` equals the number of `agent()` calls; `logs` are capped at `LOG_BUFFER_CAP`; `duration_ms` is host-clock stamped and unreachable from the sandbox.**
  - *Claim:* a successful run returns a `RunOutcome` whose `result` holds the script's single return value; an erroring or cancelled run returns the same shape with no `result` and the relevant error/cancelled status; `agent_count` equals the count of `agent()` calls that ran; `logs` are bounded by `LOG_BUFFER_CAP`; and `duration_ms` is stamped from the host `Clock` (Task 04) on the driver, never read from inside the sandbox.
  - *Evidence to collect:* read the `RunOutcome` assembly in `core/src/driver/` and confirm the field set (`result`, `agent_count`, `logs`, `failures`, `duration_ms`) matches the §`RunOutcome` shape in [03-execution-engine.md](../../../pi-flow/specs/03-execution-engine.md); confirm the success branch carries `result` and the error/cancellation branches carry no `result` with the matching status; confirm `agent_count` is sourced from the actual `agent()` call count, `logs` are truncated to the named `LOG_BUFFER_CAP` constant, and `duration_ms` is computed from the injected `Clock`. Run the driver unit tests in `core/src/driver/` and expect: a success case where `result` is present and equals the script return; an error case and a cancellation case where `result` is absent and the status is the error/cancelled status; an `agent_count`-equals-`agent()`-calls case; a `logs`-capped-at-`LOG_BUFFER_CAP` case; and the absence of any sandbox-reachable path to `duration_ms` (the script surface from Task 07 exposes no clock).
  - *Checks:* resolution — confirm `duration_ms` is stamped from the Task 04 `Clock` port on the driver and not from any symbol registered in the Task 07 sandbox surface; confirm `LOG_BUFFER_CAP` resolves to the Task 02 named constant with no competing inline literal. Trace one cancellation: confirm already-returned agent results stay counted in `agent_count` and that the outcome carries no `result`.
  - *Status:* ☐ unverified

- **O2 — A full multi-primitive script runs end to end against the fakes, producing the expected `RunOutcome`, progress stream, and journal.**
  - *Claim:* a single script exercising `phase`, `log`, `agent`, `parallel`, and `pipeline` runs to completion on the orchestrator thread against the fake host ports and produces the expected `RunOutcome`, the expected progress event stream, and the expected on-disk journal.
  - *Evidence to collect:* read the integration test added under `core/src/driver/` (the full-script test named in the task's Steps, line 16) and confirm it drives a script combining `phase`/`log`/`agent`/`parallel`/`pipeline` through the driver against the fake `Clock`/`SessionStore`/`SubagentRunner`/`Telemetry` ports. Run that integration test and expect: the `RunOutcome` matches the expected `result`/`agent_count`/`failures`; the progress stream emitted to the fake `Telemetry` matches the expected sequence; and the journal written to the fake `SessionStore` matches the expected `StepKey`-keyed entries.
  - *Checks:* resolution — confirm the driver reaches the worker pool (Task 08) for `parallel`/`pipeline` closures and the journal (Task 11) for `agent()` lookups through the documented seams, not through a private clone of either. Trace the progress stream: confirm `log`/`phase`/agent-state events are emitted fire-and-forget so a slow fake `Telemetry` does not block the run.
  - *Status:* ☐ unverified

- **O3 — A fresh run and a resume of the same script + args reproduce the same `StepKey` sequence and `RunOutcome.result` with zero new spawns on pure replay.**
  - *Claim:* running the same script with the same `args` fresh, then resuming it from the journal the fresh run wrote, reproduces the identical chained `StepKey` sequence and the identical `RunOutcome.result`, and the pure-replay resume spawns zero new agents (every `agent()` call is served from the cached completed map).
  - *Evidence to collect:* read the fresh-run-then-resume replay test under `core/src/driver/` and confirm it (a) runs the script fresh and records its `StepKey` sequence and `RunOutcome.result`, then (b) resumes the same script + args against the written journal and compares. Run that replay test and expect: the resumed `StepKey` sequence is byte-identical to the fresh sequence; `RunOutcome.result` is identical; and the resume records zero new agent spawns (the fake `SubagentRunner` receives no spawn calls on the pure-replay path).
  - *Checks:* resolution — confirm the driver loads the journal into the `StepKey`-keyed completed map via Task 11 and threads the running previous key so the recomputed key sequence matches the journaled keys for the unchanged body (Task 05 chaining). Trace one resumed `agent()` call: confirm it returns the cached `AgentResult` with a `Cached` progress event and no spawn while `!diverged`.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the work meets the repo baseline — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* from the repo development guidelines, run and confirm each passes: `cargo test` (all pass), `cargo fmt --check` (clean), `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in effect for the `core/src/driver/` module. Read `core/src/driver/` to confirm no `unwrap`/`expect`/`panic` on library paths (including the journal-load, orchestrator-run, and `RunOutcome`-assembly paths), that every new bound (e.g. `LOG_BUFFER_CAP`) is a Task 02 named constant rather than a literal, and that the public driver entry point asserts pre/postconditions over both positive and negative space (e.g. success carries `result` / error and cancellation carry none; `agent_count` equals the `agent()` call count; `logs` length ≤ `LOG_BUFFER_CAP`).
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the end-to-end driver integration test and the fresh-run-then-resume replay test and sees the `RunOutcome`, the journal, and byte-identical replay (Reviewable).**
  - *Claim:* a reviewer can run the end-to-end driver integration test and the fresh-run-then-resume replay test and observe the assembled `RunOutcome`, the written journal, and a byte-identical replay (same `StepKey` sequence, same `RunOutcome.result`, zero new spawns on pure replay).
  - *Evidence to collect:* run the end-to-end driver integration test and the fresh-run-then-resume replay test for `core/src/driver/` (for example `cargo test` filtered to those test names) and observe the integration test producing the expected `RunOutcome`/progress stream/journal and the replay test reporting the byte-identical `StepKey` sequence, identical `RunOutcome.result`, and zero new spawns.
  - *Status:* ☐ unverified

## Regression check

- **Task 07 (execution engine + sandbox surface).** Trace: the driver assembles and runs the once-configured engine through the Task 07 factory — confirm the registered globals still equal exactly the §02 script surface (no clock/RNG/filesystem/network registered) so the script still cannot reach `duration_ms` or any wall-clock, the body still compiles once to a cached AST reused on replay, and the progress callback still checkpoints cooperatively rather than preempting mid-operation. ☐ (PRESERVED / REGRESSION)
- **Task 08 (worker pool + cancellation).** Trace: the driver runs the orchestrator thread that owns one engine and one scope and drives `parallel`/`pipeline` through the bounded pool — confirm concurrency stays capped at `DEFAULT_CONCURRENCY`, permits release on success and failure, and a driver-issued cancellation preserves already-returned agent results while unblocking parked workers and halting the orchestrator at its next checkpoint. ☐ (PRESERVED / REGRESSION)
- **Task 11 (journal + resume).** Trace: the driver loads the journal into the `StepKey`-keyed completed map and resumes via the Task 11 wiring — confirm the divergence rule still replays the cached prefix with zero spawns and diverges at the first changed call, `RunRecord` still writes once at terminal status with `created_at` from the host `Clock`, and resume still reuses the `RunId` and reopens the same run directory. ☐ (PRESERVED / REGRESSION)
- **Task 16 (parallel/pipeline primitives).** Trace: the full-script integration drives `parallel` and `pipeline` through the driver — confirm the per-slot/per-item outcome table still holds (value → value, error → unit-recorded-failure surfaced in `RunOutcome.failures`, over-budget → unit-dropped-slot) and state isolation still holds (mutations inside concurrent closures invisible to parent/siblings; only return values cross the barrier). ☐ (PRESERVED / REGRESSION)

## Residue

- The `RunRecord` snapshot and its on-disk layout are owned by Task 11; this task assembles the in-memory `RunOutcome` and exercises journal load/replay through the driver, but the write-once-at-terminal record contract is validated there, not here.
- The `workflow()` inline child run (one level deep, sharing budget and counters) lands in Task 18; this task proves the top-level driver against `phase`/`log`/`agent`/`parallel`/`pipeline` only.
- The `resume_run_id` I/O contract and the "cannot resume an in-flight run" gate live on the control surface (tasks 19/20); same-session fresh-then-resume replay is exercised here, but the in-flight gating failure is out of this task's DoD.
- Wall-time-bound enforcement and live agent nudge/stall/throttle/respawn behaviour are exercised against fakes only; real host timing and real subagent behaviour are out of scope at this task.
- None further noted at authoring.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
