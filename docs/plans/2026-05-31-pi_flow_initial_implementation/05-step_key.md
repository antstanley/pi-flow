# Task 05 — StepKey derivation and option canonicalization

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/05-step_key.md](certificates/05-step_key.md)

**Implements:** [07-journal-and-resume.md](../../pi-flow/specs/07-journal-and-resume.md) §StepKey, §option canonicalization (the whitelist), §`compute_step_key`
**Depends on:** 03
**Produces:** `compute_step_key` chains deterministically over (previous key, prompt, canonicalized options); the canonicalization whitelist is property-proven.
**Pointers:** `core/src/journal/` (step-key + canonicalization).

## Steps

- [ ] Implement option canonicalization keeping only `{schema, model, isolation, definition, context}`, dropping `label`/`phase`/`stall_timeout_ms`, sorting keys, and serializing with no map-order or whitespace dependence.
- [ ] Implement `compute_step_key` hashing exactly three ordered inputs (previous `StepKey` or the empty seed, prompt, `canon(options)`) with SHA-256, assembling `StepKey { STEP_KEY_VERSION, digest }`.
- [ ] Thread a running previous-key value that starts at the empty seed and advances to each computed key.
- [ ] Add property tests for the five key properties (same prefix → same key; whitelisted-field change → key changes; non-whitelisted-field change → key unchanged; position-n change perturbs keys n..end; map key order irrelevant).

## Definition of done

- [ ] The five `compute_step_key` properties hold under generated inputs (stable for same prefix; changes on `{schema, model, isolation, definition, context}`; stable on `{label, phase, stall_timeout_ms}`; earlier-call change propagates; key-order irrelevant).
- [ ] Canonical serialization is byte-stable regardless of input field order.
- [ ] The first call hashes the empty seed and chaining advances exactly once per call (asserted).
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the `compute_step_key` property suite and sees all five properties pass, including whitelist invariance and chain propagation.
