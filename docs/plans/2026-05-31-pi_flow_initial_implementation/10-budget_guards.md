# Task 10 — Budget handle and the two spawn guards

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/10-budget_guards.md](certificates/10-budget_guards.md)

**Implements:** [06-budgets-and-limits.md](../../pi-flow/specs/06-budgets-and-limits.md) (the `Budget` handle, the agent-call cap, the budget guard, error semantics)
**Depends on:** 02, 04, 09
**Produces:** the read-only `budget` global and the two guards (agent-call cap then budget) trip at the exact thresholds, block only new launches, and preserve in-flight work; guard trips emit telemetry once.
**Pointers:** `core/src/budget/`.

## Steps

- [ ] Implement the read-only `Budget` handle (`total` number-or-unit, `spent()`, `remaining()` = unbounded when `total` is unit else `max(0, total − spent())`), reading figures from the `TokenMeter` port, mutation-free.
- [ ] Implement Guard 1 (agent-call cap): a per-run tally counting live launches only (cached replay hits do not advance), raising `AgentCallCapExceeded` when the next launch would exceed `MAX_AGENT_CALLS`, with the unbounded-loop remediation message.
- [ ] Implement Guard 2 (budget): raise `BudgetExceeded` once `spent() >= total`; a no-op when `total` is unit; a hard ceiling with no soft band.
- [ ] Sequence both guards before every spawn in fixed order (cap then budget).
- [ ] Implement block-new-preserve-in-flight (distinct from cancellation), the in-barrier error-to-unit hook, and top-level propagation to a `Failed` `RunOutcome`.
- [ ] Emit `agent_cap_exceeded` / `budget_cap_exceeded` telemetry on trip (once).

## Definition of done

- [ ] The tally increments on live launch only (not cached replay hits); the cap guard raises `AgentCallCapExceeded` exactly when the next launch would exceed `MAX_AGENT_CALLS` and the budget guard raises `BudgetExceeded` exactly when `spent() >= total`; cap is checked before budget on every spawn.
- [ ] `remaining()` is unbounded when `total` is unit and `max(0, total − spent())` otherwise; reading `remaining()` is side-effect-free.
- [ ] A trip blocks new launches while in-flight agents settle and return; a top-level trip yields a `Failed` `RunOutcome` with completed agents counted.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the guard-order, threshold, and block-new-preserve-in-flight tests, including the `while budget.remaining() > 0` with-no-target case stopping at `MAX_AGENT_CALLS`.
