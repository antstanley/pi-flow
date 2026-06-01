# Task 07 — Execution engine, hardening, and limits

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/07-execution_engine.md](certificates/07-execution_engine.md)

**Implements:** [03-execution-engine.md](../../pi-flow/specs/03-execution-engine.md) §engine config and hardening, §compile-to-AST, §resource limits, §determinism guards, §progress-callback checkpoint
**Depends on:** 02, 06
**Produces:** a body compiles to a cached AST under `MAX_SCRIPT_BYTES`; the engine surface equals exactly the script surface; every hard limit trips; the progress callback checkpoints cooperatively.
**Pointers:** `core/src/sandbox/`, `core/src/script/`.

## Steps

- [ ] Build the once-configured engine factory registering only the orchestration primitives plus `args`/`budget` plus pure value operations — and no clock/RNG/filesystem/network/env/process.
- [ ] Apply the hard limits (max operations, call/expression nesting depth, max string size, max array/map size, progress-callback interval), identical on the orchestrator engine and every cloned worker engine.
- [ ] Implement the pure compile step: reject bodies over `MAX_SCRIPT_BYTES` before compile; compile `ScriptBody` to a cached AST reused on replay; return compile errors as values.
- [ ] Wire the progress callback to check the cancellation signal and the wall-time bound at each fire, stopping at the next checkpoint (never mid-operation).
- [ ] Add the sandbox-surface-exactness test (registered globals equal the §02 surface) and limit-trip tests for each ceiling.

## Definition of done

- [ ] A script reading time/randomness/filesystem/network fails to resolve; the registered-globals set equals exactly the §02 script surface (equality, not a denylist).
- [ ] Runaway loops, deep recursion, oversized strings, and oversized collections each trip their ceiling; a body over `MAX_SCRIPT_BYTES` is rejected before compilation.
- [ ] A malformed body yields an error value (no panic); the same source compiles to the same AST across a fresh run and a resume.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the sandbox-surface-exactness test and the limit-trip suite and sees the non-deterministic-symbol scripts fail to resolve and each ceiling trip.
