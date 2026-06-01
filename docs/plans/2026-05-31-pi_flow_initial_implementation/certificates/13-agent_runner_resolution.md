# Done Certificate — Task 13: Agent runner: resolution and replay path

**Task:** [13-agent_runner_resolution.md](../13-agent_runner_resolution.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 13. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 13) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The runner's deterministic front half holds: cancellation check (step 1), the cap-then-budget guards (step 2), a 1-based per-call index and option resolution (step 3), definition resolution + allowlist + context/isolation selection (step 4), the chained-`StepKey` journal lookup that replays a cached prefix with no spawn and diverges at the first miss (step 5), and one `ConcurrencyLimiter` permit per call from the shared pool (step 6).
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 13 builds the new module `core/src/runner/` (front half) on the prior tasks it composes and must not regress them. From Task 05: `compute_step_key` still chains deterministically (the threaded previous key advances once per call, the empty seed seeds the first call) and the `StepKey` codec round-trips with `version == STEP_KEY_VERSION`. From Task 08: the shared `ConcurrencyLimiter` permit pool sized to `DEFAULT_CONCURRENCY` still acquires-then-releases on every settle path and the blocking `agent()` bridge parks the worker without holding a host-needed lock. From Task 10: the two guards still raise `AgentCallCapExceeded`/`BudgetExceeded` at their exact thresholds, the live-launch tally does not advance on cached replay hits, and a trip blocks only new launches. From Task 11: the loaded journal's divergence rule (cache hit while `!diverged`, first miss sets diverged, already-diverged runs live) and the `Cached` progress event are reused unchanged. From Task 12: the `SubagentRegistry` still resolves Project>User>Builtin case-insensitively and `resolved_tools` still excludes `{RunWorkflow, Agent}`. No prior task calls into `core/src/runner/`.

## Obligations

- **O1 — A fixed call sequence yields the same 1-based `agent_index` per call on replay; cancellation at step 1 produces no `AgentResult` and no spawn.**
  - *Claim:* the runner assigns each `agent()` call its 1-based index within the run (step 3) and the index is identical across a replay of the same fixed call sequence because the sequence is deterministic; the runner's first action is the step-1 cancellation check (step 1) — when the run's cancellation signal is set the call never spawns, records no `AgentResult`, and unblocks only into the cancelled run state.
  - *Evidence to collect:* read the runner entry-point ordering in `core/src/runner/` and confirm step 1 (cancellation check) precedes index/option resolution (step 3) and that the index is 1-based and assigned per call. Run `cargo test` and confirm the named tests: (a) a fixed call sequence run twice yields the identical 1-based `agent_index` per call on the second (replay) run; (b) a call whose run is cancelled at step 1 produces no `AgentResult` and the fake `SubagentSpawner` records zero spawns for it.
  - *Checks:* resolution — confirm the cancellation check reads the run's cancellation signal (Task 08 model) and returns a value (no `unwrap`/`expect`/`panic`); confirm the index starts at 1 and increments per call in sequence order, not per spawn. Trace one cancelled call: confirm no permit is acquired, no `StepKey` is computed for a spawn, and no `AgentResult` is recorded.
  - *Status:* ☐ unverified

- **O2 — A cached prefix returns `AgentResult`s without invoking the `SubagentSpawner`; the first miss flips to live for all subsequent calls; previous-key chaining holds on cached and live paths.**
  - *Claim:* in step 4 the runner resolves `options.definition` against the `SubagentRegistry` with the per-call override and computes `resolved_tools` + context + isolation before the key; in step 5 it computes the chained `StepKey` and consults the loaded journal — while `!diverged`, a key found in the completed map returns the cached `AgentResult` with a `Cached` event and performs no spawn; the first miss sets `diverged` so every subsequent call runs live; the running previous key is threaded forward on both the cached and the live path.
  - *Evidence to collect:* read the step-4 definition-resolution/allowlist code and the step-5 chained-key + journal-lookup code in `core/src/runner/`. Run `cargo test` and confirm the named tests over the fake host ports and a pre-loaded journal: (a) a journal with cached entries for a prefix replays those calls returning their `AgentResult`s with the fake `SubagentSpawner` recording zero spawns over the prefix; (b) the first call whose key is absent sets `diverged` and that call plus all subsequent calls spawn live; (c) the previous key threaded into call N+1 equals the key of call N on both the cached and the live branch.
  - *Checks:* resolution — confirm the definition is resolved against the Task 12 registry (Project>User>Builtin, case-insensitive) and the per-call `definition`/`isolation`/`model` overrides apply, and that the key is computed after definition resolution (so the key reflects the resolved persona); confirm a cache hit while `!diverged` emits the Task 09/11 `Cached` `AgentStateChanged` event and performs no spawn, and that once `diverged` is set a later coincidental key match still runs live. Trace the cached prefix → first miss → live tail transition and confirm the threaded previous key advances exactly once per call on both paths.
  - *Status:* ☐ unverified

- **O3 — Guards run before journal lookup and cap before budget; one `agent()` call holds exactly one permit released on every settle path.**
  - *Claim:* step 2 invokes the two Task 10 guards before the step-5 journal lookup, and the agent-call cap is checked before the budget guard; step 6 acquires exactly one `ConcurrencyLimiter` permit per call before spawn, holds it across the call lifetime, draws it from the same shared pool as the worker pool (Task 08), and releases it on every settle path (success, error, cancel).
  - *Evidence to collect:* read the runner entry-point ordering in `core/src/runner/` and confirm the call sequence is guards (step 2) → option/definition resolution (steps 3–4) → journal lookup (step 5) → permit acquire (step 6), with cap invoked before budget. Run `cargo test` and confirm the named step-ordering tests: (a) a run already at `MAX_AGENT_CALLS` raises `AgentCallCapExceeded` before any journal lookup occurs and before any permit is acquired; (b) with the cap not tripped and `spent() >= total`, `BudgetExceeded` is raised — and the cap is consulted before the budget on the same spawn; (c) one `agent()` call acquires exactly one permit and the permit count returns to its starting value after the call settles on each of the success, error, and cancellation paths.
  - *Checks:* resolution — confirm the runner invokes the Task 10 guards (it does not redefine their thresholds) and that the cap-before-budget order matches spec page 05 step 2; confirm the permit comes from the shared Task 08 pool (the runner creates no second pool) and that release fires on every settle path with no `unwrap`/`expect`/`panic`. Trace a guard trip: confirm no `StepKey` is computed, no journal lookup runs, and no permit is acquired when a guard raises at step 2.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the work meets the repo baseline — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* from the repo development guidelines, run and confirm each passes: `cargo test` (all pass), `cargo fmt --check` (clean), `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in effect for the crate covering `core/src/runner/`. Read `core/src/runner/` to confirm no `unwrap`/`expect`/`panic` on non-test library paths (including the cancellation, guard, resolution, journal-lookup, and permit paths), that any new bound (`PREVIEW_CHARS`, `DEFAULT_STALL_TIMEOUT`, `DEFAULT_CONCURRENCY`, `MAX_AGENT_CALLS`, `STEP_KEY_VERSION`) is referenced by its Task 02 name with no competing inline literal, and that the public runner functions assert pre/postconditions over both positive and negative space (e.g. 1-based index, cancelled-call-produces-no-result, exactly-one-permit, cap-before-budget).
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the replay test (cached prefix, no spawn) and the step-ordering tests against the fake host ports and sees the deterministic front half hold (Reviewable).**
  - *Claim:* a reviewer can run the replay test and the step-ordering tests against the fake host ports and observe the deterministic front half: a cached prefix replays with zero spawns and identical 1-based indices, divergence flips to live at the first miss, guards run before journal lookup with cap before budget, and one permit per call is released on every settle path.
  - *Evidence to collect:* run `cargo test` for the runner front-half test set (for example filtered to the replay and step-ordering test names) against the fake `SubagentSpawner`/`SubagentRegistry`/journal/`Budget`/`ConcurrencyLimiter` ports and observe: the cached-prefix replay returns cached `AgentResult`s with the fake spawner recording zero spawns over the prefix; the same 1-based `agent_index` per call on replay; the step-ordering tests (guards-before-journal, cap-before-budget, definition-before-key) and the one-permit-per-call release test all pass.
  - *Status:* ☐ unverified

## Regression check

- **Task 05 (StepKey derivation).** Trace: the runner threads the running previous key through step 5 so the recomputed key sequence matches the journaled keys for an unchanged prefix — confirm `compute_step_key` still advances exactly once per call (cached and live), the first call hashes the empty seed, and the `StepKey` still round-trips its `v<version>:<digest>` codec with `version == STEP_KEY_VERSION`. ☐ (PRESERVED / REGRESSION)
- **Task 08 (worker pool / ConcurrencyLimiter).** Trace: the runner acquires one permit from the same shared pool sized to `DEFAULT_CONCURRENCY` and the blocking `agent()` bridge parks the worker for the call duration without holding a host-needed lock — confirm the permit-cap and release-on-success-and-failure behaviour still holds with the runner as a caller, and that no second pool is created. ☐ (PRESERVED / REGRESSION)
- **Task 10 (budget + guards).** Trace: the runner invokes the two guards at step 2 in cap-then-budget order — confirm `AgentCallCapExceeded`/`BudgetExceeded` still trip at their exact thresholds, that the live-launch tally does not advance on cached replay hits the runner serves, and that a trip blocks new launches while preserving in-flight work. ☐ (PRESERVED / REGRESSION)
- **Task 11 (journal + resume).** Trace: the runner's step-5 lookup consults the loaded journal under the divergence rule — confirm the cache-hit-while-`!diverged` / first-miss-sets-diverged / already-diverged-runs-live branches still behave as in Task 11, the `Cached` `AgentStateChanged` event is reused with no new variant, and a coincidental later key match after divergence still runs live. ☐ (PRESERVED / REGRESSION)
- **Task 12 (subagent registry).** Trace: step 4 resolves `options.definition` against the `SubagentRegistry` and computes `resolved_tools` — confirm Project>User>Builtin case-insensitive resolution still holds when driven by the runner, the per-call override still applies, and `resolved_tools` still subtracts `{RunWorkflow, Agent}` last. ☐ (PRESERVED / REGRESSION)

## Residue

- The live half of the runner — `SubagentRequest` construction and spawn, the fixed `system_directive`, the structured-return nudge loop, the stall/throttle/respawn watchdog, isolation realization via `WorkspaceIsolator`, and `AgentResult` assembly + `Completed` journaling — is Task 14, not this task; this task proves the deterministic front half (steps 1–6) and serves cached results without spawning.
- The script-facing semantics of `agent()` (definition adoption, per-call override surface, error-to-unit, return contract) are Task 15's primitive layer; this task is the runner mechanics behind one `AgentInvocation`.
- The `workflow()` child sharing the parent's limiter and counter is Task 18; this task uses the single shared pool but does not implement child-run sharing.
- The consolidated deterministic-replay corpus is a Task 25 gate; this task carries its own cached-prefix replay test, not the corpus.
- The 85% core-coverage floor is a Task 25 gate, not asserted here.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
