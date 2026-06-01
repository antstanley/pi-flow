# Done Certificate — Task 03: Canonical domain types and schema conformance

**Task:** [03-domain_types.md](../03-domain_types.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 03. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 03) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** Every canonical entity exists as a serde type that round-trips and whose serialized form validates against the matching `$def` in `canonical-types.schema.json`.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** This task introduces a new domain/types module under `core/src/`; it extends the substrate from its `Depends on` (01, 02): the crate-skeleton's `#![forbid(unsafe_code)]`, the 13-module roster, and the `host`/`control`-only public surface from Task 01, and the named-constants module from Task 02 (`STEP_KEY_VERSION`, `LOG_BUFFER_CAP`, and the other bounds). Those must continue to hold — the new types add no second public module and reuse Task 02 constants by name rather than reintroducing literals.

## Obligations

- **O1 — Every entity serde-round-trips and its serialized form validates against the matching `$def` (with `additionalProperties:false` and `NonEmptyString` rejecting empty).**
  - *Claim:* each global primitive newtype (`RunId`, `Timestamp`, `Millis`, `TokenCount`, `NonEmptyString`, `Bytes`, `ErrorEnvelope`) and each canonical entity/enum (`WorkflowManifest`, `PhaseSpec`, `ParsedScript`, `AgentOptions`, `AgentResult`, `RunRecord`, `SubagentRequest`, `SubagentOutcome`, `ApprovalRequest`, `RunStatus`, `IsolationBackend`/`IsolationMode`, `ContextMode`, `SubagentScope`, `ApprovalDecision`, `PhaseKind`, `AgentState`, `ScriptValue`, `StepKey`, `JournalEntry`, `Budget`) serializes, validates against its `$def`, and deserializes back to an equal value; `NonEmptyString` rejects the empty string; unknown fields are denied.
  - *Evidence to collect:* read the domain/types module under `core/src/` (the module named in the task Pointers) and confirm each listed type is defined with serde derives and `#[serde(deny_unknown_fields)]` (or equivalent denial); run the schema-conformance test suite added in Task 03 Step 6 (e.g. `cargo test` for the domain/types schema-conformance tests) and observe every entity's serialized form validating against its `$def` in `docs/pi-flow/specs/canonical-types.schema.json` (entities) and `docs/specs/canonical-types.schema.json` (shared primitives by URN), the round-trip equality assertions passing, and the `NonEmptyString`-empty case rejected.
  - *Checks:* the entity `$def`s carry `additionalProperties:false` in the sidecar; confirm the serialized form omits no required field and that a serialized instance with an extra field fails validation (deserialization is rejected by `deny_unknown_fields`).
  - *Status:* ☐ unverified

- **O2 — The `IsolationMode` external tagging (bare `"None"` vs `{"Workspace": backend}`) and the `StepKey` `v<version>:<digest>` codec round-trip both directions.**
  - *Claim:* `IsolationMode::None` serializes to the bare string `"None"` and `IsolationMode::Workspace(backend)` serializes to `{"Workspace": <backend>}`, each deserializing back to the same variant; and `StepKey {version, digest}` encodes to the string `v<version>:<digest>` and parses back to an equal `StepKey`, using `STEP_KEY_VERSION` from the Task 02 constants module for the version field.
  - *Evidence to collect:* run the `IsolationMode` tagging round-trip test and the `StepKey` codec round-trip test in the domain/types module and observe both directions (value→string→value and string→value→string) producing equal results; read the `IsolationMode` `$def` (sidecar `$defs/IsolationMode`, near line 84) to confirm the external-tagging shape, and confirm the `StepKey` `version` constant resolves to `STEP_KEY_VERSION` rather than a literal `1`.
  - *Checks:* trace one `Workspace` value through serialize then deserialize and one `None` value likewise; trace one `StepKey` through encode then parse; confirm the codec rejects a malformed string (missing `v`, missing `:`, or non-numeric version).
  - *Status:* ☐ unverified

- **O3 — The `RunStatus` transition table is enumerated and asserts terminal states never transition and resume is refused while Running; `JournalEntry` enforces result required iff `kind == Completed`.**
  - *Claim:* the `RunStatus` transition function makes Running the only non-terminal state, holds terminal states fixed (no outgoing transition), and refuses resume while a run is Running; `JournalEntry` requires a result field present exactly when `kind == Completed` and absent when `kind == Started`.
  - *Evidence to collect:* run the lifecycle transition test for `RunStatus` and observe each legal transition accepted and each terminal-state and Running-resume transition rejected; run the `JournalEntry` validity test and observe a `Completed` entry without a result rejected and a `Started` entry with a result rejected, while the two valid shapes are accepted. Cross-check the `JournalEntry` `$def` (sidecar, near line 238) and `RunStatus` `$def` (near line 226) for the enumerated states.
  - *Checks:* trace the transition function for at least one terminal state (assert no transition leaves it) and for the Running→resume case (assert refusal); confirm the result-required-iff-Completed rule is enforced at the type or constructor level, not only by test.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the new domain/types code satisfies the repo baseline: clean stable-Rust build with zero warnings, formatting and lint clean, no unsafe, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all green, including the Task 03 schema-conformance and lifecycle suites), `cargo fmt --check` (no diff), and `cargo clippy --all-targets --all-features -D warnings` (no warnings); confirm `#![forbid(unsafe_code)]` is present on the module(s) this task adds; grep the new domain/types sources for `unwrap(`, `expect(`, and `panic!` on library paths and confirm none on non-test paths; confirm any new bound (e.g. the `StepKey` version) references the Task 02 constants module by name rather than an inline literal.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the schema-conformance suite and the lifecycle transition test and sees every entity validate against `canonical-types.schema.json` and every illegal transition rejected (Reviewable).**
  - *Claim:* a reviewer can run the schema-conformance suite and the lifecycle transition test and observe every canonical entity validating against its `$def` in `canonical-types.schema.json` and every illegal `RunStatus` transition rejected.
  - *Evidence to collect:* run the schema-conformance suite and the lifecycle transition test (e.g. `cargo test` scoped to the domain/types tests) and observe the full pass output: each entity reported validating against its `$def`, and each illegal transition reported rejected. Record the command run and the observed pass/fail summary.
  - *Status:* ☐ unverified

## Regression check

- **Task 01 (crate skeleton) — public-surface and layering guard.** Trace that adding the domain/types module keeps `host` and `control` as the only `pub` modules and introduces no forbidden cross-module edge: run the Task 01 public-surface and layering tests after the new module lands. Outcome: ☐ (PRESERVED / REGRESSION).
- **Task 02 (named constants) — single-definition rule.** Trace that the `StepKey` version and any other bound used by the new types reference the Task 02 constants by name: run the Task 02 no-competing-literal test and confirm it still passes with the domain/types module present. Outcome: ☐ (PRESERVED / REGRESSION).

## Residue

- `ScriptValue` boundary-union edge cases (unit-as-absence vs explicit null distinction, integer vs number coercion, nested map/array depth) are exercised by the round-trip suite under O1 but have no dedicated DoD item; deeper boundary-coercion property testing is downstream (Task 05 canonicalization, Task 06 manifest parser).
- The manifest parser (Task 06), step-key derivation (Task 05), and journal/resume (Task 11) consume these shapes; their behavioural correctness is out of scope here — this task certifies shape conformance and lifecycle/codec validity only.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
