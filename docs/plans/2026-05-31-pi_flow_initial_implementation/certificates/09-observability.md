# Done Certificate — Task 09: Progress and telemetry event models

**Task:** [09-observability.md](../09-observability.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 09. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 09) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** `ProgressEvent`/`TelemetryEvent` validate against the schema; the bounded ring buffer evicts oldest-first; telemetry emission is fire-and-forget; cap/budget/recursion telemetry fires once per ceiling.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** The prior surface this task extends must not regress: task 02's `LOG_BUFFER_CAP` and `PREVIEW_CHARS` remain the single named source for the buffer cap and the preview/label truncation bound (no competing inline literal); task 03's canonical types continue to serde-round-trip and validate against `canonical-types.schema.json`, the `RunStatus`/`JournalEntry` shapes are untouched, and no `TelemetryEvent` is ever written as a `JournalEntry`; task 04's `Telemetry` port trait keeps its verbatim signature and is consumed as `Arc<dyn Telemetry>` with errors-are-values across the boundary.

## Obligations

- **O1 — `ProgressEvent` and `TelemetryEvent` serialized forms validate against `canonical-types.schema.json`; every closed-enum field rejects unlisted literals.**
  - *Claim:* `ProgressEvent` (variants `PhaseStarted`, `AgentStateChanged`, `LogLine`) and `TelemetryEvent` (the nine `workflow.*` and five `subagent.*` variants from spec page 10) are defined under `core/src/observe/` as serde types carrying only plain owned values, each `TelemetryEvent` payload carries `run_id`, their serialized forms validate against the matching `$def` in `canonical-types.schema.json`, and every closed-enum field (`phase_kind` Planned/AdHoc, `state` Queued/Running/Done/Cached/Error, `source` inline/name/path, `status` Completed/Failed/Cancelled, `reason` enums, `scope` enums, `context_mode`, `isolation`, `action`, `decision`) rejects an unlisted literal at deserialization.
  - *Evidence to collect:* read `core/src/observe/` and confirm `ProgressEvent` has exactly the three variants with the fields from spec page 10 (PhaseStarted: `index`, `title`, `phase_kind`; AgentStateChanged: `index`, `label`, `phase`, `state`, optional `tokens`/`tool_calls`/`duration_ms`/`preview`; LogLine: `message`) and that `TelemetryEvent` enumerates the nine `workflow.*` and five `subagent.*` variants each carrying `run_id` and their listed payloads. Run `cargo test` and confirm the named schema-conformance test serializes each variant, validates it against its `$def` in `canonical-types.schema.json`, and asserts that an unlisted literal in each closed-enum field fails to deserialize.
  - *Checks:* resolution — confirm the schema-conformance test loads the same `canonical-types.schema.json` sidecar that task 03 validates against (the `$def`s for `ProgressEvent`/`TelemetryEvent`), not a private copy. Confirm each variant's `run_id` field resolves to task 03's `RunId` newtype.
  - *Status:* ☐ unverified

- **O2 — After pushing more than `LOG_BUFFER_CAP` events the buffer holds exactly `LOG_BUFFER_CAP` most-recent entries and never blocks; `preview`/`label` truncate by character at `PREVIEW_CHARS` with an ellipsis.**
  - *Claim:* the progress ring buffer in `core/src/observe/` is capped at `LOG_BUFFER_CAP` and drops oldest-first non-blockingly, exposing the retained tail as `logs`/`progress_snapshot`; and `preview` and prompt-derived `label` are truncated by character count at `PREVIEW_CHARS` with a trailing ellipsis marker before they enter an event.
  - *Evidence to collect:* read the ring-buffer implementation under `core/src/observe/` and confirm the cap binds to task 02's `LOG_BUFFER_CAP` constant by name and the truncation binds to `PREVIEW_CHARS` by name (no inline literal). Run `cargo test` and confirm the named ring-buffer test pushes more than `LOG_BUFFER_CAP` events and asserts the buffer then holds exactly `LOG_BUFFER_CAP` entries, those entries are the most-recent ones (oldest evicted), and the push path returns without blocking. Run the named truncation test and confirm a `preview`/`label` longer than `PREVIEW_CHARS` is cut to `PREVIEW_CHARS` characters by character count with a trailing ellipsis marker, and a value at or under the bound is left intact.
  - *Checks:* resolution — confirm the buffer cap and the truncation length resolve to task 02's `LOG_BUFFER_CAP` and `PREVIEW_CHARS` named constants, not local literals. Confirm truncation counts characters, not bytes (a multi-byte input does not split a code point).
  - *Status:* ☐ unverified

- **O3 — A slow/absent/erroring `Telemetry` fake never blocks or fails the run; no `TelemetryEvent` is ever written as a `JournalEntry`; cap/budget/recursion telemetry fires exactly once per ceiling.**
  - *Claim:* emission to the `Telemetry` port is fire-and-forget — a slow, absent, or erroring `Telemetry` fake neither blocks nor fails the run; no `TelemetryEvent` is ever persisted as a `JournalEntry`; and the one-event-per-occurrence guard fires `workflow.agent_cap_exceeded`, `workflow.budget_cap_exceeded`, and `subagent.recursion_depth_exceeded` exactly once per ceiling trip, not once per subsequent blocked attempt.
  - *Evidence to collect:* read the emission path under `core/src/observe/` and confirm it pushes to the `Telemetry` port (task 04's trait, held as `Arc<dyn Telemetry>`) and that a sink error or delay is swallowed as a value with no `unwrap`/`expect`/`panic` and no `?` that propagates failure into the run. Run `cargo test` and confirm the named fault-injection test wires a slow/absent/erroring `FakeTelemetry` and asserts the run completes normally (not blocked, not failed). Confirm the once-per-ceiling guard test trips a cap/budget/recursion ceiling, makes repeated blocked attempts, and asserts exactly one corresponding `TelemetryEvent` was recorded. Confirm by inspection (or a guard test) that no `TelemetryEvent` is ever constructed into or written as a `JournalEntry` (task 03's journal type).
  - *Checks:* resolution — trace a forced sink failure through the emission function and confirm the returned control flow is unaffected (the failure is a recorded/dropped value, not an error returned to the caller). Confirm the once-per-occurrence guard keys on the logical ceiling occurrence, so a second blocked attempt at the same ceiling emits no second event.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the task satisfies the repo baseline: clean stable-Rust build with zero warnings; `#![forbid(unsafe_code)]` holds; typed errors with no `unwrap`/`expect`/`panic` on library paths; every new bound is a named constant (the buffer cap and truncation length resolve to task 02's `LOG_BUFFER_CAP`/`PREVIEW_CHARS`, no inline literal); public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` holds for the crate (the module introduces no `unsafe`). Grep `core/src/observe/` for any `unwrap`/`expect`/`panic!` on non-test library paths (expect none, including on the telemetry emission path). Confirm the ring-buffer cap and the truncation length are named constants from task 02, with no competing inline literal for either bound, per the plan baseline.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the schema-conformance, ring-buffer, truncation, and fire-and-forget fault-injection tests and sees each pass (Reviewable).**
  - *Claim:* a reviewer can run the four named test groups for this task and observe each pass: schema-conformance for `ProgressEvent`/`TelemetryEvent`, the ring-buffer eviction test, the `preview`/`label` truncation test, and the fire-and-forget fault-injection test against a slow/absent/erroring `Telemetry` fake.
  - *Evidence to collect:* run `cargo test` for this task's observe-module tests and observe the schema-conformance test, the ring-buffer test, the truncation test, and the fault-injection test all pass; confirm the fault-injection test exercises a slow/absent/erroring `FakeTelemetry` and the run still completes without blocking or failing.
  - *Status:* ☐ unverified

## Regression check

- **Task 02 (named constants).** Trace: the ring-buffer cap binds to `LOG_BUFFER_CAP` and the preview/label truncation binds to `PREVIEW_CHARS` by name; introducing this module adds no competing inline literal for either bound and does not change the constant values. ☐ (PRESERVED / REGRESSION)
- **Task 03 (canonical domain types).** Trace: `ProgressEvent`/`TelemetryEvent` validate against the same `canonical-types.schema.json` task 03 uses, `RunId` and the other canonical entities still serde-round-trip and validate, and no `TelemetryEvent` is constructed into or written as a `JournalEntry`. ☐ (PRESERVED / REGRESSION)
- **Task 04 (Host Port traits and fakes).** Trace: the `Telemetry` port keeps its verbatim trait signature and is consumed as `Arc<dyn Telemetry>`; the `FakeTelemetry` recording fake and its fault-injection variant still surface a slow/absent/erroring sink as a value, with no panic crossing the boundary. ☐ (PRESERVED / REGRESSION)

## Residue

- The actual emission points (run launch/completion, phase settle, cap/budget trips, journal respawn, subagent spawn/complete/fail, control-surface save/keyword/approval) are owned by later tasks (05/06/07/09-control/13); this task fixes the event shapes, the buffer, the truncation, and the once-per-occurrence guard, not the wiring at each trigger.
- The Bridge hop that delivers `TelemetryEvent` to Pi's event bus through the TypeScript shell (task 22) is out of scope; this task only proves the core-side push is fire-and-forget against the fake.
- Step 6 wires the Agent surface to reuse the same five-state `AgentStateChanged` row; the full direct-delegation path is exercised in the agent/subagent tasks, so here it is confirmed only as "no new progress variant is minted."
- The 85% line-and-branch core-coverage floor is a task 25 gate, not asserted here.
- Open questions from spec page 10 (attempt counter on `AgentStateChanged`, per-turn telemetry, a `workflow.cancelled` event, a dropped-entry count) are out of scope at authoring.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
