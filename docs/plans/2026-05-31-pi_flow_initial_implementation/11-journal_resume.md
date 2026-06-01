# Task 11 — Journal, divergence rule, RunRecord, and resume

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/11-journal_resume.md](certificates/11-journal_resume.md)

**Implements:** [07-journal-and-resume.md](../../pi-flow/specs/07-journal-and-resume.md) §RunJournal, §divergence rule, §RunRecord, §run-directory layout, §resume
**Depends on:** 02, 04, 05, 09
**Produces:** the append-only journal replays a cached prefix and diverges at the first changed call; `RunRecord` writes once at terminal status; resume reopens the same run directory.
**Pointers:** `core/src/journal/`.

## Steps

- [ ] Define `JournalEntry` JSONL (de)serialization (`Started {key, agent_id}`, `Completed {+result}`).
- [ ] Implement the append-only writer (`Started` before spawn, `Completed` on settle; never rewrite; files at `RUN_FILE_MODE`).
- [ ] Implement the loader into a completed map (`StepKey` → `AgentResult`) plus prior `Started`, tolerating a truncated final line, at most one result per key.
- [ ] Implement the divergence rule (per-run diverged flag; a cache hit returns the `AgentResult` with a `Cached` event and no spawn; the first miss sets diverged; everything after runs live incl. coincidental later matches).
- [ ] Implement the `RunRecord` snapshot and write-once-at-terminal `record.json` (`created_at` from the host `Clock`, logs bounded by `LOG_BUFFER_CAP`).
- [ ] Implement the run-directory layout (`<session>/workflows/runs/<run_id>/`, `scripts/<slug>-<run_id>.rhai`, `RUN_DIR_MODE`/`RUN_FILE_MODE`) and resume wiring (reuse `RunId`, reopen dir, append the live tail, same-session only).

## Definition of done

- [ ] The divergence-rule replay scenarios hold (3 cached + edit at call 3 → 1–2 cached / 3–5 live; no change → all 5 cached; edit only call 5 → 1–4 cached / 5 live); a coincidental later key match after divergence is not honoured.
- [ ] A truncated trailing journal line is discarded on load; a `Started`-without-`Completed` is kept but not cached; at most one `AgentResult` per `StepKey`.
- [ ] `RunRecord` writes once at terminal status with `created_at` from the host `Clock`; run dirs are `RUN_DIR_MODE` and files `RUN_FILE_MODE`; resume reuses the `RunId` and reopens the same dir.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the divergence-rule scenario tests and the on-disk-mode / append-only test and sees the cached-prefix / live-tail behaviour and the file modes.
