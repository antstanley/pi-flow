# Task 20 — Control surface: RunWorkflow

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/20-control_runworkflow.md](certificates/20-control_runworkflow.md)

**Implements:** [09-control-surface-and-approval.md](../../pi-flow/specs/09-control-surface-and-approval.md) §RunWorkflow contract, §workflow approval, §saved/named workflows, §resume, §control telemetry
**Depends on:** 09, 17, 18, 19
**Produces:** the `RunWorkflow` surface — launch/resume/save, workflow approval (run-once / always-allow / decline), pre-run edit re-gating, saved/named workflows, the resume gate, and control telemetry.
**Pointers:** `core/src/control/`.

## Steps

- [ ] Implement the `RunWorkflow` input/output contract (`script`/`name`/`path`/`args`/`title`/`description`/`resume_run_id`; status `started`/`resumed`/`awaiting_approval`/`declined`/`error`, `task_id`, `run_id`, `summary`, `transcript_dir`, `script_path`, `warning`, `error`); at least one of `script`/`name`/`path` required; `title`/`description` accepted-and-ignored.
- [ ] After gating, run the resolved script via the driver (task 17); build the workflow `ApprovalRequest` (manifest name/description/title/when_to_use, phases, usage warning) and handle run-once / always-allow (rule keyed on name) / decline, emitting `workflow.usage_warning_acknowledged`.
- [ ] Implement pre-run script edit re-gating (replace source, re-enter from gate 3, re-persist under the same `script_path`, no carried-over allow rule).
- [ ] Implement saved/named workflows: save to project/user dir refusing clobber without overwrite (untouched on refusal), emit `workflow.saved`; resolve a name via `WorkflowRegistry` (unknown → gate-3 `resolution_error`).
- [ ] Implement `resume_run_id` (reuse `RunId`, reopen dir, require reference + args match, same-session only → gate-3, still-Running → gate-6) and emit `workflow.launched` / control telemetry.

## Definition of done

- [ ] Each approval outcome yields the right status and rule mutation; an always-allow rule keyed on name pre-allows future invocations regardless of arrival path; the usage-warning decision is recorded in telemetry.
- [ ] An edited script re-enters gating from gate 3 and does not carry over a prior always-allow; `script_path` reflects what runs; save refuses clobber without overwrite and emits `workflow.saved` while routine persistence does not.
- [ ] Cross-session resume fails at gate 3, a still-Running target fails at gate 6, and a successful resume returns status `resumed` with the same `run_id`.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer drives `RunWorkflow` through launch, the three approval outcomes, an edit-and-re-gate, a save (with clobber refusal), and a resume, observing the statuses, rules, and telemetry.
