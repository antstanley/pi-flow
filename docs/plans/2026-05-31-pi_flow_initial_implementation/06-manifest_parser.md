# Task 06 — Manifest parser and script-contract surface

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/06-manifest_parser.md](certificates/06-manifest_parser.md)

**Implements:** [02-script-contract.md](../../pi-flow/specs/02-script-contract.md) (manifest grammar and validation, the injected surface, the admitted language subset, the determinism rules)
**Depends on:** 02, 03
**Produces:** a script parses to `ParsedScript` or a typed `ManifestError`; the eight injected names register and nothing else; the admitted Rhai subset is enforced.
**Pointers:** `core/src/manifest/`, `core/src/script/`.

## Steps

- [ ] Parse the leading `const manifest = #{ ... }` as a pure constant literal (reject variables, calls, interpolation, computed keys); yield `ParsedScript { manifest, body }` or a `ManifestError`; never panic.
- [ ] Validate manifest fields (non-empty trimmed `name` and `description`; typed optional `title`/`when_to_use`; `phases` an array of `PhaseSpec` each with a non-empty `title`).
- [ ] Register exactly the eight injected globals (`agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`, `args`, `budget`) and no host capability (no clock/RNG/filesystem/network/env/process).
- [ ] Constrain the compiled body to the admitted language subset (let/blocks, pure value ops, literals, control flow, closures as zero-arg thunks and three-arg stages).
- [ ] Parse `AgentOptions` with the documented defaults and validate `IsolationMode` values.
- [ ] Add table-driven `ManifestError` tests for every rule and a panic-free property test over arbitrary input.

## Definition of done

- [ ] A well-formed manifest yields `ParsedScript`; every rule violation (missing/empty/wrong-type name/description, bad optional type, non-array/malformed phases, non-pure RHS) yields a `ManifestError`; the parser never panics on any input.
- [ ] Exactly the eight injected names resolve and no clock/RNG/filesystem/network/env/process symbol is registered.
- [ ] `AgentOptions` defaults apply when omitted and supplied fields override.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer feeds the parser the valid example and each malformed variant and sees `ParsedScript` versus the matching `ManifestError`, with no panic.
