# Done Certificate — Task 01: Core crate skeleton, module roster, and layering guard

**Task:** [01-crate_skeleton.md](../01-crate_skeleton.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 01. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 01) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The core crate compiles; the fixed 13-module roster exists with documented
  responsibilities; a layering test enforces the inward-dependency edges and that only `host`
  and `control` are public.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD
  order; O5 is the Reviewable item.
- **P3 — Invariants.** None prior. This task has no `Depends on` and introduces the crate
  itself (the compilation and layering substrate for all later Rust work); there is no existing
  code to regress. The invariants this task establishes — the §2.1 edge set, acyclicity, and the
  `host`/`control`-only public surface — are the regression surface that later tasks must
  preserve, not one this task inherits.

## Obligations

- **O1 — The crate builds clean on stable Rust with zero warnings and carries `#![forbid(unsafe_code)]` on every module.**
  - *Claim:* the `core/` crate compiles on the pinned stable toolchain with no warnings, and
    every one of the 13 modules (`manifest`, `script`, `sandbox`, `primitives`, `runner`,
    `subagents`, `driver`, `journal`, `budget`, `control`, `observe`, `bridge`, `host`) plus the
    crate root carries `#![forbid(unsafe_code)]`.
  - *Evidence to collect:* read `core/src/lib.rs` and each module dir under `core/src/` named in
    the Pointers; confirm `#![forbid(unsafe_code)]` is present at the crate root and in each
    module (or that an equivalent crate-wide forbid covers every module). Run `cargo build`
    against the crate and confirm zero warnings; confirm the edition and toolchain match the
    pin from `development-guidelines.md`.
  - *Checks:* confirm the module set in `lib.rs` is exactly the 13 from the §2 roster — no
    missing module, no extra module.
  - *Status:* ☐ unverified

- **O2 — A layering test fails on a forbidden edge, a cycle, or a concrete-adapter reference, and passes on the conforming skeleton.**
  - *Claim:* the architecture/layering test asserts the §2.1 module-to-module edge set
    (e.g. `script → manifest`; `sandbox → script, primitives`; `primitives → runner, budget,
    observe, host`; `runner → subagents, budget, observe, host`; `driver → sandbox, primitives,
    journal, budget, observe`; `control → driver, subagents, manifest, script, journal, observe,
    host`; `host → nothing`; `bridge → host`), forbids any outward edge to a concrete adapter
    type instead of a `host` trait object, forbids any inner module depending on `bridge`,
    requires acyclicity, and passes on the conforming skeleton.
  - *Evidence to collect:* locate the layering test in the `core/` crate; read its assertions
    and confirm they encode the §2.1 table of `docs/pi-flow/specs/11-architecture.md` (allowed
    intra-crate edges per module, no outward edge to a concrete adapter, no inner module naming
    `bridge`, acyclicity). Run the test and confirm it passes on the committed skeleton. Then
    confirm it fails when a forbidden edge is introduced: introduce one off-table import (for
    example a `manifest` import of a sibling, or an inner module importing `bridge`) on a scratch
    copy, run the test, and confirm it fails; revert.
  - *Checks:* resolution — for one allowed edge (e.g. `control → driver`) and one forbidden edge
    (e.g. `manifest → script`), trace that the test classifies each per the §2.1 table.
  - *Status:* ☐ unverified

- **O3 — A public-surface test asserts only `host` and `control` are `pub`.**
  - *Claim:* a test asserts the crate exports exactly `host` and `control` as public modules and
    keeps the other eleven crate-internal.
  - *Evidence to collect:* locate the public-surface test in the `core/` crate; read `lib.rs` and
    confirm `host` and `control` are the only `pub mod` declarations and the other eleven are
    crate-internal. Run the public-surface test and confirm it passes; confirm by reading its
    body that it would fail if a second module were made `pub`.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the change satisfies the repo baseline in `development-guidelines.md` §9 for this
    skeleton: clean stable build with zero warnings, formatting and lint gates pass,
    `#![forbid(unsafe_code)]` holds, no `unwrap`/`expect`/`panic` on library paths, named
    constants for any new bound, and public functions assert pre/postconditions over positive
    and negative space.
  - *Evidence to collect:* run, from the crate, each repo command and record the result:
    `cargo test`, `cargo fmt --check`, `cargo clippy --all-targets --all-features -D warnings`.
    Confirm `#![forbid(unsafe_code)]` holds crate-wide (no `unsafe` block compiles). Grep the
    crate sources for `unwrap(`, `expect(`, and `panic!` and confirm none appear on a reachable
    library path. Confirm `rustfmt.toml` and the clippy configuration are checked in. Confirm any
    new bound is a named constant and that public functions in the skeleton assert their
    pre/postconditions over positive and negative space.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the layering and public-surface tests and sees them fail on a forbidden cross-module edge or a second public module, and pass on the conforming skeleton (Reviewable).**
  - *Claim:* a reviewer can run the layering test and the public-surface test, observe both pass
    on the committed skeleton, then observe the layering test fail when a forbidden cross-module
    edge is introduced and the public-surface test fail when a second module is made `pub`.
  - *Evidence to collect:* run both tests on the committed skeleton and observe pass. On a scratch
    copy, introduce one forbidden cross-module edge (an off-§2.1 import) and run the layering test;
    observe failure. Separately, mark a third module `pub` in `lib.rs` and run the public-surface
    test; observe failure. Revert both edits and confirm both tests pass again.
  - *Status:* ☐ unverified

## Regression check

No existing callers in scope — nothing to regress. Task 01 has no `Depends on` and introduces the
crate itself; no prior module exists to trace. (The edges, acyclicity, and public surface this task
establishes become the regression surface for tasks 02 onward, not for this task.)

## Residue

- The toolchain/edition pin is asserted to match `development-guidelines.md`; the exact pinned
  version is not restated here and should be read from that page at validation time.
- The §6 principles roster lists eleven modules; the §2 per-app roster adds `subagents` and
  `bridge` for thirteen. The 13-module count and the §2.1 edge table govern; O1/O2 use the
  thirteen.
- Whether `#![forbid(unsafe_code)]` is applied per-module or once crate-wide is left to the
  implementation; O1 accepts either so long as every module is covered.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
