# Task 13 — Agent runner: resolution and replay path

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/13-agent_runner_resolution.md](certificates/13-agent_runner_resolution.md)

**Implements:** [05-agent-runner.md](../../pi-flow/specs/05-agent-runner.md) §lifecycle steps 1–6 (cancellation check, guards, option resolution, definition + allowlist, chained-StepKey journal lookup, permit acquire)
**Depends on:** 05, 08, 10, 11, 12
**Produces:** the runner's deterministic front half — cancellation check, cap+budget guards, 1-based index, definition resolution + allowlist, chained-StepKey journal lookup that replays a cached prefix with no spawn, and one permit per call.
**Pointers:** `core/src/runner/`.

## Steps

- [ ] Implement the runner entry point ordering: cancellation check (step 1), guard invocation cap-then-budget (step 2), option resolution + 1-based index (step 3).
- [ ] Resolve `options.definition` against the registry with per-call override, compute `resolved_tools`, and pick context + isolation (step 4).
- [ ] Compute the chained `StepKey` and consult the loaded journal: a cache hit returns the cached `AgentResult` + `Cached` event with no spawn; the first miss sets diverged; thread the previous key on both paths (step 5).
- [ ] Acquire one `ConcurrencyLimiter` permit before spawn, held across the call lifetime, from the same shared pool as the worker pool (step 6).
- [ ] Enforce step ordering (guards before journal lookup, cap before budget, definition before key) with unit tests.

## Definition of done

- [ ] A fixed call sequence yields the same 1-based `agent_index` per call on replay; cancellation at step 1 produces no `AgentResult` and no spawn.
- [ ] A cached prefix returns `AgentResult`s without invoking the `SubagentSpawner`; the first miss flips to live for all subsequent calls; previous-key chaining holds on cached and live paths.
- [ ] Guards run before journal lookup and cap before budget; one `agent()` call holds exactly one permit released on every settle path.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the replay test (cached prefix, no spawn) and the step-ordering tests against the fake host ports and sees the deterministic front half hold.
