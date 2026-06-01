# Task 02 — Named-constants module and concurrency clamp

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/02-named_constants.md](certificates/02-named_constants.md)

**Implements:** [12-development.md](../../pi-flow/specs/12-development.md) §constants table; [06-budgets-and-limits.md](../../pi-flow/specs/06-budgets-and-limits.md) §constants catalogue; [architecture-principles.md](../../specs/architecture-principles.md) §4 (bounded resources)
**Depends on:** 01
**Produces:** every bound has exactly one named value (no inline literals); the `DEFAULT_CONCURRENCY` clamp resolves into [2, 16]; overridable constants resolve through `Settings` with the documented default.
**Pointers:** `core/src/limits.rs` (or an equivalent single constants module).

## Steps

- [ ] Declare each named constant with its exact default and unit from the §constants table (`MAX_SCRIPT_BYTES`=512 KiB, `MAX_AGENT_CALLS`=1000, `DEFAULT_STALL_TIMEOUT`=180s, `MAX_STALL_RESPAWNS`=5, `THROTTLE_BACKOFF`=45s, `THROTTLE_OUTPUT_TOKEN_FLOOR`=50, `MAX_STRUCTURED_RETURN_NUDGES`=2, `DEFAULT_SUBAGENT_DEPTH`=2, `MAX_BACKGROUND_SUBAGENTS`=4, `GRACE_TURNS`=5, `DEFAULT_MAX_TURNS`=32, `LOG_BUFFER_CAP`=1000, `PREVIEW_CHARS`=400, `STEP_KEY_VERSION`=1, `RUN_DIR_MODE`=0o700, `RUN_FILE_MODE`=0o600).
- [ ] Store time-valued constants as whole-second durations, converted once at the boundary (no millisecond literals).
- [ ] Mark the fixed constants (`PREVIEW_CHARS`, `STEP_KEY_VERSION`, `RUN_DIR_MODE`, `RUN_FILE_MODE`) as compiled-in with no `Settings` path.
- [ ] Implement the `DEFAULT_CONCURRENCY` clamp as a pure function `min(16, parallelism − 2)` with floor 2, clamped to [2, 16], taking parallelism as an argument.
- [ ] Add the resolution path for overridable constants that reads through a `Settings`-shaped accessor and falls back to the listed default (fully wired when the `Settings` port lands in task 04).

## Definition of done

- [ ] Every named constant has exactly one definition here, referenced by name elsewhere; a test asserts no competing literal value exists.
- [ ] The clamp produces values in [2, 16] for hosts reporting parallelism 1, 2, and large (floor holds at 1 and 2; cap holds for large).
- [ ] Fixed constants have no `Settings`-override path; overridable ones fall back to the listed default.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer reads the constants module, confirms each value matches the 12-development table, then runs the clamp tests for parallelism 1, 2, and 64.
