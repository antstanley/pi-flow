# Done Certificate — Task 11: Journal, divergence rule, RunRecord, and resume

**Task:** [11-journal_resume.md](../11-journal_resume.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 11. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 11) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The append-only journal replays a cached prefix and diverges at the first changed call; `RunRecord` writes once at terminal status; resume reopens the same run directory.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 11 builds a new module `core/src/journal/` on prior tasks and must not regress them. From Task 05: `compute_step_key` still chains deterministically (the threaded previous key advances once per call, the empty seed seeds the first call) and the `StepKey` `v<version>:<digest>` string codec round-trips with `version == STEP_KEY_VERSION`. From Task 02: every bound used here (`LOG_BUFFER_CAP`, `RUN_DIR_MODE`, `RUN_FILE_MODE`, `STEP_KEY_VERSION`) resolves by name with no competing inline literal. From Task 04: the `Clock` and `SessionStore` ports are consumed as `Arc<dyn Trait>` and errors stay values across the boundary. From Task 09: the `Cached` `AgentStateChanged` progress event is reused (no new variant) and emission stays fire-and-forget.

## Obligations

- **O1 — The divergence-rule replay scenarios hold and a coincidental later key match after divergence is not honoured.**
  - *Claim:* with the journal holding `Completed` entries for calls 1–3 and the body edited so call 3's key changes, calls 1–2 replay cached and calls 3–5 run live; with no change all 5 keys hit and replay cached; with only call 5 edited calls 1–4 replay cached and call 5 runs live; once `diverged` is set, a later call whose key coincidentally matches a cached entry still runs live and is not served from the completed map.
  - *Evidence to collect:* read the divergence-rule implementation in `core/src/journal/` (the per-run `diverged` flag, the completed-map lookup gated on `!diverged`, the "first miss sets diverged" branch, and the "already diverged runs live" branch). Run the divergence-rule scenario tests in `core/src/journal/` and expect: edit-at-3 → calls 1–2 served from cache with zero spawns and 3–5 live; no-change → all 5 served from cache with zero spawns; edit-at-5 → 1–4 cached and 5 live; and the coincidental-later-match case → the matching later key is spawned live, not served from cache.
  - *Checks:* resolution — confirm a cache hit while `!diverged` returns the cached `AgentResult` with a `Cached` progress event (the Task 09 `AgentStateChanged` state) and no spawn, and that the threaded previous key advances to the hit key. Trace the edit-at-3 case: confirm `diverged` is false through calls 1–2, becomes true at the first miss on call 3, and that calls 4–5 take the already-diverged live branch even if call 4's recomputed key would otherwise collide with a cached entry.
  - *Status:* ☐ unverified

- **O2 — A truncated trailing line is discarded on load; a `Started`-without-`Completed` is kept but not cached; at most one `AgentResult` per `StepKey`.**
  - *Claim:* the loader rebuilds the completed map (`StepKey` → `AgentResult`) from `Completed` lines plus the set of prior `Started` entries; a partially written final JSONL line is dropped rather than failing the load; a `Started` with no matching `Completed` is retained as a prior-attempt record but contributes no cached result; and the completed map holds at most one `AgentResult` per `StepKey`.
  - *Evidence to collect:* read the loader in `core/src/journal/` and confirm it parses line by line into a completed map and a prior-`Started` set, tolerates a truncated final line, and never inserts a second `AgentResult` for an existing key. Run the loader tests in `core/src/journal/` and expect: a journal whose last line is truncated loads the valid prefix and discards the partial line (no parse error surfaces as a failed load); a `Started`-only key appears in the prior-`Started` set but not in the completed map; and a duplicate `Completed` for one `StepKey` resolves to a single map entry.
  - *Checks:* resolution — confirm the truncated-line tolerance discards only the trailing partial line and keeps every complete preceding line, and that the discard path returns a value (no `unwrap`/`expect`/`panic`).
  - *Status:* ☐ unverified

- **O3 — `RunRecord` writes once at terminal status with `created_at` from the host `Clock`; run dirs are `RUN_DIR_MODE` and files `RUN_FILE_MODE`; resume reuses the `RunId` and reopens the same dir.**
  - *Claim:* `record.json` is written exactly once when the run reaches a terminal status (`Completed`, `Failed`, or `Cancelled`), not appended; `created_at` is stamped from the host `Clock` (Task 04), not from inside the sandbox; `logs` are bounded by `LOG_BUFFER_CAP`; the run directory `<session>/workflows/runs/<run_id>/` is created with `RUN_DIR_MODE` and its files (`journal.jsonl`, `record.json`, the persisted `scripts/<slug>-<run_id>.rhai`) with `RUN_FILE_MODE`; and resume reuses the supplied `RunId` to reopen the same `<run_id>` directory and append the live tail to the existing `journal.jsonl` (same-session only).
  - *Evidence to collect:* read the `RunRecord` snapshot writer and the run-directory layout/resume wiring in `core/src/journal/`. Confirm the snapshot is written once at terminal status (not per event), that `created_at` is read from the injected `Clock` port, and that `logs` are bounded by the named `LOG_BUFFER_CAP` constant. Run the on-disk-mode / append-only test in `core/src/journal/` and expect the run directory mode equals `RUN_DIR_MODE` and the journal/record/script file modes equal `RUN_FILE_MODE`. Run the resume test and expect it to reuse the supplied `RunId`, reopen the same directory, and append rather than truncate the existing journal.
  - *Checks:* resolution — confirm `RUN_DIR_MODE`, `RUN_FILE_MODE`, `LOG_BUFFER_CAP`, and `STEP_KEY_VERSION` are referenced by their Task 02 names with no inline literal, and `created_at` comes from `Clock` (Task 04) rather than a direct wall-clock read. Trace one terminal-status transition and confirm the record-write side effect fires exactly once.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the work meets the repo baseline — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* from the repo development guidelines, run and confirm each passes: `cargo test` (all pass), `cargo fmt --check` (clean), `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in effect for the `core/src/journal/` module. Read `core/src/journal/` to confirm no `unwrap`/`expect`/`panic` on library paths (including the load and truncated-line paths), that every new bound is a Task 02 named constant rather than a literal, and that the public journal/loader/record functions assert pre/postconditions over both positive and negative space (e.g. at-most-one-result-per-key, write-once-at-terminal).
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the divergence-rule scenario tests and the on-disk-mode / append-only test and sees the cached-prefix / live-tail behaviour and the file modes (Reviewable).**
  - *Claim:* a reviewer can run the divergence-rule scenario tests and the on-disk-mode / append-only test and observe the cached prefix replaying with zero spawns, the live tail spawning and appending after the divergence point, and the run directory and files carrying `RUN_DIR_MODE` / `RUN_FILE_MODE`.
  - *Evidence to collect:* run the divergence-rule scenario tests and the on-disk-mode / append-only test for `core/src/journal/` (for example `cargo test` filtered to those test names) and observe the cached-prefix / live-tail outcomes (edit-at-3, no-change, edit-at-5, coincidental-later-match) passing and the directory/file modes reported as `RUN_DIR_MODE` and `RUN_FILE_MODE`.
  - *Status:* ☐ unverified

## Regression check

- **Task 05 (StepKey derivation).** Trace: the journal threads the running previous key through the re-run so the recomputed key sequence matches the journaled keys for an unchanged prefix — confirm `compute_step_key` still advances exactly once per call and the first call hashes the empty seed when driven by the divergence loop, and that the journaled `StepKey` still round-trips its `v<version>:<digest>` codec with `version == STEP_KEY_VERSION`. ☐ (PRESERVED / REGRESSION)
- **Task 02 (named constants).** Trace: consuming `LOG_BUFFER_CAP`, `RUN_DIR_MODE`, `RUN_FILE_MODE`, and `STEP_KEY_VERSION` here does not introduce a competing inline literal — each is referenced by its Task 02 name and the no-competing-literal test still passes. ☐ (PRESERVED / REGRESSION)
- **Task 04 (Host Port + fakes).** Trace: `Clock` and `SessionStore` are consumed as `Arc<dyn Trait>` and errors remain values across the boundary — confirm the layering guard still holds (no port reachable from the sandbox) and that a `SessionStore`/`Clock` fault surfaces as a typed value, not a panic, on the journal paths. ☐ (PRESERVED / REGRESSION)
- **Task 09 (observability).** Trace: a cache hit reuses the existing five-state `AgentStateChanged` `Cached` progress event with no new variant, and the emission stays fire-and-forget — confirm a slow/absent `Telemetry` fake does not block or fail replay. ☐ (PRESERVED / REGRESSION)

## Residue

- The `agent()` lookup that consults the journal and threads the previous key is specified in the agent runner (tasks 13/14); this task proves the journal/divergence machinery in isolation against fakes, and the live-spawn side of the tail (nudge/stall/throttle/respawn) is exercised there, not here.
- The "cannot resume an in-flight run" gate and the `resume_run_id` I/O contract live on the control surface (task 19/20); same-session reopen is exercised here, but the in-flight gating failure is not this task's DoD.
- The filesystem is assumed to honour the requested `RUN_DIR_MODE` / `RUN_FILE_MODE`; the extension requests these modes and does not verify them post-hoc, so platforms that ignore mode bits are out of scope.
- SHA-256 collision-freedom is assumed; a key collision between distinct histories is not defended against beyond the chaining design.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
