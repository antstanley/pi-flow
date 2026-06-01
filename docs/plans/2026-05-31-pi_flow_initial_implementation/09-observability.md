# Task 09 — Progress and telemetry event models

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/09-observability.md](certificates/09-observability.md)

**Implements:** [10-observability.md](../../pi-flow/specs/10-observability.md) (`ProgressEvent`, `TelemetryEvent`, the ring buffer, truncation, emission)
**Depends on:** 02, 03, 04
**Produces:** `ProgressEvent`/`TelemetryEvent` validate against the schema; the bounded ring buffer evicts oldest-first; telemetry emission is fire-and-forget; cap/budget/recursion telemetry fires once per ceiling.
**Pointers:** `core/src/observe/`.

## Steps

- [ ] Define the `ProgressEvent` enum (`PhaseStarted`, `AgentStateChanged` with the five states, `LogLine`) carrying only plain owned values.
- [ ] Define the `TelemetryEvent` `workflow.*` and `subagent.*` variants with their exact payloads, each carrying `run_id`, every closed-enum field rejecting unlisted literals.
- [ ] Implement the bounded progress ring buffer capped at `LOG_BUFFER_CAP`, oldest-evicted-first, non-blocking; expose the retained tail as `logs`/`progress_snapshot`.
- [ ] Implement character-count truncation of `preview`/`label` to `PREVIEW_CHARS` with an ellipsis marker at emission.
- [ ] Implement fire-and-forget emission to the `Telemetry` port that never blocks/fails a run; add the one-event-per-occurrence guard for cap/budget/recursion.
- [ ] Wire the Agent surface to reuse the same five-state `AgentStateChanged` row (no new variant).

## Definition of done

- [ ] `ProgressEvent` and `TelemetryEvent` serialized forms validate against `canonical-types.schema.json`; every closed-enum field rejects unlisted literals.
- [ ] After pushing more than `LOG_BUFFER_CAP` events the buffer holds exactly `LOG_BUFFER_CAP` most-recent entries and never blocks; `preview`/`label` truncate by character at `PREVIEW_CHARS` with an ellipsis.
- [ ] A slow/absent/erroring `Telemetry` fake never blocks or fails the run; no `TelemetryEvent` is ever written as a `JournalEntry`; cap/budget/recursion telemetry fires exactly once per ceiling.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the schema-conformance, ring-buffer, truncation, and fire-and-forget fault-injection tests and sees each pass.
