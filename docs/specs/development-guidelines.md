# Development Guidelines

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** Repo-wide

These guidelines govern the Rust implementation of the Pi Flow
extension and any code that ships alongside it. They combine Tiger Style
(assertion-driven, bounded-resource, defensive engineering) with idiomatic
Rust. Read [architecture-principles.md](architecture-principles.md) first: it
defines the hexagonal core/ports/adapters split, the dependency direction, the
determinism principle, and the bounded-resource principle that the rules below
operationalize.

The shared primitive types referenced across pages live in
[canonical-types.schema.json](canonical-types.schema.json). Per-app entity
shapes and concrete constant values live under the per-app spec set; this page
states the rules, not the numbers.

---

## 1. Toolchain

- **Compiler.** Stable Rust only. No nightly-gated features in shipped code. The
  pinned toolchain version is recorded per app in the per-app development page;
  this page does not name a release.
- **Edition.** A single edition across the workspace. Mixed editions are not
  permitted.
- **Formatting.** `rustfmt` with the checked-in `rustfmt.toml`. Formatting is not
  a matter of taste; the formatter is the authority. CI fails on any diff from
  `cargo fmt --check`.
- **Linting.** `cargo clippy --all-targets --all-features` runs with warnings
  denied (`-D warnings`). A lint is either fixed or explicitly allowed with an
  inline `#[allow(...)]` carrying a one-line reason comment. Blanket
  crate-level allows are not used.
- **Build cleanliness.** A clean build emits zero warnings. Dead code, unused
  imports, and unused results are errors, not noise.
- **Dependencies.** New third-party crates require review. Prefer the standard
  library and already-vendored crates. Each dependency is justified in the pull
  request that adds it. Audit advisories are checked in CI; a flagged advisory
  blocks merge until resolved or documented.
- **Reproducibility.** The lockfile is committed and authoritative. Builds are
  reproducible from a clean checkout with no network access beyond the
  registry.

---

## 2. Code style

- **Naming follows the canonical vocabulary.** Types, fields, error codes, event
  names, and primitives use the exact names defined in the domain model
  ([01-domain-model.md](../pi-flow/specs/01-domain-model.md)) and the
  brief. Do not coin a second name for an existing concept. `WorkflowRun`,
  `StepKey`, `RunJournal`, `Budget`, `SubagentRequest`, and the rest are spelled
  one way everywhere.
- **Rust naming conventions.** `UpperCamelCase` for types and traits,
  `snake_case` for functions, fields, and modules, `SCREAMING_SNAKE_CASE` for
  constants. Identifiers are descriptive and complete words. No abbreviations
  that a reader must decode, no single-letter names outside short closures and
  iterator bindings.
- **Module organization mirrors the architecture.** One module per bounded
  responsibility, matching the suggested layout: `manifest`, `script`,
  `sandbox`, `primitives`, `runner`, `driver`, `journal`, `budget`, `control`,
  `observe`, `host`. The `host` module holds only the Host Port traits; the core
  modules depend on those traits, never on a concrete adapter.
- **Explicitness over cleverness.** Prefer a longer, obvious function to a short,
  surprising one. Avoid macro magic, deep generic gymnastics, and trait-level
  indirection that hides control flow. A new reader should be able to follow a
  function top to bottom without jumping through layers.
- **Small functions, single responsibility.** A function does one thing. If it
  needs a section comment to mark its second half, it is two functions.
- **Comments explain why.** Code states what it does; comments state intent,
  invariants, and the reason a non-obvious choice was made. Every Host Port trait
  method carries a doc comment stating its contract and invariants.
- **Visibility is minimal.** Items are private by default. `pub` is deliberate and
  matches a documented surface (the script-facing primitives, the Host Port
  traits, the `RunWorkflow` control surface). Internal helpers stay internal.
- **No `unwrap`/`expect` in library paths.** See section 6. Tests may use them.
- **Ordering of declarations.** Public surface first, then private helpers, then
  tests. Within a file, read top-down from the entry point.

---

## 3. Assertions and defensive coding

Assertions are the load-bearing safety mechanism, not decoration. The core is
written so that a violated invariant fails loudly in debug and is contained in
release rather than silently corrupting a run.

- **Assert preconditions.** Every function validates its arguments before doing
  work. A function that takes a 1-based agent index asserts the index is `>= 1`.
  A function that takes a prompt asserts it is non-empty if the contract requires
  it. Argument validation is the caller's contract made executable.
- **Assert postconditions.** Before returning, assert the result satisfies the
  property the function promises. `compute_step_key` asserts the produced key
  carries the version tag. The budget guard asserts that after a `BudgetExceeded`
  decision, `remaining()` is zero.
- **Assert invariants.** State that must always hold is asserted at the points it
  could be broken. The `RunJournal` is append-only: assert that a newly written
  `JournalEntry` extends, never rewrites, the prior offset. The chained previous
  key advances exactly once per `agent()` call: assert it changed.
- **Assert both positive and negative space.** Assert what must be true AND that
  the forbidden state is absent. When resolving `AgentOptions`, assert the
  resolved model is set (positive) and assert no clock or randomness facility
  leaked into the engine scope (negative). When a run is `Completed`, assert a
  result is present AND assert no `error` is set.
- **A function validates its arguments.** Do not trust callers, even internal
  ones. Validation at the boundary plus assertions inside is the rule, not a
  redundancy to optimize away.
- **Bound every loop.** Every loop has an explicit upper limit known before it
  starts. A loop that drives agent spawns is bounded by `MAX_AGENT_CALLS`. A
  retry loop is bounded by `MAX_STALL_RESPAWNS` or `MAX_STRUCTURED_RETURN_NUDGES`.
  A replay scan is bounded by the journal length. There is no `loop {}` without a
  counter and a hard ceiling; an iteration counter that reaches its bound is a
  fatal condition, asserted in debug and surfaced as a typed error in release.
- **Treat unexpected states as fatal in debug.** An impossible branch is
  `debug_assert!(false, "...")` plus a typed error return, not a silent fallthrough.
  A `match` that the type system cannot prove exhaustive uses an explicit arm that
  asserts and returns an error rather than a permissive `_ => Ok(default)`.
- **Two kinds of assertion.** Use `debug_assert!` for checks that are expensive or
  that only catch programmer error on internal invariants; use `assert!` (always
  on) for checks guarding a security or determinism property whose violation must
  never reach a user — for example, that no script-reachable facility exposes the
  wall clock or randomness. Determinism guards are always-on.
- **Fail closed.** When in doubt, stop the run with a typed error rather than
  proceeding on a guess. A cancelled or over-budget run preserves already-returned
  agent results and stops launching new work; it does not fabricate a result.

---

## 4. Bounded resources

The bounded-resource principle from
[architecture-principles.md](architecture-principles.md) is mandatory here. The
core has no unbounded resource of any kind.

- **No unbounded allocation.** Buffers, strings, arrays, and maps reachable from a
  script are capped. The engine is configured with a maximum string size and a
  maximum array/map size. Inputs are size-checked before they are accepted: a
  script source is rejected past `MAX_SCRIPT_BYTES`.
- **No unbounded queues.** The worker pool draws from a bounded permit pool of
  size `concurrency_limit`; the log buffer is capped at `LOG_BUFFER_CAP` and drops
  or truncates beyond it; previews truncate at `PREVIEW_CHARS`. A queue without a
  capacity is a defect.
- **No unbounded recursion.** The engine is configured with a maximum call and
  expression nesting depth. Workflow nesting is one level deep by construction:
  inside a child workflow the `workflow` primitive is absent. Recursive
  algorithms in Rust carry an explicit depth bound and assert it.
- **Static or configured limits for everything.** Every loop, buffer, queue,
  recursion depth, collection, retry count, and timeout has a named limit. There
  are no magic ad-hoc numbers; each limit is a named constant or a configured
  value read through `Settings`.
- **Meta-rule: concrete values are declared per app.** This page names the limits
  by their logical names (`MAX_AGENT_CALLS`, `DEFAULT_CONCURRENCY`,
  `DEFAULT_STALL_TIMEOUT`, `MAX_STALL_RESPAWNS`, `THROTTLE_BACKOFF`,
  `THROTTLE_OUTPUT_TOKEN_FLOOR`, `MAX_STRUCTURED_RETURN_NUDGES`, `LOG_BUFFER_CAP`,
  `PREVIEW_CHARS`, `STEP_KEY_VERSION`, `MAX_SCRIPT_BYTES`, `RUN_DIR_MODE`,
  `RUN_FILE_MODE`). The concrete numbers live in the per-app development page
  ([12-development.md](../pi-flow/specs/12-development.md)) and, where
  policy-overridable, in `Settings`. Code reads the name; the number lives in one
  place.
- **Limits are enforced at the boundary and re-asserted inside.** A guard checks
  the cap before the resource is acquired; an assertion inside confirms the
  acquired resource is within bounds. See the budget guards in
  [06-budgets-and-limits.md](../pi-flow/specs/06-budgets-and-limits.md).

---

## 5. No unsafe

- **The core forbids `unsafe`.** Each core module carries `#![forbid(unsafe_code)]`.
  The parser, engine/sandbox, primitives, run driver, journal, budget, and
  step-key code contain no `unsafe` blocks. This is checked in CI, not left to
  review.
- **Isolate any required `unsafe` behind an audited boundary.** If a lower layer
  ever needs `unsafe` (for example, in an adapter touching an FFI surface), it is
  confined to a small, separately reviewed module with a safe public wrapper.
  Every `unsafe` block carries a `// SAFETY:` comment that states the invariant
  being upheld and why it holds. The module is `deny(unsafe_op_in_unsafe_fn)`.
- **No `unsafe` to reach for performance.** Bounds checks, reference counting, and
  synchronization primitives stay safe. Performance work that tempts `unsafe` is
  redesigned or escalated, not slipped in.
- **Adapters inherit the same default.** Pi-provided adapters that implement the
  Host Port forbid `unsafe` unless a documented, audited exception applies.

---

## 6. Error handling

- **`Result` with typed errors.** Library functions return `Result<T, E>` where
  `E` is a typed error enum specific to its module. Error enums are defined with a
  derive macro that supplies `Display`, `Error`, and source-chaining; hand-written
  boilerplate is avoided. Each variant maps to a stable, documented condition.
- **Stable error codes on the control surface.** The gating sequence in
  [09-control-surface-and-approval.md](../pi-flow/specs/09-control-surface-and-approval.md)
  produces a distinct, stable error code per failure: policy-disabled,
  not-enabled-for-session, resolution error, invalid manifest, non-deterministic
  script, and resume-target-still-running. The runtime guards
  `AgentCallCapExceeded`, `BudgetExceeded`, and the structured-return failure are
  likewise distinct, named variants. Error identity is part of the contract and
  does not drift.
- **No panics in library code.** The library does not `panic!`, `unwrap`,
  `expect`, index without bounds reasoning, or arithmetic-overflow into a panic on
  any reachable path. Checked or saturating arithmetic guards budget and counter
  math. `debug_assert!` is for catching programmer error in development; it is not
  a substitute for returning a typed error in release.
- **The parser never panics; errors are values.** Manifest parsing returns
  `ParsedScript { manifest, body }` or a `ManifestError`. Parsing and validation
  surfaces are errors-as-values end to end: an invalid manifest, an out-of-range
  size, or a non-deterministic body is a returned error, never a thrown one.
- **Cancellation is cooperative.** A cancellation signal trips the engine progress
  callback to stop further script execution, aborts in-flight agents, and causes
  the driver to return a cancelled `RunOutcome`. Code does not block uninterruptibly;
  long operations poll the cancellation signal at bounded intervals. Already-returned
  agent results are preserved on cancellation.
- **Error context, not error swallowing.** An error crossing a module boundary is
  wrapped with context, not discarded. A `match` arm never silently maps an error
  to a default. The one deliberate exception is the documented error-to-unit rule
  inside `parallel`/`pipeline`: a thunk that errors yields unit in its slot and is
  recorded as a failure in the `RunOutcome`, which is a value-level outcome, not a
  swallowed error.

---

## 7. Testing

The pyramid has the usual two tiers plus two domain-specific kinds and a
fault-injection discipline. All tests are deterministic: no test reads the wall
clock or a random source except through an injected, seeded, or fixed input.

```
                 fault injection (host ports)
              /                                \
   deterministic-replay        property tests (step-key, budget)
        tests                          |
          \                           /
            integration (driver + fakes)
                       |
                    unit tests
```

- **Unit tests.** Each module tests its own logic against fakes for the Host
  Port. Manifest parsing, option canonicalization, the budget guards, the log
  buffer cap, and the divergence rule each have focused unit coverage including
  boundary cases (empty, at-limit, one-past-limit) — the positive and negative
  space.
- **Integration tests.** The run driver is exercised end to end against fake Host
  Port adapters: a fake `SubagentSpawner` returning scripted outcomes, a fake
  `SessionStore` over a temp directory, a fake `TokenMeter`. These verify the
  `RunOutcome` shape, phase progression, and journal writing without a live model.
- **Deterministic-replay tests (domain-specific).** Assert that the same script
  with the same args reproduces the same journal: run a script to completion,
  capture the `RunJournal`, then resume with the same `RunId` and assert every
  prior `agent()` call resolves from the completed map with zero new spawns, and
  that the `StepKey` sequence is identical bit for bit. A companion test changes
  one option mid-script and asserts divergence occurs at exactly the first changed
  key and every subsequent call runs live — including ones that would otherwise
  have matched.
- **Property tests (domain-specific).**
  - _Step-key chain._ For arbitrary sequences of `(prompt, options)` calls, the
    chained `StepKey` sequence is a deterministic function of the prefix:
    permuting outcome-irrelevant fields (`label`, `phase`, `stall_timeout_ms`)
    leaves the keys unchanged, while changing an outcome-relevant field
    (`schema`, `model`, `isolation`, `definition`, `context`) changes that key and every key
    after it. Equal prefixes produce equal key prefixes.
  - _Budget guards._ For arbitrary spend traces, `agent()` raises `BudgetExceeded`
    exactly when `spent() >= total`, never before and never after; `remaining()`
    equals `max(0, total - spent())` when `total` is set and is unbounded when it
    is unset; and the agent-call cap raises `AgentCallCapExceeded` at exactly
    `MAX_AGENT_CALLS`.
- **Fault injection for the host ports.** Each Host Port adapter has a fault-
  injecting fake: a `SubagentSpawner` that stalls, throttles, errors, or returns
  malformed structured output; a `SessionStore` whose writes fail; a `TokenMeter`
  that reports a budget exhausted mid-run. Tests assert the runner respawns up to
  `MAX_STALL_RESPAWNS`, applies one `THROTTLE_BACKOFF` retry on the throttle
  heuristic, nudges up to `MAX_STRUCTURED_RETURN_NUDGES` for a missing structured
  return, and that a write failure surfaces a typed error without losing
  already-journaled entries.
- **Determinism is a test target.** A test asserts the engine exposes no clock,
  randomness, filesystem, network, environment, or process facility to a script:
  a script that attempts any of these fails to compile or run, by value, never by
  leaking the effect.
- **Coverage of the negative space.** Every limit has a test that crosses it and
  asserts the correct typed error. Every "must be absent" invariant has a test
  that confirms its absence.

---

## 8. Version control and repository hygiene

- **Branching.** Work happens on short-lived feature branches off the default
  branch. The default branch stays releasable. Long-lived divergent branches are
  avoided.
- **Commits are small and atomic.** One logical change per commit. A commit
  compiles, passes `cargo fmt --check`, `cargo clippy -D warnings`, and the test
  suite on its own. No commit leaves the tree broken for a later commit to fix.
- **Commit messages.** Imperative subject under ~72 characters, then a body that
  states what changed and why. Reference the spec page or section the change
  implements. Mechanical and behavioral changes go in separate commits.
- **Pull requests are reviewable.** A pull request is scoped to one concern, names
  the spec sections it touches, and includes the tests for the behavior it adds.
  Large mechanical reformatting is split from logic changes.
- **Repository hygiene.** No generated artifacts, secrets, or local config in the
  tree. The lockfile is committed. `.gitignore` covers build output and editor
  state. Run directories, journals, records, transcripts, and persisted scripts
  are runtime artifacts under the host session directory; they are never committed
  and never checked into the repo.
- **No secrets in history.** Tokens, keys, and session contents never enter a
  commit. A secret that lands is rotated, not only removed.

---

## 9. Definition of Done

A change is Done only when all of the following hold:

- [ ] Builds clean on stable Rust with zero warnings.
- [ ] `cargo fmt --check` passes; `cargo clippy --all-targets --all-features -D warnings` passes.
- [ ] The core modules retain `#![forbid(unsafe_code)]`; any new `unsafe` is
      isolated, wrapped, and carries a `// SAFETY:` comment.
- [ ] Public functions validate their arguments and assert pre/postconditions and
      invariants, covering positive and negative space.
- [ ] Every new loop, buffer, queue, and recursion has an explicit, named bound;
      no new magic numbers (limits read through the per-app constants or `Settings`).
- [ ] All error paths return typed errors; no `unwrap`/`expect`/`panic` on a
      reachable library path; parser and validation surfaces remain
      errors-as-values.
- [ ] Cancellation remains cooperative on any new long-running path.
- [ ] Unit and integration tests cover the change, including boundary and
      negative cases.
- [ ] If the change touches the step-key chain, journal, replay, or budget guards:
      the relevant deterministic-replay and property tests are updated and pass.
- [ ] If the change touches a Host Port: the fault-injecting fake and its tests
      are updated.
- [ ] Canonical names are used throughout; no new alias for an existing concept.
- [ ] The relevant spec page is updated in the same change set, and the page and
      the code agree (no drift).
- [ ] The pull request states which spec sections it implements and is small
      enough to review in one sitting.

---

## 10. AI-agent rules

These rules apply to any agent (human-directed or automated) that authors code in
this repository.

- **Small, reviewable changes.** Make the smallest change that satisfies the task.
  Do not bundle unrelated edits. A reviewer must be able to hold the whole change
  in their head.
- **No speculative abstractions.** Add a trait, generic, or layer only when a
  present requirement needs it. Do not build extensibility for a hypothetical
  future. The Host Port traits exist because the hexagonal boundary needs them;
  invent no further indirection without a concrete caller.
- **Keep the spec and code in sync.** The spec is the source of truth. When code
  must diverge from the spec, change the spec in the same change set or stop and
  record the conflict as an open question. Do not let code silently lead the spec
  or the spec silently lead the code.
- **Use canonical names only.** Reuse the exact entity, field, error, and event
  names from the domain model and the brief. Do not coin synonyms.
- **Respect the determinism and bounded-resource principles.** Do not add a clock,
  randomness, network, filesystem, environment, or process facility reachable from
  a script. Do not add an unbounded resource. If a task seems to require one,
  surface it as an open question rather than implementing it.
- **Prefer values over effects.** Express failure as a returned typed error or a
  documented unit-yielding slot, not as a panic or a hidden side effect.
- **Cite the source.** A change references the spec section it implements. An
  assertion or limit cites the principle or constant it enforces.
- **Stop on ambiguity.** When the spec is silent or contradictory, do not guess.
  Record the gap in the page's open questions and ask, rather than inventing a
  fact the brief does not contain.

---

## Assumptions and open questions

**Assumptions**

- Every app under this repo is implemented in Rust and shares one workspace,
  toolchain pin, `rustfmt.toml`, and clippy configuration.
- CI can enforce `cargo fmt --check`, clippy with denied warnings, the test
  suite, and a dependency-advisory check on every pull request.
- The embedded engine supports configuring maximum operations, call and
  expression nesting depth, maximum string size, maximum array/map size, and a
  periodic progress callback, as required by
  [03-execution-engine.md](../pi-flow/specs/03-execution-engine.md).
- A derive-based error library is available for typed error enums with `Display`,
  `Error`, and source chaining.
- A property-testing facility and a fault-injection pattern over the Host Port
  fakes are available to the test suite.

**Decisions**

- _Warnings are errors._ **Clippy and the compiler run with warnings denied.** A
  clean build with zero warnings keeps the negative space (dead code, unused
  results) from accumulating, which is cheaper than periodic cleanup and matches
  the fail-closed stance.
- _Determinism guards are always-on assertions._ **Checks that no clock or
  randomness facility is reachable use `assert!`, not `debug_assert!`.** The
  soundness of replay depends on determinism, so its guard runs in release as well
  as debug.
- _Concrete limit values live in one place._ **This page names limits logically;
  the numbers live in the per-app development page and `Settings`.** One source for
  each number prevents the same limit being spelled two ways across pages and code.
- _Errors-as-values for parsing and validation._ **The manifest parser and the
  gating checks return errors, never panic.** This makes invalid input a normal,
  testable outcome and keeps the control surface contract stable.
- _Spec and code change together._ **A code change that alters behavior updates its
  spec page in the same change set.** Synchronized change is the only way to keep
  the spec authoritative over time.

**Open questions**

- The concrete coverage threshold (if any) the Definition of Done enforces is not
  fixed here; it is left to the per-app development page
  ([12-development.md](../pi-flow/specs/12-development.md)).
- Whether the repo adopts a merge-queue or a rebase-and-fast-forward policy for the
  default branch is unspecified by the brief and left to the per-app page.
