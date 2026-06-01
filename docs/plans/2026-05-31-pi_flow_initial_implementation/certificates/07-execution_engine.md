# Done Certificate — Task 07: Execution engine, hardening, and limits

**Task:** [07-execution_engine.md](../07-execution_engine.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 07. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 07) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** A `ScriptBody` compiles to a cached AST only when it is under `MAX_SCRIPT_BYTES`; the configured engine surface equals exactly the §02 script surface; every hard limit ceiling trips; and the progress callback checkpoints cooperatively against the cancellation signal and the wall-time bound.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 07 builds the new `core/src/sandbox/` engine module and extends `core/src/script/` with the compile step; it consumes only prior-task surface. It must not break: the named-constant single-source-of-truth from Task 02 (`MAX_SCRIPT_BYTES` and the limit constants — max operations, nesting depth, max string size, max array/map size, progress-callback interval — each one definition referenced by name); and the registered-globals contract from Task 06 (the eight injected names `agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`, `args`, `budget`, and nothing else), which the engine surface must continue to equal exactly.

## Obligations

- **O1 — Sandbox surface equals exactly the §02 script surface; non-deterministic symbols fail to resolve.**
  - *Claim:* a script that reads wall-clock time, randomness, the filesystem, the network, the environment, or a process facility fails to resolve, because no such symbol is registered; and the registered-globals set equals exactly the §02 script surface (the eight injected names plus pure value operations) — proven by set equality, not by a denylist.
  - *Evidence to collect:* read the once-configured engine factory in `core/src/sandbox/` and enumerate every registered global and function. Confirm it registers only the orchestration primitives plus `args`/`budget` plus pure value operations over the language's own value types, and registers no clock, RNG, filesystem, network, env, or process facility. Run the sandbox-surface-exactness test (Step/DoD-required) that asserts the registered-globals set equals exactly the §02 surface from spec 03 §Registered surface (cross-checked against the Task 06 eight injected names), and that resolving any time/randomness/fs/net/env/process symbol fails.
  - *Checks:* resolution — confirm the test asserts both that all §02 names are present and that the set has no member outside that surface, so neither an extra registration nor a missing one passes; the assertion is equality against the surface, not a fixed list of forbidden names.
  - *Status:* ☐ unverified

- **O2 — Each ceiling trips; an oversized body is rejected before compilation.**
  - *Claim:* a runaway loop trips the max-operations ceiling; deep recursion or expression nesting trips the call/expression-nesting-depth ceiling; an oversized string trips the max-string-size ceiling; an oversized collection trips the max-array/map-size ceiling; and a body larger than `MAX_SCRIPT_BYTES` is rejected before compilation is attempted. Every limit is the Task 02 named constant, identical on the orchestrator engine and on every cloned worker engine.
  - *Evidence to collect:* read the hardening configuration in `core/src/sandbox/` and confirm each ceiling is set from its Task 02 named constant (max operations, nesting depth, max string size, max array/map size, progress-callback interval), and that the same configuration is applied to both the orchestrator engine and the cloned worker engine. Read the byte-size guard in `core/src/script/` and confirm the `MAX_SCRIPT_BYTES` check runs before compile. Run the limit-trip suite (one case per ceiling) and confirm each produces the corresponding limit error; run the case feeding a body over `MAX_SCRIPT_BYTES` and confirm it is rejected before the compile step.
  - *Checks:* resolution — confirm each ceiling value resolves through the Task 02 constants module by name rather than an inline literal, and that the cloned worker engine is configured from the same factory path as the orchestrator engine (so its limits are provably identical, not a re-declared copy).
  - *Status:* ☐ unverified

- **O3 — Malformed body yields an error value (no panic); same source compiles to the same AST across fresh run and resume.**
  - *Claim:* a malformed `ScriptBody` yields a compile error returned as a value with no panic; and the same source compiles to the same cached AST across a fresh run and a resume, so the AST is compiled once and reused on replay rather than recompiled.
  - *Evidence to collect:* read the pure compile step in `core/src/script/` and confirm it returns the compile error as a value (mapped toward a `RunOutcome` carrying the error and no result, per spec 03 §Compilation to a reusable AST) and never panics. Run the test that compiles a malformed body and confirm an error value is returned with no panic. Run the determinism test that compiles the same source on a fresh run and on a resume and confirm the produced AST is identical and the cached AST is reused (not recompiled) on the resume path.
  - *Checks:* resolution — confirm the AST is held for the run lifetime and the resume path reuses the cached AST rather than calling compile again, so the same source provably yields the same AST.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the engine and compile modules meet the repo baseline — clean stable-Rust build with zero warnings, formatting and lint clean, no unsafe, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in force for the crate. Grep the new `core/src/sandbox/` and the `core/src/script/` compile paths for `unwrap(`/`expect(`/`panic!`/`unreachable!` and confirm none on non-test library paths. Confirm every limit ceiling and the `MAX_SCRIPT_BYTES` guard reference a Task 02 named constant rather than an inline literal, and that public engine/compile functions assert their pre/postconditions over both valid and invalid (oversized, malformed, limit-exceeding) inputs.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the surface-exactness test and the limit-trip suite and observes resolution failure and each ceiling trip (Reviewable).**
  - *Claim:* a reviewer can run the sandbox-surface-exactness test and the limit-trip suite and observe the non-deterministic-symbol scripts failing to resolve and each ceiling tripping.
  - *Evidence to collect:* run the sandbox-surface-exactness test and observe the registered-globals set equal the §02 surface with each time/randomness/fs/net/env/process script failing to resolve; run the limit-trip suite and observe each of the runaway-loop, deep-recursion, oversized-string, and oversized-collection cases trip its ceiling and the over-`MAX_SCRIPT_BYTES` body rejected before compile. Confirm every case reports the expected outcome and none panics.
  - *Status:* ☐ unverified

## Regression check

- **Task 02 (named constants).** Trace that every engine limit (max operations, nesting depth, max string size, max array/map size, progress-callback interval) and the `MAX_SCRIPT_BYTES` guard reference the Task 02 constants by name, so the single-source-of-truth (no competing literal) is unchanged. Outcome: ☐ (PRESERVED / REGRESSION).
- **Task 06 (manifest parser / script surface).** Trace that the engine's registered-globals set still equals exactly the eight injected names from Task 06 (`agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`, `args`, `budget`) and nothing else, and that the `ScriptBody` consumed here is the opaque `ParsedScript.body` Task 06 produced. Outcome: ☐ (PRESERVED / REGRESSION).

## Residue

- The worker pool, cloned-scope snapshotting, permit cap, and cooperative cancellation of concurrent closures are owned by Task 08; this task only configures the cloned worker engine identically and wires the progress callback's checkpoint.
- The full Run Driver lifecycle (sandbox assembly, journal load, orchestrator run, `RunOutcome` shape and `duration_ms` stamping) is owned by Task 17; O3's compile-error-to-value only names the mapping, it does not build the driver.
- The runtime semantics of the injected primitives (`agent`/`parallel`/`pipeline`/`phase`/`log`/`workflow` and the `budget` handle) are owned by Tasks 14–16; this task registers the surface and enforces limits, not behaviour.
- The journal, `StepKey` chaining, and the divergence rule that make resume sound are owned by Tasks 05 and 11; O3 asserts only the same-source-same-AST property the engine contributes.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
