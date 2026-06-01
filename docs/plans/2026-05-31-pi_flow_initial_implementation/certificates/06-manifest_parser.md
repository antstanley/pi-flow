# Done Certificate — Task 06: Manifest parser and script-contract surface

**Task:** [06-manifest_parser.md](../06-manifest_parser.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 06. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 06) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** A script parses to `ParsedScript` or a typed `ManifestError`; exactly the eight injected names register and nothing else; the admitted Rhai subset is enforced.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 06 builds the new `core/src/manifest/` and `core/src/script/` modules and consumes only prior-task surface. It must not break: the named-constant single-source-of-truth from Task 02 (`MAX_SCRIPT_BYTES`, `DEFAULT_STALL_TIMEOUT` referenced by `AgentOptions`), and the canonical serde types from Task 03 (`ParsedScript`, `WorkflowManifest`, `PhaseSpec`, `AgentOptions`, `IsolationMode`, `ScriptValue`) — these types and their schema-conformance must continue to round-trip exactly as Task 03 left them.

## Obligations

- **O1 — Parse to `ParsedScript` or `ManifestError`; never panic.**
  - *Claim:* a well-formed manifest yields `ParsedScript { manifest, body }`; every rule violation — missing/empty/wrong-type `name` or `description`, bad optional-field type, non-array or malformed `phases`, and a non-pure right-hand side (variable, call, interpolation, computed key) — yields a typed `ManifestError`; the parser returns a value and never panics on any input.
  - *Evidence to collect:* read the parser entry point in `core/src/manifest/` and confirm it returns `Result<ParsedScript, ManifestError>` over `ParsedScript`/`ManifestError` as defined in `core/src/` domain types (Task 03). Run the table-driven `ManifestError` tests (Step/DoD-required) covering each listed violation and confirm each produces its matching `ManifestError` variant; feed the valid example from spec 02 §Manifest example and confirm it yields `ParsedScript`. Run the panic-free property test over arbitrary input and confirm no panic for any generated source.
  - *Checks:* resolution — confirm the parser reads the manifest as a pure constant literal before the body compiles, and that the rejection of variable/call/interpolation/computed-key RHS is exercised by a negative case for each.
  - *Status:* ☐ unverified

- **O2 — Exactly the eight injected names resolve; no host capability is registered.**
  - *Claim:* the names `agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`, `args`, `budget` resolve, and no clock/RNG/filesystem/network/env/process symbol is registered.
  - *Evidence to collect:* read the injection/registration site in `core/src/script/` and enumerate the registered globals. Run the surface-exactness test that asserts exactly the eight names are present and that resolving any name outside the set (and any clock/RNG/fs/net/env/process symbol) fails. Cross-check the eight names against spec 02 §Script-facing API surface.
  - *Checks:* resolution — confirm the test asserts both presence of all eight and absence of every other capability, so neither an extra registration nor a missing one passes.
  - *Status:* ☐ unverified

- **O3 — `AgentOptions` defaults apply when omitted and supplied fields override.**
  - *Claim:* parsing `AgentOptions` applies the documented defaults for omitted fields (including `stall_timeout_ms` defaulting to `DEFAULT_STALL_TIMEOUT` and `isolation` defaulting to `None`) and supplied fields override those defaults; `IsolationMode` values are validated.
  - *Evidence to collect:* read the `AgentOptions` parsing path in `core/src/manifest/` or `core/src/script/`; confirm omitted fields resolve to the defaults listed in spec 02 §`agent(prompt, options)` and that `DEFAULT_STALL_TIMEOUT` is the Task 02 named constant (not an inline literal). Run the tests that parse an empty options literal (expect all defaults) and a fully-supplied options literal (expect each override taken); run the `IsolationMode` validation test confirming a bare `"None"` and a `{"Workspace": backend}` value are accepted and an invalid value is rejected.
  - *Checks:* resolution — confirm `stall_timeout_ms` and any other bound resolves through the Task 02 constants module by name, preserving P3's single-source-of-truth.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the module meets the repo baseline — clean stable-Rust build with zero warnings, formatting and lint clean, no unsafe, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in force for the crate. Grep the new `core/src/manifest/` and `core/src/script/` library paths for `unwrap(`/`expect(`/`panic!`/`unreachable!` and confirm none on non-test paths. Confirm any new numeric bound references a Task 02 named constant rather than an inline literal, and that public parser functions assert their pre/postconditions over both valid and invalid inputs.
  - *Status:* ☐ unverified

- **O5 — A reviewer feeds valid and malformed variants and sees the matching outcome with no panic (Reviewable).**
  - *Claim:* a reviewer can feed the parser the valid example and each malformed variant and observe `ParsedScript` for the valid input versus the matching `ManifestError` for each malformed input, with no panic.
  - *Evidence to collect:* exercise the parser (via its test harness or a small driver) with the spec 02 §Annotated example as the valid input and one source per malformed variant (missing `name`, empty `description`, wrong-type optional, non-array `phases`, phase entry without a non-empty `title`, and a non-pure RHS). Observe `ParsedScript { manifest, body }` for the valid input and the specific `ManifestError` variant for each malformed input, and confirm no run panics.
  - *Status:* ☐ unverified

## Regression check

- **Task 02 (named constants).** Trace that `AgentOptions` default resolution and any parser bound reference the Task 02 constants by name (`DEFAULT_STALL_TIMEOUT` and any other), so the single-source-of-truth and clamp behaviour are unchanged. Outcome: ☐ (PRESERVED / REGRESSION).
- **Task 03 (canonical domain types).** Trace that `ParsedScript`, `WorkflowManifest`, `PhaseSpec`, `AgentOptions`, and `IsolationMode` are consumed as the Task 03 serde types and still round-trip and validate against `canonical-types.schema.json` (including the `IsolationMode` external tagging and `NonEmptyString` rejecting empty). Outcome: ☐ (PRESERVED / REGRESSION).

## Residue

- Full `agent()` / `parallel` / `pipeline` runtime semantics (error-to-unit, short-circuit, structured return, stall handling) are out of scope here — owned by Tasks 07, 14, 15, and 16; this task only registers the names and parses options.
- Body AST compilation and the engine-owned limit ceilings (`MAX_SCRIPT_BYTES`, operation/nesting/string/array caps) belong to Task 07; O1's `body` is the opaque `ScriptBody`.
- Reference resolution for `workflow(reference, args)` is owned by Task 19's gating spine.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
