# Task 22 — Bridge: core side of the JSON-RPC link

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/22-bridge_core.md](certificates/22-bridge_core.md)

**Implements:** [14-pi-integration-and-packaging.md](../../pi-flow/specs/14-pi-integration-and-packaging.md) §Bridge wire protocol, §handshake, §shutdown, §fault table; [11-architecture.md](../../pi-flow/specs/11-architecture.md) §bridge module, §injection at control boundary
**Depends on:** 04, 17, 19, 20, 21
**Produces:** the JSON-RPC envelope codec, the core transport (drive-call dispatch + Host Port request emission), handshake, shutdown/crash-replay, the fault table, and Bridge-backed Host Port proxies injected once at `control`.
**Pointers:** `core/src/bridge/`, `core/src/control/`.

## Steps

- [ ] Implement the versioned envelope codec (`v`, `kind` request|response|progress|error, `id`, `method`, `params`, `result`, `error {code, message, data?}`, `stream`, `event`) with line-delimited framing; round-trip each kind.
- [ ] Implement the core transport: read drive requests from stdin, dispatch by method, write responses/errors and progress frames (keyed by `stream`) correlated by `id`; an unknown method returns `method-not-found`.
- [ ] Implement core-side Host Port request emission (each port call → a Bridge request, await response, consume interleaved progress; map a returned error code to abort/continue).
- [ ] Implement the handshake (receive `{v_max}`, reply `{v, capabilities}`, fatal on unsupported) and shutdown (ack `{ok}`, drain, exit on stdin close) with the crash-replay invariant (a respawned core replays a journaled prefix from `SessionStore` with no model-loop).
- [ ] Bind each Host Port trait to a Bridge-backed proxy and inject the full proxy set once at the `control` boundary.
- [ ] Implement the core-side fault rows (malformed line → drop + telemetry, unknown method → `method-not-found`, adapter-throw → error-code propagation, broken pipe/exit handling) surfacing a typed `BridgeTransport` failure.

## Definition of done

- [ ] Each envelope kind round-trips and any well-formed envelope re-serializes identically; newline framing splits/joins correctly; a drive request yields exactly one terminal response/error with matching `id` and progress frames precede it.
- [ ] The handshake negotiates `v <= v_max` and is fatal on an unsupported version; shutdown returns `{ok}` and the core exits on stdin close; a kill-and-respawn replays the journaled prefix from cache with no model-loop re-run.
- [ ] Each fault-table row (malformed line, unknown method, adapter throw, unexpected exit) surfaces the specified typed response with no panic or hang; ports are injected once at `control` as Bridge-backed proxies.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the envelope round-trip, transport, handshake, shutdown/crash-replay, and fault-table tests against an in-memory pipe and sees correlated responses and typed faults.
