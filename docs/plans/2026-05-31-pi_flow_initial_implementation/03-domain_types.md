# Task 03 — Canonical domain types and schema conformance

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/03-domain_types.md](certificates/03-domain_types.md)

**Implements:** [01-domain-model.md](../../pi-flow/specs/01-domain-model.md) (entities, identifiers, lifecycle); [canonical-types.schema.json](../../pi-flow/specs/canonical-types.schema.json) (per-app sidecar) and [the global sidecar](../../specs/canonical-types.schema.json) (shared primitives)
**Depends on:** 01, 02
**Produces:** every canonical entity exists as a serde type that round-trips and whose serialized form validates against the matching `$def` in `canonical-types.schema.json`.
**Pointers:** `core/src/` domain/types module; `canonical-types.schema.json` sidecars.

## Steps

- [ ] Define the global primitive newtypes (`RunId`, `Timestamp`, `Millis`, `TokenCount`, `NonEmptyString`, `Bytes`, `ErrorEnvelope`) with serde, `NonEmptyString` rejecting empty.
- [ ] Define the canonical entities and enums from the sidecar (`WorkflowManifest`, `PhaseSpec`, `ParsedScript`, `AgentOptions`, `AgentResult`, `RunRecord`, `SubagentRequest`, `SubagentOutcome`, `ApprovalRequest`, `RunStatus`, `IsolationBackend`/`IsolationMode`, `ContextMode`, `SubagentScope`, `ApprovalDecision`, `PhaseKind`, `AgentState`) denying unknown fields.
- [ ] Define `ScriptValue` as the boundary value union (unit/null, bool, integer, number, string, array, map), unit as absence/null.
- [ ] Define `StepKey {version, digest}` with `STEP_KEY_VERSION` and the `v<version>:<digest>` string codec, `JournalEntry` (`Started`|`Completed`, result required iff `Completed`), and the read-only `Budget` snapshot shape.
- [ ] Encode the `RunStatus` transition function (Running the only non-terminal; terminal states never transition; resume refused while Running).
- [ ] Add schema-conformance tests: serialize each entity, validate against its `$def`, and assert required-field omission and unknown-field presence are rejected.

## Definition of done

- [ ] Every entity serde-round-trips and its serialized form validates against the matching `$def` (with `additionalProperties:false` and `NonEmptyString` rejecting empty).
- [ ] The `IsolationMode` external tagging (bare `"None"` vs `{"Workspace": backend}`) and the `StepKey` `v<version>:<digest>` codec round-trip both directions.
- [ ] The `RunStatus` transition table is enumerated and asserts terminal states never transition and resume is refused while Running; `JournalEntry` enforces result required iff `kind == Completed`.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the schema-conformance suite and the lifecycle transition test and sees every entity validate against `canonical-types.schema.json` and every illegal transition rejected.
