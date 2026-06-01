# Done Certificate — Task 15: Primitives: agent, phase, log, args, budget

**Task:** [15-primitives_agent.md](../15-primitives_agent.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 15. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 15) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** `agent` (definition adoption + per-call override + return contract), `phase`, `log`, `args`, and the read-only `budget` handle are script-callable with the documented semantics.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** The prior surfaces this task binds must not regress: task 06's injected-name registration (exactly the eight globals, no host capability) and `AgentOptions` parsing with documented defaults; task 14's runner contract that `agent()` delegates to (`SubagentRequest` construction, structured-return nudge loop, stall watchdog, isolation dispatch, `AgentResult` assembly, `Completed` journaling, skip→unit); task 09's `ProgressEvent` model (`PhaseStarted`, `LogLine`) and the `LOG_BUFFER_CAP`/`PREVIEW_CHARS` ring-buffer and truncation behaviour; task 10's read-only `Budget` handle (`total`/`spent()`/`remaining()`, mutation-free). Task 15 introduces the new `core/src/primitives/` module; no prior task calls into it.

## Obligations

- **O1 — A no-schema `agent()` returns the final text verbatim; a schema `agent()` returns the validated value; a skipped agent yields unit; a top-level bare `agent` error aborts the run via `RunOutcome`.**
  - *Claim:* the `agent(prompt, options)` binding parses `AgentOptions` (accepting an empty `#{}`), delegates the spawn to the task-14 runner, and surfaces the outcome per spec-page-04 §Return value: no `schema` returns the subagent's final text as a string verbatim (no wrapping); `schema` set returns the structured value validated against the schema; a skipped agent yields unit; a `BudgetExceeded`/runner error from a top-level bare `agent()` call (not inside a `parallel`/`pipeline` slot) propagates and aborts the run, with the Run Driver returning a `RunOutcome` carrying the error and no result.
  - *Evidence to collect:* read the `agent` binding under `core/src/primitives/` and confirm the three return shapes and the option-parse path (empty `#{}` accepted). Run `cargo test` and confirm the named tests: (a) a no-schema call against the fake runner returns the runner's final text string unchanged; (b) a schema call returns the validated structured value (not text); (c) a skipped-agent outcome from the runner yields unit; (d) a top-level bare `agent()` whose runner outcome is an error aborts the run and the resulting `RunOutcome` carries the error and no result.
  - *Checks:* resolution — confirm the binding hands the parsed `AgentOptions`/prompt to the task-14 runner entry point and returns the runner's outcome unaltered (text verbatim, validated value, or unit), rather than re-implementing spawn/validation. Trace a no-schema fake outcome through the binding and confirm the returned string is byte-for-byte the runner's final text.
  - *Status:* ☐ unverified

- **O2 — A named definition is adopted then per-call model/schema/isolation/stall_timeout_ms override it; an omitted definition uses the built-in default; label/phase never come from the definition.**
  - *Claim:* when `options.definition` names a registered `SubagentDefinition`, the call adopts that definition's model, tool allowlist, system prompt, context mode, and isolation, then per-call `model`, `schema`, `isolation`, and `stall_timeout_ms` set on the call override the corresponding definition fields; an omitted `definition` uses the built-in default workflow-subagent; `label` and `phase` are always call-local and never sourced from the definition (label defaults to a trimmed prompt preview, phase defaults to the current `phase(title)`).
  - *Evidence to collect:* read the definition-adoption + override path in the `agent` binding under `core/src/primitives/`. Run `cargo test` and confirm the named tests over a fake `SubagentRegistry`/runner: (a) a call naming a definition adopts its model/allowlist/system-prompt/context/isolation; (b) per-call `model`, `schema`, `isolation`, `stall_timeout_ms` each override the named definition's corresponding field; (c) an omitted `definition` resolves to the built-in default workflow-subagent; (d) `label` and `phase` are taken from the call/current-phase and never from the definition even when the definition is named.
  - *Checks:* resolution — confirm `definition` resolution goes through the `SubagentRegistry` surface (task 12) and the resolved request is the one the task-14 runner consumes; confirm the four override fields are applied after adoption and `label`/`phase` are excluded from adoption. Trace the page-04 worked snippet (`definition: "code-reviewer"`, per-call `model`) and confirm the per-call model wins while the allowlist/system-prompt come from the definition.
  - *Status:* ☐ unverified

- **O3 — `phase` makes later agent calls inherit the title and emits `PhaseStarted`; `log` emits a `LogLine` and returns unit; `args` equals the caller input verbatim; the `budget` handle exposes no mutation.**
  - *Claim:* `phase(title)` opens/selects the named progress group, sets the inherited phase so a later `agent()` call without an explicit `phase` option uses `title`, emits one `PhaseStarted` event, and returns unit (a second `phase` with a different title re-selects for subsequent calls); `log(message)` emits one `LogLine` event, returns unit, buffers up to `LOG_BUFFER_CAP`, and previews truncate at `PREVIEW_CHARS`; `args` is injected as the caller's input value verbatim; the `budget` handle exposes only `total`/`spent()`/`remaining()` reads with no mutating member.
  - *Evidence to collect:* read the `phase`, `log`, `args`, and `budget` bindings under `core/src/primitives/`. Run `cargo test` and confirm the named tests: (a) after `phase("execute")` a later `agent()` with no `phase` option carries phase `execute`, and exactly one `PhaseStarted` event is emitted on open; (b) a re-`phase` with a new title switches the inherited phase for subsequent calls; (c) `log(message)` emits exactly one `LogLine`, returns unit, the buffer caps at `LOG_BUFFER_CAP`, and a preview over `PREVIEW_CHARS` is truncated with the ellipsis marker; (d) `args` read inside the script equals the supplied caller input value byte-for-byte; (e) `budget.total`/`spent()`/`remaining()` are readable and there is no member that mutates the budget.
  - *Checks:* resolution — confirm `PhaseStarted`/`LogLine` are emitted through task 09's `ProgressEvent` surface (no new variant) and that `LOG_BUFFER_CAP`/`PREVIEW_CHARS` resolve to task 09/10 named constants (no inline literal); confirm the `budget` binding wraps task 10's read-only `Budget` handle and adds no setter.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the task satisfies the repo baseline: clean stable-Rust build with zero warnings; `#![forbid(unsafe_code)]` holds; typed errors with no `unwrap`/`expect`/`panic` on library paths; every new bound is a named constant (any preview/buffer bound this module references resolves to the task 09/10 constants by name, no inline literal); public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` holds for the crate and that `core/src/primitives/` carries no `unwrap`/`expect`/`panic!` on non-test library paths. Confirm any bound referenced (`LOG_BUFFER_CAP`, `PREVIEW_CHARS`, and any agent/turn default) is referenced by name with no competing inline literal.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs scripts exercising `agent` (with/without schema, skipped), definition override, phase inheritance, `log`, and `budget` reads, and sees each return value and event (Reviewable).**
  - *Claim:* a reviewer can run scripts that exercise `agent` with and without a schema and in the skipped case, definition adoption with a per-call override, phase inheritance into a later agent call, a `log` emission, and `budget` reads, and observe each documented return value (verbatim text / validated value / unit) and each emitted event (`PhaseStarted`, `LogLine`).
  - *Evidence to collect:* run `cargo test` for the primitives module test set (or the reviewer-facing script harness) and observe: the no-schema text-return, schema validated-value, and skipped-unit cases of `agent`; the definition-adoption + per-call-override case; a `phase` followed by a later agent call inheriting the title with one `PhaseStarted`; a `log` call emitting one `LogLine` and returning unit; and `budget.total`/`spent()`/`remaining()` reads returning the expected figures — each return value and event matching the spec-page-04 contract.
  - *Status:* ☐ unverified

## Regression check

- **Task 06 (manifest parser + injected surface).** Trace: after the primitive binding scaffold registers `agent`/`phase`/`log`/`args`/`budget` (with `workflow` absent in a child scope), exactly the eight injected globals still resolve and no clock/RNG/filesystem/network/env/process symbol is registered, and `AgentOptions` still parses with its documented defaults (empty `#{}` valid). ☐ (PRESERVED / REGRESSION)
- **Task 14 (agent runner spawn).** Trace: the `agent` binding delegates to the runner so the task-14 behaviour is unchanged — `SubagentRequest` construction, the structured-return nudge loop, the stall/throttle/respawn watchdog, isolation dispatch, `AgentResult` assembly, and the `Completed` journal entry on settle still occur, and a skipped agent still yields unit, with the binding adding no spawn logic of its own. ☐ (PRESERVED / REGRESSION)
- **Task 09 (observability event model).** Trace: `phase` and `log` emit through the existing `ProgressEvent` `PhaseStarted`/`LogLine` variants (no new variant), the ring buffer still caps at `LOG_BUFFER_CAP` oldest-evicted-first, and `preview`/`label` still truncate at `PREVIEW_CHARS`. ☐ (PRESERVED / REGRESSION)
- **Task 10 (budget handle).** Trace: the `budget` binding exposes task 10's read-only handle unchanged — `total` is number-or-unit, `spent()` reads the meter, `remaining()` is unbounded when `total` is unit else `max(0, total − spent())`, and reading is side-effect-free with no mutating path introduced. ☐ (PRESERVED / REGRESSION)

## Residue

- `parallel` and `pipeline` (the barrier/short-circuit/state-isolation primitives) are task 16; this task binds only `agent`/`phase`/`log`/`args`/`budget` and registers the scaffold for the rest.
- The `workflow` primitive's presence/absence is enforced structurally by scope (task 18 wires it); this task only asserts `workflow` is absent in a child scope as part of the scaffold.
- The Run Driver's `RunOutcome` assembly and top-level error/abort path are owned by task 17; O1 traces the bare-`agent` abort through it but does not own its construction.
- The synchronized accumulator-handle escape hatch (spec-page-04 §State isolation) is an injected host primitive, not part of this task's fixed binding set.
- The 85% core-coverage floor is a task 25 gate, not asserted here.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
