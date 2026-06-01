# Task 21 — Control surface: Agent tool

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/21-control_agent_tool.md](certificates/21-control_agent_tool.md)

**Implements:** [09-control-surface-and-approval.md](../../pi-flow/specs/09-control-surface-and-approval.md) §Agent delegation, §subagent approval, §CRUD + doctor; [13-subagents.md](../../pi-flow/specs/13-subagents.md) §direct-delegation modes
**Depends on:** 09, 12, 14, 19
**Produces:** the `Agent` surface — single/parallel/chain delegation, the background FIFO, subagent approval (combined / per_name), and definition CRUD + doctor.
**Pointers:** `core/src/control/`, `core/src/subagents/`.

## Steps

- [ ] Implement the Agent input contract and action dispatch (delegation single/parallel/chain vs development create/update/delete/get/list/doctor; `approval_granularity` combined default | per_name).
- [ ] Implement delegation: resolve each `definition` by name through the registry (precedence, case-insensitive, re-scanned), drive the `SubagentRunner`; `parallel` honours count/concurrency/isolation; `chain` threads each step's output; bound background by `MAX_BACKGROUND_SUBAGENTS` via a FIFO independent of the workflow `ConcurrencyLimiter`.
- [ ] Implement subagent approval keyed on subagent name (combined: one request listing distinct names, per-name rules on always-allow; per_name: one request per name; pre-allowed names never re-presented).
- [ ] Implement CRUD: create/update (user/project only, refuse clobber without overwrite, reject frontmatter lacking name/description, emit `subagent.definition_saved`), delete (`warn_dangling` reports referencing saved workflows without blocking), get/list, doctor (read-only diagnostics).
- [ ] Emit `subagent.spawned`/`completed`/`failed` pass-through and route write actions through host file-write confirmation.

## Definition of done

- [ ] An unknown definition name yields a gate-3 `resolution_error`; precedence and case-insensitivity hold; `parallel` honours count/concurrency/isolation and `chain` threads outputs; the background FIFO caps at `MAX_BACKGROUND_SUBAGENTS` and never shares a pool with the workflow limiter.
- [ ] Combined approval lists distinct names and adds per-name rules on always-allow; per_name presents one request per name; pre-allowed names are never re-presented; decline yields declined.
- [ ] create/update reject missing name/description and refuse clobber without overwrite; built-in scope is never a write target; delete completes with dangling refs reported under `warn_dangling`; doctor mutates nothing.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer drives the Agent tool through single/parallel/chain delegation, combined vs per_name approval, and CRUD + doctor, observing resolution, the background cap, the approval requests, and the diagnostics.
