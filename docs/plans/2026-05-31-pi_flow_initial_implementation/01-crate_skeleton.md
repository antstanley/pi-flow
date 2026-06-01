# Task 01 — Core crate skeleton, module roster, and layering guard

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/01-crate_skeleton.md](certificates/01-crate_skeleton.md)

**Implements:** [11-architecture.md](../../pi-flow/specs/11-architecture.md) §1–2 (two-process split, module roster, two public surfaces); [architecture-principles.md](../../specs/architecture-principles.md) §6 (module layout, inward-dependency rule)
**Depends on:** —
**Produces:** the core crate compiles; the fixed 13-module roster exists with documented responsibilities; a layering test enforces the inward-dependency edges and that only `host` and `control` are public.
**Pointers:** `core/` crate — `core/src/lib.rs` and the module dirs `manifest`, `script`, `sandbox`, `primitives`, `runner`, `subagents`, `driver`, `journal`, `budget`, `control`, `observe`, `bridge`, `host`.

## Steps

- [ ] Scaffold the Rust core crate with the edition and toolchain pin from the dev guidelines and `#![forbid(unsafe_code)]` on every module.
- [ ] Create the 13 modules, each with a one-line responsibility doc comment matching the §6 / §2 roster.
- [ ] Make `host` and `control` the only `pub` modules; keep the other eleven crate-internal.
- [ ] Add an architecture/layering test asserting the §2.1 module-to-module edges, no outward edge to a concrete adapter, no inner module depending on `bridge`, and acyclicity.
- [ ] Add a public-surface test asserting only `host` and `control` are exported.
- [ ] Check in the `rustfmt.toml` and clippy configuration and confirm a clean, zero-warning build.

## Definition of done

- [ ] The crate builds clean on stable Rust with zero warnings and carries `#![forbid(unsafe_code)]` on every module.
- [ ] A layering test fails if any module imports a sibling outside the §2.1 table, on a cycle, or on a reference to a concrete adapter type instead of a `host` trait object — and passes on the conforming skeleton.
- [ ] A public-surface test asserts only `host` and `control` are `pub`.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the layering and public-surface tests and sees them fail when a forbidden cross-module edge or a second public module is introduced, and pass on the conforming skeleton.
