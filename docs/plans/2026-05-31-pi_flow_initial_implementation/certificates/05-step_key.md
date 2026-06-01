# Done Certificate — Task 05: StepKey derivation and option canonicalization

**Task:** [05-step_key.md](../05-step_key.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 05. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 05) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** `compute_step_key` chains deterministically over (previous key, prompt, canonicalized options), and the canonicalization whitelist is property-proven.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 05 extends Task 03 (domain types). The prior behaviour that must not break: the `StepKey { version, digest }` type and its `v<version>:<digest>` string codec, the `AgentOptions` shape (with its `{schema, model, isolation, definition, label, phase, stall_timeout_ms}` fields), and `STEP_KEY_VERSION`, all defined in Task 03 and consumed unchanged here. No code outside `core/src/journal/` is modified.

## Obligations

- **O1 — The five `compute_step_key` properties hold under generated inputs.**
  - *Claim:* over generated inputs, `compute_step_key` is stable for the same prefix; the key changes when any of `{schema, model, isolation, definition, context}` changes; the key is stable when any of `{label, phase, stall_timeout_ms}` changes; an earlier-call change propagates to that call and every later key; and key changes are independent of map-key order.
  - *Evidence to collect:* run the property suite in `core/src/journal/` (the step-key + canonicalization module) covering the five named properties; expect every property to pass with no shrunk counterexample. Read the module to confirm each of the five properties is a distinct generated test, not a single fixed example.
  - *Checks:* trace one generated case end to end — confirm a change to a whitelisted field (e.g. `model`) yields a different `digest` and a change to a non-whitelisted field (e.g. `label`) yields the identical `digest`, using the same previous key and prompt.
  - *Status:* ☐ unverified

- **O2 — Canonical serialization is byte-stable regardless of input field order.**
  - *Claim:* the canonicalization keeps only `{schema, model, isolation, definition, context}`, drops `{label, phase, stall_timeout_ms}`, sorts remaining keys, and serializes with no map-iteration-order or incidental-whitespace dependence, so two option objects differing only in field/map order produce byte-identical canonical bytes.
  - *Evidence to collect:* read the canonicalization function in `core/src/journal/` and confirm the whitelist set, the drop set, the key-sort, and the deterministic serializer. Run the property test that feeds the same logical options in shuffled map-key order and asserts the canonical byte output is equal.
  - *Checks:* trace two option inputs that are equal as maps but constructed in different insertion order through `canon(options)`; confirm the produced bytes are equal.
  - *Status:* ☐ unverified

- **O3 — The first call hashes the empty seed and chaining advances exactly once per call.**
  - *Claim:* the running previous-key value starts at the empty seed; the first `compute_step_key` hashes that seed (not a prior key); after each call the previous key is set to that call's computed key, advancing exactly once per call.
  - *Evidence to collect:* read the threading logic in `core/src/journal/` that maintains the running previous key. Run the test that asserts the first call hashes the empty seed and that the previous-key value advances exactly once per call (one advance per `agent()` call, no skipped or doubled advance).
  - *Checks:* trace a two-call sequence — confirm call 1's input (1) is the empty seed and call 2's input (1) is call 1's computed `StepKey`, hashing exactly the three ordered inputs (previous key, prompt, `canon(options)`) with SHA-256 into `StepKey { STEP_KEY_VERSION, digest }`.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the work meets the repo baseline — clean stable-Rust build with zero warnings, no `unsafe`, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in effect for the crate. Read `core/src/journal/` to confirm no `unwrap`/`expect`/`panic` on library paths, that any new bound (e.g. the canonical serialization limits or hash framing) is a named constant rather than a literal, and that the public `compute_step_key` and canonicalization functions assert pre/postconditions over both positive and negative space.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the `compute_step_key` property suite and sees all five properties pass, including whitelist invariance and chain propagation (Reviewable).**
  - *Claim:* a reviewer can run the step-key property suite and observe all five properties pass, including whitelist invariance (non-whitelisted-field changes leave the key unchanged) and chain propagation (a position-n change perturbs keys n..end).
  - *Evidence to collect:* run the named property suite for `core/src/journal/` step-key derivation (e.g. `cargo test` filtered to the step-key property tests) and observe the five property tests reported as passing, with the whitelist-invariance and chain-propagation properties named among them.
  - *Status:* ☐ unverified

## Regression check

Task 05 depends on Task 03 (domain types). Trace one downstream behaviour from Task 03: serialize a `StepKey` produced by `compute_step_key` and confirm it still round-trips through the `v<version>:<digest>` string codec defined in Task 03, and that `version` equals `STEP_KEY_VERSION`. Outcome: ☐ (PRESERVED / REGRESSION).

## Residue

- The spec resolves `context` from the named `SubagentDefinition` (there is no `context` field on `AgentOptions`); whether the canonicalization input here receives the resolved `ContextMode` or only the `definition` name is a wiring detail this task's whitelist proof should exercise but the journal consumer (Task 11) and runner (Task 13) ultimately depend on.
- Empty-seed representation (the exact bytes hashed for the first call) is an internal detail not pinned by the DoD; a divergence in that constant would not be caught by the five properties alone.
- Cross-version behaviour (a `STEP_KEY_VERSION` bump) is out of scope here; only the current version is exercised.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
