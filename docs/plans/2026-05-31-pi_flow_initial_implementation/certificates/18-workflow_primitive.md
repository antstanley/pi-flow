# Done Certificate — Task 18: workflow() primitive: inline child runs

**Task:** [18-workflow_primitive.md](../18-workflow_primitive.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 18. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 18) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** `workflow(reference, args)` runs a child inline one level deep, sharing the parent's permit pool, run-wide agent counter, token budget, and cancellation signal; the `workflow` primitive is absent in the child scope.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 18 adds the `workflow` primitive in `core/src/primitives/` and drives the child through the existing driver in `core/src/driver/`, and must not regress the prior tasks it extends. From Task 17: the driver still assembles the sandbox, runs one orchestrator thread per run, stamps `duration_ms` from the host `Clock`, and returns a `RunOutcome` whose `result`/`agent_count`/`logs`/`failures` reflect a full multi-primitive script, with fresh-run and resume reproducing the same `StepKey` sequence and `RunOutcome.result` with zero new spawns on pure replay. From Task 04: the `WorkflowRegistry` port is consumed as `Arc<dyn Trait>`, is object-safe `Send + Sync`, and its faults surface as typed values across the boundary (no panic), with the layering guard holding (no port reachable from the sandbox).

## Obligations

- **O1 — A child receives `args` verbatim and the call returns the child's return value; child closures draw from the same permit pool; child `agent()` calls advance the same index/count against `MAX_AGENT_CALLS`.**
  - *Claim:* `workflow(reference, args)` resolves `reference` through the `WorkflowRegistry` port, runs the child inline via the driver passing the second argument verbatim as the child's `args`, and returns the child's single return value to the parent expression; the child's `parallel`/`pipeline` closures acquire permits from the parent's one permit pool (the child has no pool of its own), and each child `agent()` call advances the same run-wide agent index and counts against the single `MAX_AGENT_CALLS` cap shared with the parent.
  - *Evidence to collect:* read the `workflow` primitive in `core/src/primitives/` and the inline-child path it calls in `core/src/driver/`. Confirm the second argument is threaded to the child as `args` unmodified (no re-wrapping or coercion), the registry resolution goes through the injected `Arc<dyn WorkflowRegistry>` port (Task 04), and the child is run on the same sandbox resources — the same permit pool handle, the same agent-counter/index, and the same `MAX_AGENT_CALLS` ceiling — rather than freshly constructed ones. Run the inline-child test in `core/src/primitives/` and expect: the child sees `args` byte-identical to what the parent passed, the call evaluates to the child's return value, and a run whose parent and child together make N `agent()` calls reports a single index advancing 1..N (no reset at the child boundary) and trips `AgentCallCapExceeded` at the shared `MAX_AGENT_CALLS` rather than per scope.
  - *Checks:* resolution — confirm `reference` resolves through the `Arc<dyn WorkflowRegistry>` port (Task 04), not a direct read, and that an unknown reference surfaces as a typed error value (no panic). Trace one parent-then-child run: confirm the permit count in flight never exceeds the parent's permit cap while both parent and child closures are active, and that the agent index the child's first `agent()` call observes is the parent's next index, not 0.
  - *Status:* ☐ unverified

- **O2 — Cancelling the run cancels the child; child spend counts against the same budget; run totals include child work.**
  - *Claim:* the child runs under the parent's cancellation signal, so cancelling the run cancels in-flight child work cooperatively; child token spend accrues to the same shared `budget` so `budget.remaining()` reflects parent + child spend together; and the run's totals (`agent_count`, `total_tokens`) include the child's `agent()` calls and tokens.
  - *Evidence to collect:* read the inline-child wiring in `core/src/driver/` and the `workflow` primitive in `core/src/primitives/`. Confirm the child is driven under the same cancellation token the parent holds (not a freshly created one), spends against the same `budget` handle, and that the child's work is summed into the run-wide `agent_count` and `total_tokens` rather than tracked in a separate per-child total. Run the cancellation and budget-rollup tests for `core/src/primitives/` and expect: cancelling the run mid-child stops the child's outstanding closures and the run settles with the cancelled status carrying no result; `budget.remaining()` observed after the child equals the parent total minus parent + child spend; and `RunOutcome.agent_count` / `total_tokens` equal the parent's plus the child's contributions.
  - *Checks:* resolution — confirm the budget read goes through the shared read-only `budget` handle (Task 10/17 surface), not a per-child counter, and that the cancellation token is the run's token threaded into the child. Trace one cancel-during-child run: confirm the child's in-flight `agent()` work observes the cancellation and the resulting `RunOutcome` carries the cancelled status with no result and a `total_tokens` that still includes the child's spend up to the cancellation point.
  - *Status:* ☐ unverified

- **O3 — `workflow` is absent in the child scope so a nested `workflow` reference fails to resolve.**
  - *Claim:* the child sandbox is built without the `workflow` name injected, so a child script that references `workflow` fails to resolve at the child level (an unresolved-name script error), enforcing single-level nesting structurally with no runtime depth counter; a parent may call `workflow` any number of times, but no descendant of a child may.
  - *Evidence to collect:* read the child-scope construction in `core/src/driver/` / `core/src/primitives/` and confirm the injected-primitive set for an inline child omits `workflow` while retaining the other primitives (`agent`, `parallel`, `pipeline`, `phase`, `log`, `args`, `budget`). Run the single-level-nesting test in `core/src/primitives/` and expect a child that references `workflow(...)` to fail with an unresolved-name script error at the child, and a parent that calls `workflow` multiple times (each child resolving fine) to succeed.
  - *Checks:* resolution — confirm the absence is structural (the name is simply not in the child's injected surface) rather than a depth counter or a runtime guard, so it cannot be defeated from inside a child script. Trace the forbidden case: a child invoking `workflow` resolves no binding and raises, while the parent's repeated `workflow` calls each resolve.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the work meets the repo baseline — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* from the repo development guidelines, run and confirm each passes: `cargo test` (all pass), `cargo fmt --check` (clean), `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in effect for the touched modules (`core/src/primitives/`, `core/src/driver/`). Read the `workflow` primitive and the inline-child driver path to confirm no `unwrap`/`expect`/`panic` on library paths (including the registry-resolution and cancellation paths), that any new bound is a Task 02 named constant rather than a literal (and that `MAX_AGENT_CALLS` is referenced by name), and that the public `workflow` entry point asserts pre/postconditions over both positive and negative space (e.g. args passed verbatim and the child's value returned on the positive side; unknown reference and child-`workflow` absence on the negative side).
  - *Status:* ☐ unverified

- **O5 — A reviewer runs a parent script calling `workflow()` and confirms the child runs inline, shares budget/counter, and that a `workflow` call inside the child fails to resolve (Reviewable).**
  - *Claim:* a reviewer can run a parent workflow script that calls `workflow(reference, args)` and observe the child running inline (its return value flowing back into the parent), the run's shared budget and agent counter reflecting parent + child work together, and a `workflow` reference placed inside the child failing to resolve.
  - *Evidence to collect:* run the inline-child / shared-resource / single-level-nesting tests for `core/src/primitives/` (for example `cargo test` filtered to those test names) and observe: the child's return value used directly by the parent; `budget.remaining()` and `RunOutcome.agent_count` / `total_tokens` reflecting parent + child spend against the single shared budget and counter; and a child that references `workflow` failing with an unresolved-name script error while the parent's `workflow` calls succeed.
  - *Status:* ☐ unverified

## Regression check

- **Task 17 (run driver).** Trace: running a child inline reuses the existing driver/orchestrator path rather than forking a second orchestrator per run — confirm a parent-only script (no `workflow` call) still assembles the sandbox, runs one orchestrator thread, stamps `duration_ms` from the host `Clock`, and returns a `RunOutcome` whose `result`/`agent_count`/`logs`/`failures` match the Task 17 end-to-end expectation, and that a fresh-run-then-resume of a `workflow`-containing script still reproduces the same `StepKey` sequence and `RunOutcome.result` with zero new spawns on pure replay. ☐ (PRESERVED / REGRESSION)
- **Task 04 (Host Port + fakes).** Trace: the new `workflow` reference resolution consumes the `WorkflowRegistry` port as `Arc<dyn Trait>` and keeps faults as values — confirm the trait stays object-safe `Send + Sync`, the layering guard still holds (no port reachable from the sandbox surface), and an injected `WorkflowRegistry` fault (unknown reference / resolution failure) surfaces as a typed error value, not a panic, on the `workflow` path. ☐ (PRESERVED / REGRESSION)

## Residue

- `workflow` reference-resolution precedence (path > name > inline) is owned by the control surface / gating spine (task 19) and exercised through it; this task resolves through the `WorkflowRegistry` port against fakes and does not own the precedence policy.
- Workflow-approval (run-once / always / decline) and pre-run re-gating live on the `RunWorkflow` surface (task 20), which builds on this primitive; the approval flow is not this task's DoD.
- The consolidated deterministic-replay corpus (chain, parallel, pipeline, one-level nesting) is gated in task 25; this task carries its own inline-child replay coverage and the corpus placement may later collapse into task 25's CI wiring (plan open question), affecting where the corpus lives, not this task's obligations.
- A workflow subagent cannot recursively orchestrate because the spawned subagent's allowlist excludes `RunWorkflow` and the Agent tool (owned by task 13); single-level nesting here is enforced only by the absence of the `workflow` name in the child scope, and the orchestration-tool exclusion is out of scope for this task.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
