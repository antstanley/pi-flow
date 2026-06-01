# Task 14 — Agent runner: live spawn, watchdog, and isolation

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/14-agent_runner_spawn.md](certificates/14-agent_runner_spawn.md)

**Implements:** [05-agent-runner.md](../../pi-flow/specs/05-agent-runner.md) §lifecycle steps 7–9 (SubagentRequest + spawn, fixed directive, structured-return nudge, stall/throttle watchdog), §isolation dispatch, §AgentResult assembly
**Depends on:** 04, 09, 11, 13
**Produces:** a live `agent()` spawn against the fake spawner — `SubagentRequest` construction, the fixed directive, the structured-return nudge loop, the stall/throttle/respawn watchdog, isolation dispatch, and `AgentResult` assembly + `Completed` journaling.
**Pointers:** `core/src/runner/`.

## Steps

- [ ] Build `SubagentRequest` (prompt, `system_directive`, `resolved_tools`, model, `schema_tool?`, `context_mode`, isolation, `run_id`, `agent_index`) and spawn via `SubagentSpawner`, parking the worker until the outcome; observe turn governance (`DEFAULT_MAX_TURNS`, `GRACE_TURNS`).
- [ ] Compose the fixed `system_directive` (definition body plus the final-text-is-the-return / single-structured-call contract).
- [ ] Implement the structured-return nudge loop (synthesize `schema_tool`, require one validated call, nudge up to `MAX_STRUCTURED_RETURN_NUDGES`, error on exhaustion; record `structured_attempts`/`last_structured_input`).
- [ ] Implement the stall watchdog (no progress within `stall_timeout_ms` cancels and respawns the same request up to `MAX_STALL_RESPAWNS`, each respawn keeping the same `StepKey` and journaled) and the throttle heuristic (single `THROTTLE_BACKOFF` retry on the full conjunction, consuming no respawn).
- [ ] Implement isolation-mode dispatch via `WorkspaceIsolator` (None = shared; Workspace = create-before-spawn, cleanup on every settle path; auto-detect backend; absent isolator + Workspace request errors).
- [ ] Assemble `AgentResult` and write the `Completed` journal entry keyed by `StepKey` on settle; a skipped agent yields unit.

## Definition of done

- [ ] A missing structured return nudges up to `MAX_STRUCTURED_RETURN_NUDGES` then errors; `structured_attempts` counts the nudges; a valid single call returns the validated value.
- [ ] A stalled attempt respawns up to `MAX_STALL_RESPAWNS` keeping the same `StepKey`; the throttle heuristic fires only on the full conjunction, retries once after `THROTTLE_BACKOFF`, and consumes no respawn; the watchdog reads no clock from the script side.
- [ ] `IsolationMode::Workspace` creates before spawn and cleans up on every settle path (success/error/stall/cancel); an absent `WorkspaceIsolator` with a Workspace request errors; `AgentResult` fields are populated and a `Completed` entry is journaled on settle.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer drives the fake `SubagentSpawner` and `WorkspaceIsolator` through missing-structured-return, stall, throttle, and isolation cases and sees the nudge/respawn/backoff/cleanup behaviour and the journaled `Completed` entry.
