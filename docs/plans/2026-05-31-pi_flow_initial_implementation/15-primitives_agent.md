# Task 15 — Primitives: agent, phase, log, args, budget

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/15-primitives_agent.md](certificates/15-primitives_agent.md)

**Implements:** [04-orchestration-primitives.md](../../pi-flow/specs/04-orchestration-primitives.md) §agent, §definition adoption + per-call override, §phase, §log, §args, §budget
**Depends on:** 06, 09, 10, 14
**Produces:** `agent` (definition adoption + per-call override + return contract), `phase`, `log`, `args`, and the read-only `budget` handle are script-callable with the documented semantics.
**Pointers:** `core/src/primitives/`.

## Steps

- [ ] Register the primitive binding scaffold (the eight names; `workflow` absent in a child scope).
- [ ] Implement `agent(prompt, options)`: parse `AgentOptions` (accept empty `#{}`), default label/phase, delegate to the runner, and return final text (no schema) / validated value (schema) / unit (skipped).
- [ ] Wire definition adoption + per-call override (model/schema/isolation/stall_timeout_ms override the definition; label/phase stay call-local; an omitted definition uses the built-in default).
- [ ] Implement `phase(title)` (open/select a group, set the inherited phase, emit `PhaseStarted`, return unit) and `log(message)` (emit one `LogLine`, return unit, buffer to `LOG_BUFFER_CAP`, preview at `PREVIEW_CHARS`).
- [ ] Inject `args` verbatim and expose the read-only `budget` handle (`total`/`spent()`/`remaining()`, no mutation).

## Definition of done

- [ ] A no-schema `agent()` returns the final text verbatim; a schema `agent()` returns the validated value; a skipped agent yields unit; a top-level bare `agent` error aborts the run via `RunOutcome`.
- [ ] A named definition is adopted then per-call model/schema/isolation/stall_timeout_ms override it; an omitted definition uses the built-in default; label/phase never come from the definition.
- [ ] `phase` makes later agent calls inherit the title and emits `PhaseStarted`; `log` emits a `LogLine` and returns unit; `args` equals the caller input verbatim; the `budget` handle exposes no mutation.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs scripts exercising `agent` (with/without schema, skipped), definition override, phase inheritance, `log`, and `budget` reads, and sees each return value and event.
