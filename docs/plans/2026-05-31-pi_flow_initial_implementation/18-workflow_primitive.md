# Task 18 — workflow() primitive: inline child runs

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/18-workflow_primitive.md](certificates/18-workflow_primitive.md)

**Implements:** [04-orchestration-primitives.md](../../pi-flow/specs/04-orchestration-primitives.md) §workflow, §single-level nesting by absence; [architecture-principles.md](../../specs/architecture-principles.md) §8
**Depends on:** 04, 17
**Produces:** `workflow(reference, args)` runs a child inline one level deep, sharing the parent's pool, agent counter, budget, and cancellation; the `workflow` primitive is absent in the child scope.
**Pointers:** `core/src/primitives/`, `core/src/driver/`.

## Steps

- [ ] Resolve the reference through the `WorkflowRegistry` port and run the child inline via the driver, passing `args` verbatim and returning the child's single return value.
- [ ] Share the parent's concurrency permit pool, the run-wide agent counter (against `MAX_AGENT_CALLS`), the cancellation signal, and the token budget.
- [ ] Ensure run totals (`agent_count`, `total_tokens`) include child work and `budget.remaining()` reflects parent + child spend.
- [ ] Make the `workflow` primitive absent from the child scope so a nested reference fails to resolve (structural single-level nesting, no depth counter).

## Definition of done

- [ ] A child receives `args` verbatim and the call returns the child's return value; child closures draw from the same permit pool and child `agent()` calls advance the same index/count against `MAX_AGENT_CALLS`.
- [ ] Cancelling the run cancels the child; child spend counts against the same budget; run totals include child work.
- [ ] `workflow` is absent in the child scope so a nested `workflow` reference fails to resolve.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs a parent script calling `workflow()` and confirms the child runs inline, shares budget/counter, and that a `workflow` call inside the child fails to resolve.
