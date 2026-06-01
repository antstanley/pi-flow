# Task 19 — Control surface: gating spine and approval flow

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/19-control_gating.md](certificates/19-control_gating.md)

**Implements:** [09-control-surface-and-approval.md](../../pi-flow/specs/09-control-surface-and-approval.md) §reference resolution, §resolved-script persistence, §ordered gating chain, §shared approval flow
**Depends on:** 04, 06, 11
**Produces:** reference resolution (path>name>inline), unconditional script persistence with `script_path`, the ordered six-gate chain with stable error codes, and the shared name-keyed `PermissionGate` approval flow.
**Pointers:** `core/src/control/`.

## Steps

- [ ] Implement reference resolution by precedence path > name > inline (`SessionStore` for path, `WorkflowRegistry` for name, inline otherwise); losing fields unread.
- [ ] Persist every resolved script to `<session>/workflows/scripts/<slug>-<run_id>.rhai` (`RUN_FILE_MODE`/`RUN_DIR_MODE`), return `script_path`, unconditional of the gating outcome, and not emitting `workflow.saved`.
- [ ] Implement the ordered gate chain (1 `policy_disabled`, 2 `not_enabled_for_session`, 3 `resolution_error`, 4 `invalid_manifest`, 5 `non_deterministic_script`, 6 `resume_still_running`) with first-failing-gate stop and stable codes; enforce `MAX_SCRIPT_BYTES` at gate 3 before parsing; map `ManifestError` to `invalid_manifest`.
- [ ] Implement the shared `PermissionGate` approval flow (`resolve` → Allow proceeds / Deny declined / Ask presents an `ApprovalRequest`), keyed on a name.

## Definition of done

- [ ] The same input always fails on the earliest applicable gate with the matching stable code; an oversized script fails gate 3 before parse; a `ManifestError` maps to `invalid_manifest` (never a panic).
- [ ] Resolution honours path > name > inline with losing fields unread; the resolved script is persisted (and `script_path` returned) even when a downstream gate later fails, at `RUN_FILE_MODE`/`RUN_DIR_MODE`, without emitting `workflow.saved`.
- [ ] The approval flow returns proceed on Allow, declined on Deny, and presents an `ApprovalRequest` on Ask, keyed on the supplied name.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the ordered-gate table test, the precedence test, and the persist-before-gating test and sees the stable codes, the precedence, and the persisted `script_path` on a later gate failure.
