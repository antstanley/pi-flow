# Done Certificate — Task 02: Named-constants module and concurrency clamp

**Task:** [02-named_constants.md](../02-named_constants.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 02. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 02) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** Every bound has exactly one named value (no inline literals); the `DEFAULT_CONCURRENCY` clamp resolves into [2, 16]; overridable constants resolve through `Settings` with the documented default.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 02 extends Task 01 (crate skeleton). The new constants module must not break what Task 01 established: the crate still builds clean on stable Rust with zero warnings, every module still carries `#![forbid(unsafe_code)]`, the layering test still enforces the §2.1 module edges and acyclicity, and the public-surface test still finds only `host` and `control` exported.

## Obligations

- **O1 — Every named constant has exactly one definition, referenced by name elsewhere; a test asserts no competing literal value exists.**
  - *Claim:* Each of the 16 constants from the §constants table (`MAX_SCRIPT_BYTES`=512 KiB, `MAX_AGENT_CALLS`=1000, `DEFAULT_STALL_TIMEOUT`=180s, `MAX_STALL_RESPAWNS`=5, `THROTTLE_BACKOFF`=45s, `THROTTLE_OUTPUT_TOKEN_FLOOR`=50, `MAX_STRUCTURED_RETURN_NUDGES`=2, `DEFAULT_SUBAGENT_DEPTH`=2, `MAX_BACKGROUND_SUBAGENTS`=4, `GRACE_TURNS`=5, `DEFAULT_MAX_TURNS`=32, `LOG_BUFFER_CAP`=1000, `PREVIEW_CHARS`=400, `STEP_KEY_VERSION`=1, `RUN_DIR_MODE`=0o700, `RUN_FILE_MODE`=0o600) is declared once in the single constants module with its exact default and unit, and no competing inline literal of the same bound exists elsewhere.
  - *Evidence to collect:* Read `core/src/limits.rs` (or the equivalent single constants module) and confirm each of the 16 names is declared exactly once with the value and unit from the §constants table in [12-development.md](../../../pi-flow/specs/12-development.md) and the §constants catalogue in [06-budgets-and-limits.md](../../../pi-flow/specs/06-budgets-and-limits.md). Run the test that asserts no competing literal value exists for these bounds and confirm it passes; confirm it fails when a duplicate literal of a covered bound is reintroduced in another module.
  - *Status:* ☐ unverified

- **O2 — The clamp produces values in [2, 16] for hosts reporting parallelism 1, 2, and large.**
  - *Claim:* The `DEFAULT_CONCURRENCY` clamp, the pure function `min(16, parallelism − 2)` with floor 2, returns 2 for parallelism 1 (floor holds), 2 for parallelism 2 (floor holds), and 16 for large parallelism (cap holds), and never returns a value outside [2, 16].
  - *Evidence to collect:* Read the clamp function in `core/src/limits.rs` (or the equivalent constants module) and confirm it takes parallelism as an argument and computes `min(16, parallelism − 2)` clamped to [2, 16]. Run the named clamp tests for parallelism 1, 2, and large (the table specifies 64 at review) and confirm the results are 2, 2, and 16 respectively.
  - *Checks:* Resolution — confirm the clamp is a pure function taking parallelism as an argument with no read of an ambient clock, environment, or host facility.
  - *Status:* ☐ unverified

- **O3 — Fixed constants have no `Settings`-override path; overridable ones fall back to the listed default.**
  - *Claim:* The four fixed constants (`PREVIEW_CHARS`, `STEP_KEY_VERSION`, `RUN_DIR_MODE`, `RUN_FILE_MODE`) are compiled-in with no `Settings` accessor path, while overridable constants resolve through a `Settings`-shaped accessor that falls back to the listed default; time-valued constants are stored as whole-second durations with no millisecond literals.
  - *Evidence to collect:* Read `core/src/limits.rs` (or the equivalent constants module) and confirm the four fixed constants have no `Settings` resolution path, and that overridable constants read through a `Settings`-shaped accessor with the documented default as fallback (fully wired when the `Settings` port lands in task 04). Confirm `DEFAULT_STALL_TIMEOUT` and `THROTTLE_BACKOFF` are stored as whole-second durations with no millisecond literal. Run the test asserting an overridable constant falls back to its listed default when no override is present and confirm it passes.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* The change satisfies the repo baseline: clean stable-Rust build with zero warnings, format and lint clean, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* From the repo development guidelines ([development-guidelines.md §9](../../../specs/development-guidelines.md)), run and confirm each passes: `cargo test`; `cargo fmt --check`; `cargo clippy --all-targets --all-features -D warnings`. Confirm `#![forbid(unsafe_code)]` is present on the constants module. Grep the library (non-test) paths touched by this task for `unwrap`/`expect`/`panic!` and confirm none on library paths. Confirm the clamp function asserts its precondition (parallelism domain) and its postcondition (result lands in [2, 16]) over both positive and negative space.
  - *Status:* ☐ unverified

- **O5 — A reviewer reads the constants module, confirms each value matches the 12-development table, then runs the clamp tests for parallelism 1, 2, and 64 (Reviewable).**
  - *Claim:* A reviewer can read the constants module, confirm every constant value matches the §constants table in [12-development.md](../../../pi-flow/specs/12-development.md), and run the clamp tests for parallelism 1, 2, and 64 and observe results 2, 2, and 16.
  - *Evidence to collect:* Open `core/src/limits.rs` (or the equivalent constants module) and check each of the 16 declared values against the §constants table; then run the clamp tests for parallelism 1, 2, and 64 (for example `cargo test` for the clamp test names) and observe the outputs 2, 2, and 16.
  - *Status:* ☐ unverified

## Regression check

Task 02 extends Task 01 (crate skeleton). Trace the Task 01 layering and public-surface guards after the constants module is added: re-run the layering test and confirm the constants module sits within the §2.1 edges with no cycle and no reference to a concrete adapter, and re-run the public-surface test and confirm only `host` and `control` remain `pub`. Outcome: ☐ (PRESERVED / REGRESSION).

## Residue

The `Settings`-backed resolution path is only fully wired when the `Settings` port lands in task 04; at this task it is exercised against a `Settings`-shaped accessor and its default-fallback behaviour. Values cross-listed in [06-budgets-and-limits.md](../../../pi-flow/specs/06-budgets-and-limits.md) and [12-development.md](../../../pi-flow/specs/12-development.md) must agree; any divergence between the two spec pages is outside this task's DoD and should be flagged. None other noted at authoring.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
