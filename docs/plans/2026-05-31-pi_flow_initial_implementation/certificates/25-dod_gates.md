# Done Certificate — Task 25: DoD gates, cross-cutting corpus, and CI

**Task:** [25-dod_gates.md](../25-dod_gates.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 25. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 25) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The consolidated deterministic-replay corpus, the Bridge contract + crash-replay tests, the 85 % line-and-branch core-coverage floor, and the rebase-and-fast-forward branch policy wired in CI.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 25 adds the corpus under `tests/` and the CI configuration; it does not alter the modules it exercises. The behaviour it gates must already hold and must not be weakened to make a gate pass. From Task 17: the run driver assembles the sandbox, binds ports + budget + cancellation, loads the journal, runs one orchestrator thread, and returns a `RunOutcome`, and a fresh run then a resume of the same script + args reproduce the same `StepKey` sequence and `RunOutcome.result` with zero new spawns on pure replay. From Task 18: `workflow(reference, args)` runs a child inline one level deep sharing pool, agent counter, budget, and cancellation, with `workflow` absent in the child scope. From Task 22: the Bridge core round-trips each envelope kind one-per-newline, correlates a drive request to its terminal frame by `id`, and surfaces each fault row as a typed `BridgeTransport` failure with no panic or hang. From Task 23: the TypeScript shell spawns the core, negotiates the handshake, registers the two tools + command, and implements each Host Port adapter against a Pi SDK fake.

## Obligations

- **O1 — The deterministic-replay corpus is green (byte-identical `StepKey` sequence, equal `RunOutcome.result`, zero new spawns on pure replay) across all four representative scripts.**
  - *Claim:* the corpus holds four representative scripts — a single `agent()` chain, a `parallel` barrier, a `pipeline` over several items, and a one-level `workflow` nesting — each run twice from the same args with the second run resumed against the first run's journal, and each asserts a byte-identical `StepKey` sequence, an equal `RunOutcome.result`, and zero new spawns on the pure replay.
  - *Evidence to collect:* read the corpus under `tests/` and confirm it contains the four named scripts (chain, parallel barrier, pipeline over several items, one-level `workflow` nesting), each driven through the Task 17 run driver against the fake Host Ports, run once to produce a journal and a second time resumed against that journal with the same args. Run the corpus tests in `tests/` and expect, for each of the four scripts: the second run's `StepKey` sequence is byte-identical to the first run's; the second run's `RunOutcome.result` equals the first run's; and the second run records zero new spawns against the fake `SubagentSpawner` (every prior `agent()` call resolves from the completed map).
  - *Checks:* resolution — confirm the second run resolves cached entries through the Task 11 journal / `SessionStore` path and the Task 13 cached-prefix replay rather than re-running the model loop. Trace the `workflow`-nesting script: confirm the inline child's `agent()` calls advance the same run-wide counter and appear in the same single journal as the parent, so the child's steps replay from cache with no new spawn.
  - *Status:* ☐ unverified

- **O2 — The Bridge contract test and the kill-and-respawn crash-replay test pass, each fault surfacing a typed `BridgeTransport` failure with no panic/hang.**
  - *Claim:* the Bridge contract test drives the line-delimited JSON-RPC link so a Host Port request serializes to one newline-terminated JSON object and a response round-trips to the matching pending call, and a malformed line, a truncated transport, and a shell-returned error each surface a typed `BridgeTransport` failure rather than panicking or hanging; and the kill-and-respawn crash-replay test kills a running core and respawns it, replaying the journaled prefix from cache with no model-loop re-run.
  - *Evidence to collect:* read the Bridge contract test and the kill-and-respawn crash-replay test under `tests/` and confirm they exercise the Task 22 Bridge core (and, where the corpus runs the real link, the Task 23 shell). Run those tests and expect: a core-emitted Host Port request is exactly one newline-terminated JSON object; the response round-trips to the matching pending call by `id`; a malformed line, a truncated transport, and a shell-error each return a typed `BridgeTransport` value; the transport neither panics nor blocks on any fault row; and a killed-then-respawned core replays the journaled prefix from `SessionStore`, reproducing the same `StepKey` sequence with zero new model-loop spawns.
  - *Checks:* resolution — confirm each fault path resolves to the typed `BridgeTransport` failure defined in Task 22, not a panic or an untyped error. Trace one kill-and-respawn: confirm the respawned core re-emits the journaled prefix and issues no new Host Port spawn request for an already-journaled step.
  - *Status:* ☐ unverified

- **O3 — CI fails when any listed core module drops below 85 % line-and-branch (`host` excluded) and enforces a linear, merge-commit-free default-branch history.**
  - *Claim:* the CI configuration enforces an 85 % line-and-branch coverage floor measured over exactly the twelve pure-core modules (`manifest`, `script`, `sandbox`, `primitives`, `runner`, `driver`, `journal`, `budget`, `control`, `observe`, `subagents`, `bridge`), excluding `host` and the TypeScript shell, failing the build when any listed module drops below the floor; and it enforces a rebase-and-fast-forward default-branch policy with no merge commits and a linear history, plus the change-requires-test check for replay/journal/Host-Port/Bridge/`SubagentDefinition`-touching changes.
  - *Evidence to collect:* read the CI configuration named in the task Pointers. Confirm the coverage job measures the twelve named core modules and excludes `host` and the TypeScript shell, and that it is wired to fail (not warn) when any listed module is below 85 % line-and-branch. Confirm a branch-policy job rejects a merge commit on the default branch and asserts a linear history. Confirm the change-requires-test check fires when a change touches the step-key chain, the journal format, replay, a Host Port trait signature, the Bridge JSON-RPC contract, or the `SubagentDefinition` parse/precedence rules without matching test updates. Exercise the gates: confirm a synthetic below-floor module fails the coverage job, and a synthetic merge commit fails the branch-policy job.
  - *Checks:* resolution — confirm the module list the coverage job measures equals the twelve modules in [12-development.md](../../../pi-flow/specs/12-development.md) §3, with `host` and the shell excluded, rather than an ad-hoc subset; the 85 % value is the spec floor, not a literal coined in CI.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the work meets the repo baseline — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant — and the gates themselves are deterministic, with no wall-clock or RNG except through injected inputs.
  - *Evidence to collect:* from the repo development guidelines, run and confirm each passes: `cargo test` (all pass, including the corpus and contract tests), `cargo fmt --check` (clean), `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in effect for any Rust test-support code this task adds. Read the corpus and contract test code under `tests/` to confirm it reads no wall clock or random source except through an injected, seeded, or fixed input (the Task 17 driver stamps `duration_ms` from the host `Clock`, which the corpus must hold fixed or assert-on rather than read live), and that any bound the gates introduce (the 85 % floor) reads the spec value rather than a competing literal.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the CI pipeline and sees the replay corpus, the Bridge / crash-replay tests, the coverage floor, and the branch-policy check all gate a sample change (Reviewable).**
  - *Claim:* a reviewer can run the CI pipeline against a sample change and observe all four gates active — the deterministic-replay corpus, the Bridge / crash-replay tests, the 85 % core-coverage floor, and the rebase-and-fast-forward branch-policy check — each gating the change rather than passing vacuously.
  - *Evidence to collect:* run the CI pipeline (the configuration named in the task Pointers) against a sample change and observe: the four-script replay corpus runs and is green; the Bridge contract and kill-and-respawn crash-replay tests run and pass; the coverage job reports per-module line-and-branch over the twelve core modules and would fail below 85 %; and the branch-policy job confirms a linear, merge-commit-free history. Confirm a deliberately-broken sample change (a below-floor module, a merge commit, or a replay-diverging edit) is rejected by the corresponding gate, demonstrating the gate is load-bearing.
  - *Status:* ☐ unverified

## Regression check

- **Task 17 (run driver).** Trace: the corpus drives full scripts through the run driver — confirm a corpus run still assembles the sandbox, runs one orchestrator thread, returns a `RunOutcome`, and that the fresh-run-then-resume pair reproduces the same `StepKey` sequence and `RunOutcome.result` with zero new spawns on pure replay, matching the Task 17 end-to-end and replay tests. ☐ (PRESERVED / REGRESSION)
- **Task 18 (workflow() primitive).** Trace: the one-level `workflow` nesting script in the corpus — confirm the inline child still shares the parent's pool, agent counter, budget, and cancellation, that the child's work appears in the same run totals and single journal, and that `workflow` remains absent in the child scope, exactly as Task 18 requires, while the corpus replay holds byte-identical. ☐ (PRESERVED / REGRESSION)
- **Task 22 (bridge: core side).** Trace: the Bridge contract and crash-replay tests exercise the Task 22 core — confirm each envelope kind still round-trips one-per-newline, a drive request still correlates to exactly one terminal frame by `id`, each fault row still surfaces its typed `BridgeTransport` failure with no panic or hang, and a kill-and-respawn still replays the journaled prefix from cache, unchanged by being driven from the consolidated corpus. ☐ (PRESERVED / REGRESSION)
- **Task 23 (TypeScript shell).** Trace: where the corpus or the Bridge contract test runs the real link, confirm the shell still spawns the core, negotiates the handshake, relays progress, and that a transport failure surfaces as a failed outcome value rather than a crash — the shell's Task 23 behaviour holds when driven from CI. ☐ (PRESERVED / REGRESSION)

## Residue

- The plan records the corpus placement as an open question: tasks 13, 17, and 18 each carry their own replay test, and if the consolidated corpus proves redundant it may collapse into this task's CI wiring. This affects only where the corpus lives, not which behaviours O1 gates.
- Whether the Bridge contract test runs the real TypeScript shell over a child process or a Rust-side fake shell is a spec-level open question ([12-development.md](../../../pi-flow/specs/12-development.md)); this task gates the round-trip and the fault table regardless of which side drives them.
- Whether the 85 % floor should rise once the corpus stabilizes, and whether the representative-script corpus should be versioned alongside `STEP_KEY_VERSION`, are spec-level open questions deferred to the owning page; this task enforces the floor and the corpus as specified today.
- The full app-specific Definition-of-Done checklist in [12-development.md](../../../pi-flow/specs/12-development.md) §2 (step-key property tests, guard tests, fault injection on each port, sandbox-surface exactness, on-disk modes, subagent precedence, allowlist, depth guard, isolation backends) is carried by its owning earlier tasks; this task consolidates the replay corpus, the Bridge contract + crash-replay, the coverage floor, and the branch policy, and does not re-author those other gates.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
