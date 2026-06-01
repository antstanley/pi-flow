# Task 04 — Host Port traits and deterministic fakes

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/04-host_port_traits.md](certificates/04-host_port_traits.md)

**Implements:** [08-host-port.md](../../pi-flow/specs/08-host-port.md) (the ten traits + invariants); [12-development.md](../../pi-flow/specs/12-development.md) §Host Port fault-injecting fakes; [architecture-principles.md](../../specs/architecture-principles.md) §2 (ports boundary)
**Depends on:** 01, 03
**Produces:** the ten Host Port traits compile object-safe and `Send + Sync`; a deterministic, fault-injecting fake exists for each, usable as `Arc<dyn Trait>`.
**Pointers:** `core/src/host/`.

## Steps

- [ ] Define the ten traits with verbatim signatures: `SubagentSpawner` (async), `Settings`, `PermissionGate` (+ `PermissionDecision` Deny/Ask/Allow), `SessionStore`, `TokenMeter`, `Telemetry`, `WorkspaceIsolator` (async, held as `Option`), `WorkflowRegistry`, `Clock`.
- [ ] Define the supporting types not owned by task 03 (`LimitKey`, `WorkspaceHandle`, `WorkflowSource`, `RegistryError`).
- [ ] Assert object-safety and `Send + Sync` via `Arc<dyn Trait>`/`&dyn Trait` and a compile-time `_assert_send_sync` helper; confirm no port is reachable from the script sandbox.
- [ ] Build a deterministic fake for each trait: `FakeClock` (injectable time), `FakeSubagentSpawner` (scripted outcomes incl. cancelled and missing-structured-return), `FakeTokenMeter` (controllable total/spent), `FakeSessionStore` (stable RunIds + deterministic paths), `FakePermissionGate` (name-keyed rules), `FakeWorkspaceIsolator` (create/cleanup pairing), `FakeWorkflowRegistry`, recording `FakeTelemetry`, `FakeSettings` snapshot.
- [ ] Add fault-injection variants (failed spawn → failed outcome value; transport failure surfacing as a value, not a panic).
- [ ] Wire the `Settings`-override resolution for the overridable constants from task 02.

## Definition of done

- [ ] All ten traits compile object-safe and `Send + Sync` (verified by `Arc<dyn Trait>` construction and a `_assert_send_sync` helper); no port is reachable from the script sandbox.
- [ ] A deterministic fake implements each trait, and a smoke test wires the full fake set and runs a trivial flow.
- [ ] Fault-injection variants surface a typed error / recorded failure (failed spawn → failed `SubagentOutcome`) with no panic.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer constructs the full fake set as `Arc<dyn Trait>`, runs the smoke test, and confirms a forced spawn failure resolves as a failed outcome value rather than a panic.
