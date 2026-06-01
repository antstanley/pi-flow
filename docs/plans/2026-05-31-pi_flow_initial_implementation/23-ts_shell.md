# Task 23 — TypeScript adapter shell and Pi SDK adapters

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/23-ts_shell.md](certificates/23-ts_shell.md)

**Implements:** [14-pi-integration-and-packaging.md](../../pi-flow/specs/14-pi-integration-and-packaging.md) §TypeScript shell, §SDK bindings, §surface registration; [08-host-port.md](../../pi-flow/specs/08-host-port.md) §adapter mapping; [13-subagents.md](../../pi-flow/specs/13-subagents.md) §shell spawner
**Depends on:** 12, 22
**Produces:** the shell spawns the core, negotiates the handshake, registers the two tools + command, and implements every Host Port adapter against a Pi SDK fake (`SubagentSpawner` over the agent-session, `WorkspaceIsolator` git/jj, the synchronous ports).
**Pointers:** `shell/src/`.

## Steps

- [ ] Implement `startCore` (select the per-target binary, spawn with a clean cwd + env subset, handshake `{v_max}` → `{v, capabilities}`, retain `BridgeTransport`; fatal on spawn error / missing binary / unsupported version).
- [ ] Implement the shell-side Bridge transport + dispatch (line-delimited JSON-RPC, `id` correlation, a transport failure → a failed outcome value not a crash) and the progress relay onto the Pi event bus.
- [ ] Implement the `SubagentSpawner` adapter over Pi's `createAgentSession` (resolved_tools at construction, Fork snapshot vs Fresh empty session, the fixed `system_directive`, token accounting feeding `TokenMeter`, exactly-once `schema_tool` reporting, cancellation always resolves).
- [ ] Implement the `WorkspaceIsolator` adapter (`supported_backends` in auto-detect order, create a sibling working copy per `(run_id, agent_index)`, exactly-once cleanup preserving-on-success / removing-untouched, unsupported/absent → a resolution-time error).
- [ ] Implement the synchronous-port snapshots (`Settings` stable per run, monotonic `TokenMeter`, `SessionStore` paths + `mint_run_id`, `PermissionGate` resolve/allow_always, `WorkflowRegistry` resolve/names, `Telemetry` fire-and-forget, `Clock`) and register the `RunWorkflow` tool/command + the `Agent` tool (disabled-on-activation-failure, not absent).

## Definition of done

- [ ] A spawn failure / missing binary / unsupported handshake surfaces a fatal activation error and does not enter steady state; on success `BridgeTransport` is held and progress frames reach the event bus.
- [ ] The `SubagentSpawner` adapter applies the allowlist at construction, branches a Fork snapshot vs a Fresh empty session, never panics (failures/cancellation resolve as `SubagentOutcome` values), and feeds token accounting to `Budget.spent()`; the `WorkspaceIsolator` adapter auto-detects the backend and preserves/cleans exactly once.
- [ ] All three Pi surfaces register (disabled, not absent, on activation failure) and a definition created via Agent is visible to a workflow's `agent({definition})` call and vice versa.
- [ ] Meets the repo definition of done — clean build with the project's lint/format/type gates, no unhandled rejection on any reachable path, errors surfaced as values across the Bridge, and the adapters covered by Pi-SDK-fake contract tests (see [plan.md](plan.md) baseline; the TypeScript shell follows the same defensive-coding and typed-error discipline as the Rust core).
- [ ] Reviewable: a reviewer runs the shell against a Pi SDK fake and confirms `startCore` + handshake, the `SubagentSpawner` Fork/Fresh + allowlist behaviour, the `WorkspaceIsolator` preserve/clean, and the three registered surfaces.
