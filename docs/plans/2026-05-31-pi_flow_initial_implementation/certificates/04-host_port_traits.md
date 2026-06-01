# Done Certificate — Task 04: Host Port traits and deterministic fakes

**Task:** [04-host_port_traits.md](../04-host_port_traits.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 04. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 04) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The ten Host Port traits compile object-safe and `Send + Sync`, and a deterministic, fault-injecting fake exists for each, usable as `Arc<dyn Trait>`.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** The prior surface this task extends must not regress: task 01's layering guard and public-surface test (only `host` and `control` are `pub`; no inner module references a concrete adapter) still pass; task 03's canonical types (`SubagentRequest`, `SubagentOutcome`, `RunId`, `Timestamp`, `TelemetryEvent`, `ApprovalRequest`, `WorkflowSource`-adjacent shapes) continue to serde-round-trip and validate against `canonical-types.schema.json`; task 02's named constants remain the single source of every bound when `Settings::limit_override` resolution is wired.

## Obligations

- **O1 — All ten traits compile object-safe and `Send + Sync`; no port is reachable from the script sandbox.**
  - *Claim:* the ten traits (`SubagentSpawner`, `Settings`, `PermissionGate` with `PermissionDecision` Deny/Ask/Allow, `SessionStore`, `TokenMeter`, `Telemetry`, `WorkspaceIsolator`, `WorkflowRegistry`, `Clock`) are defined under `core/src/host/` with the verbatim signatures from spec page 08, are object-safe (constructible as `Arc<dyn Trait>`/`&dyn Trait`), are `Send + Sync`, and none is registered into the script engine surface.
  - *Evidence to collect:* read `core/src/host/` and confirm each of the ten traits exists with the signature from [08-host-port.md](../../../pi-flow/specs/08-host-port.md) (SubagentSpawner and WorkspaceIsolator async; the rest synchronous; PermissionDecision is a three-variant enum; the supporting types LimitKey, WorkspaceHandle, WorkflowSource, RegistryError are present). Confirm a compile-time `_assert_send_sync` helper exercises each trait object, and that an `Arc<dyn Trait>` / `&dyn Trait` is constructed for each. Run `cargo test` and confirm the object-safety/Send+Sync assertion test compiles and passes. Confirm via task 01's public-surface and layering tests that no port type is reachable from the sandbox/script module.
  - *Checks:* resolution — confirm the `_assert_send_sync` helper binds each of the ten traits, not a subset. Regression — the layering guard from task 01 must still report `host` as a leaf with no inner module depending on a concrete adapter.
  - *Status:* ☐ unverified

- **O2 — A deterministic fake implements each trait, and a smoke test wires the full fake set and runs a trivial flow.**
  - *Claim:* `FakeClock`, `FakeSubagentSpawner`, `FakeTokenMeter`, `FakeSessionStore`, `FakePermissionGate`, `FakeWorkspaceIsolator`, `FakeWorkflowRegistry`, `FakeTelemetry`, and `FakeSettings` each implement their trait deterministically (injectable time, scripted outcomes, controllable total/spent, stable RunIds with deterministic paths, name-keyed rules, create/cleanup pairing, recorded events, settings snapshot), and a smoke test constructs all of them and drives a trivial flow.
  - *Evidence to collect:* read the fakes under `core/src/host/` and confirm one fake per trait with the determinism property named in step 4 of the task (e.g. `FakeClock` returns injected time, `FakeSessionStore` mints stable RunIds and deterministic paths). Run `cargo test` and confirm the named smoke test that wires the full fake set as `Arc<dyn Trait>` and runs a trivial flow compiles and passes.
  - *Checks:* resolution — confirm the smoke test holds each fake behind its trait object (`Arc<dyn Trait>`), not the concrete fake type, so it proves object-safe substitutability.
  - *Status:* ☐ unverified

- **O3 — Fault-injection variants surface a typed error / recorded failure with no panic.**
  - *Claim:* the fakes expose fault-injection variants — a failed spawn resolves to a failed `SubagentOutcome` value (not a panic), and a transport-style failure surfaces as a value rather than a panic — consistent with spec page 08's "errors are values across the boundary" invariant; `SubagentSpawner` also produces cancelled and missing-structured-return outcomes.
  - *Evidence to collect:* read the fault-injection variants in `core/src/host/` (failed-spawn, transport-failure, cancelled, missing-structured-return scripting on `FakeSubagentSpawner`). Run `cargo test` and confirm the named fault-injection test asserts a forced spawn failure yields a failed `SubagentOutcome` value and that the test process does not panic/abort. Confirm no `unwrap`/`expect`/`panic` lies on the failure path of any fake.
  - *Checks:* resolution — trace the forced-failure input through `FakeSubagentSpawner::spawn` and confirm the returned value is a failed `SubagentOutcome` (a value), with no `panic!`, `unwrap`, or `expect` on that path.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the task satisfies the repo baseline: clean stable-Rust build with zero warnings; `#![forbid(unsafe_code)]` holds; typed errors with no `unwrap`/`expect`/`panic` on library paths; every new bound is a named constant (the `Settings`-override resolution reads task 02 constants by name, no inline literals); public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Grep `core/src/host/` for `#![forbid(unsafe_code)]` on the module and for any `unwrap`/`expect`/`panic!` on non-test library paths (expect none). Confirm the `Settings::limit_override` resolution path falls back to task 02's named constants (no competing inline literal), per task 04 step 6.
  - *Status:* ☐ unverified

- **O5 — A reviewer constructs the full fake set as `Arc<dyn Trait>`, runs the smoke test, and confirms a forced spawn failure resolves as a failed outcome value rather than a panic (Reviewable).**
  - *Claim:* a reviewer can construct all ten ports as `Arc<dyn Trait>`, run the smoke test, and observe that a forced spawn failure resolves to a failed `SubagentOutcome` value with no panic.
  - *Evidence to collect:* construct the full fake set as `Arc<dyn Trait>` in the smoke test, run `cargo test` for the smoke test and the fault-injection test, and observe the smoke flow completing and the forced spawn failure resolving as a failed outcome value (test passes, process does not panic).
  - *Status:* ☐ unverified

## Regression check

- **Task 01 (crate skeleton, layering + public-surface guards).** Trace: after adding `core/src/host/`, the layering test still passes and the public-surface test still reports only `host` and `control` as `pub`, with no inner module depending on a concrete adapter and no port reachable from the sandbox. ☐ (PRESERVED / REGRESSION)
- **Task 03 (canonical domain types).** Trace: the entities the ports carry across the boundary (`SubagentRequest`, `SubagentOutcome`, `RunId`, `Timestamp`, `TelemetryEvent`, `ApprovalRequest`) still serde-round-trip and validate against `canonical-types.schema.json` after the traits reference them. ☐ (PRESERVED / REGRESSION)
- **Task 02 (named constants).** Trace: wiring `Settings::limit_override` resolution does not introduce a competing inline literal for any bound; each overridable constant still falls back to its task 02 named default. ☐ (PRESERVED / REGRESSION)

## Residue

- `WorkspaceIsolator` is held as `Option<Arc<dyn WorkspaceIsolator>>`; the resolution-time error for an absent port or unsupported `IsolationBackend` is consumed by the runner (tasks 13/14), not exercised here beyond create/cleanup pairing.
- The actual Bridge transport (task 22) is out of scope; this task only proves the fakes surface transport-style failure as a value, not the real JSON-RPC mapping.
- The 85% core-coverage floor is a task 25 gate, not asserted here.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
