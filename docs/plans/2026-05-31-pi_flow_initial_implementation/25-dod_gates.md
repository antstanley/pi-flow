# Task 25 — DoD gates, cross-cutting corpus, and CI

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/25-dod_gates.md](certificates/25-dod_gates.md)

**Implements:** [12-development.md](../../pi-flow/specs/12-development.md) §app-specific Definition of Done, §coverage floor, §branch policy; [development-guidelines.md](../../specs/development-guidelines.md) §7 (testing), §9 (Definition of Done)
**Depends on:** 17, 18, 22, 23
**Produces:** the consolidated deterministic-replay corpus, the Bridge contract + crash-replay tests, the 85 % line-and-branch core-coverage floor, and the rebase-and-fast-forward branch policy wired in CI.
**Pointers:** `tests/` (the corpus), the CI configuration.

## Steps

- [ ] Assemble the deterministic-replay corpus (a single `agent()` chain, a `parallel` barrier, a `pipeline` over several items, one-level `workflow` nesting) run twice from the same args, the second resuming against the first journal; assert a byte-identical `StepKey` sequence, equal `RunOutcome.result`, and zero new spawns on pure replay.
- [ ] Add the Bridge JSON-RPC contract test (one newline-terminated object per request, round-trip to the pending call, malformed/truncated/shell-error each surface a typed `BridgeTransport` failure) and the kill-and-respawn crash-replay test.
- [ ] Wire CI to enforce an 85 % line-and-branch coverage floor on the twelve pure-core modules (excluding `host` and the TypeScript shell).
- [ ] Wire the rebase-and-fast-forward integration policy (no merge commits, linear history) and the change-requires-test check for replay/journal/Host-Port/Bridge/`SubagentDefinition`-touching changes.

## Definition of done

- [ ] The deterministic-replay corpus is green (byte-identical `StepKey` sequence, equal `RunOutcome.result`, zero new spawns on pure replay) across all four representative scripts.
- [ ] The Bridge contract test and the kill-and-respawn crash-replay test pass, each fault surfacing a typed `BridgeTransport` failure with no panic/hang.
- [ ] CI fails when any listed core module drops below 85 % line-and-branch (`host` excluded) and enforces a linear, merge-commit-free default-branch history.
- [ ] Meets the repo definition of done — the CI gates themselves run under `cargo fmt --check`, `cargo clippy -D warnings`, and the test suite; the corpus and contract tests are deterministic (no wall-clock or RNG except through injected inputs) per the testing discipline (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the CI pipeline and sees the replay corpus, the Bridge / crash-replay tests, the coverage floor, and the branch-policy check all gate a sample change.
