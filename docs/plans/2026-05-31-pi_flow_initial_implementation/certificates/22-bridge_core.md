# Done Certificate — Task 22: Bridge: core side of the JSON-RPC link

**Task:** [22-bridge_core.md](../22-bridge_core.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 22. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 22) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The JSON-RPC envelope codec, the core transport (drive-call dispatch + Host Port request emission), the handshake, shutdown/crash-replay, the fault table, and Bridge-backed Host Port proxies injected once at `control`.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** Task 22 introduces `core/src/bridge/` and rewires `core/src/control/` to inject Bridge-backed proxies, and must not regress the prior tasks it extends. From Task 04: the ten Host Port traits stay object-safe `Send + Sync` and are consumed as `Arc<dyn Trait>`, with the layering guard holding (no port reachable from the sandbox surface). From Task 17: the run driver still assembles the sandbox, binds ports + budget + cancellation, loads the journal, runs one orchestrator thread, and returns a `RunOutcome` for a full script. From Task 19: the ordered six-gate chain still stops on the earliest failing gate with stable codes and persists the resolved script (returning `script_path`) unconditionally. From Tasks 20 and 21: the `RunWorkflow` surface (launch/resume/save, approval, re-gating, telemetry) and the `Agent` surface (single/parallel/chain, background FIFO, approval, CRUD + doctor) still resolve through `control` with their existing behaviour, now reaching the host through proxies rather than fakes.

## Obligations

- **O1 — Each envelope kind round-trips and any well-formed envelope re-serializes identically; newline framing splits/joins correctly; a drive request yields exactly one terminal response/error with matching `id` and progress frames precede it.**
  - *Claim:* the versioned envelope codec encodes and decodes each `kind` (`request`, `response`, `progress`, `error`) carrying its fields (`v`, `id`, `method`, `params`, `result`, `error {code, message, data?}`, `stream`, `event`) so that any well-formed envelope decodes then re-encodes byte-identically; line-delimited framing splits a stream into one envelope per newline and joins envelopes back without loss; and a single drive request dispatched by the transport produces exactly one terminal frame (a `response` or an `error`) whose `id` matches the request, with any `progress` frames for that request emitted before the terminal frame.
  - *Evidence to collect:* read the envelope codec and the framing/transport modules in `core/src/bridge/`. Confirm the codec defines the four `kind` variants with the field set above and a `v` version field, and that the framing layer is line-delimited (one envelope per `\n`). Run the round-trip and framing tests in `core/src/bridge/` and expect: each kind re-serializes to bytes identical to its input for a well-formed envelope; a multi-envelope buffer splits into the exact envelope sequence and rejoins identically; and a transport test that issues one drive request observes exactly one terminal frame with the request's `id`, preceded (not followed) by that request's `progress` frames keyed by `stream`.
  - *Checks:* trace one request through the transport — confirm the terminal frame's `id` equals the request `id`, that no second terminal frame is emitted for the same `id`, and that every `progress` frame carrying that request's `stream` is written before the terminal frame.
  - *Status:* ☐ unverified

- **O2 — The handshake negotiates `v <= v_max` and is fatal on an unsupported version; shutdown returns `{ok}` and the core exits on stdin close; a kill-and-respawn replays the journaled prefix from cache with no model-loop re-run.**
  - *Claim:* on startup the core receives `{v_max}`, replies `{v, capabilities}` with `v <= v_max`, and treats an unsupported version (no `v <= v_max` it can speak) as fatal; on shutdown it acknowledges `{ok}`, drains in-flight work, and exits when stdin closes; and a core that is killed and respawned replays the journaled prefix from `SessionStore` deterministically with no model-loop re-execution.
  - *Evidence to collect:* read the handshake, shutdown, and crash-replay paths in `core/src/bridge/`, and the journal/`SessionStore` replay path they call (Task 11 / Task 17). Confirm the reply `v` is computed as the negotiated value bounded by `v_max` and that an unsupported `v_max` produces a typed fatal `BridgeTransport` failure rather than a default downgrade. Run the handshake, shutdown, and crash-replay tests in `core/src/bridge/` and expect: a handshake with a supported `v_max` yields a reply with `v <= v_max` and the advertised capabilities; a handshake with an unsupported `v_max` fails fatally; a shutdown request returns `{ok}`, drains, and the core exits on stdin close; and a kill-and-respawn run replays the journaled prefix from cache, reproducing the same `StepKey` sequence with zero new model-loop spawns.
  - *Checks:* resolution — confirm the version reply is bounded by `v_max` from a named version bound (Task 02 constant), not a literal, and that the crash-replay path reads the prefix through the `SessionStore` port rather than re-running the orchestrator's model loop. Trace one kill-and-respawn: confirm the respawned core re-emits the journaled prefix and issues no new Host Port request for an already-journaled step.
  - *Status:* ☐ unverified

- **O3 — Each fault-table row (malformed line, unknown method, adapter throw, unexpected exit) surfaces the specified typed response with no panic or hang; ports are injected once at `control` as Bridge-backed proxies.**
  - *Claim:* each core-side fault row resolves to its specified typed outcome — a malformed line is dropped with telemetry (no crash), an unknown method returns `method-not-found`, an adapter-throw propagates its error code (mapped to abort/continue), and a broken pipe / unexpected exit surfaces a typed `BridgeTransport` failure — each without panic or hang; and the full set of Host Port proxies is bound to the Bridge and injected once at the `control` boundary.
  - *Evidence to collect:* read the fault-table rows and the typed `BridgeTransport` failure in `core/src/bridge/`, and the single injection site in `core/src/control/`. Confirm a malformed line is dropped and telemetered rather than panicking, an unknown method is answered with `method-not-found`, an adapter-throw is propagated as its error code, and a broken pipe / unexpected exit yields a typed `BridgeTransport` value. Confirm `control` constructs and injects the Bridge-backed proxy set exactly once (a single wiring site, not per-call construction). Run the fault-table tests in `core/src/bridge/` and expect each row to produce its specified typed response with the transport neither panicking nor blocking.
  - *Checks:* resolution — confirm each Host Port proxy is a Bridge-backed implementation bound to its Task 04 trait as `Arc<dyn Trait>` and injected at `control`, not threaded through the sandbox. Trace one adapter-throw: confirm the returned error code is mapped to the abort/continue decision on the emitting port call rather than swallowed, and that the broken-pipe case unwinds to a typed `BridgeTransport` failure without a hung read.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the work meets the repo baseline — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* from the repo development guidelines, run and confirm each passes: `cargo test` (all pass), `cargo fmt --check` (clean), `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` is in effect for the touched modules (`core/src/bridge/`, `core/src/control/`). Read the codec, transport, handshake, shutdown, fault-table, and proxy-injection paths to confirm no `unwrap`/`expect`/`panic` on library paths (including codec decode, transport dispatch, handshake negotiation, and the broken-pipe/exit paths, which must surface typed `BridgeTransport` failures), that any new bound (the protocol version `v`, any frame-size or buffer ceiling) is a Task 02 named constant rather than a literal, and that the public Bridge entry points assert pre/postconditions over both positive and negative space (well-formed round-trip and matching-`id` terminal on the positive side; malformed line, unknown method, unsupported version, and broken pipe on the negative side).
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the envelope round-trip, transport, handshake, shutdown/crash-replay, and fault-table tests against an in-memory pipe and sees correlated responses and typed faults (Reviewable).**
  - *Claim:* a reviewer can exercise the Bridge core against an in-memory pipe — the envelope round-trip, transport dispatch, handshake, shutdown/crash-replay, and fault-table tests — and observe responses correlated to their request `id` (with progress frames preceding the terminal frame) and each fault row surfacing its specified typed `BridgeTransport` outcome with no panic or hang.
  - *Evidence to collect:* run the Bridge tests for `core/src/bridge/` against the in-memory pipe (for example `cargo test` filtered to the bridge round-trip / transport / handshake / shutdown / crash-replay / fault-table test names) and observe: each envelope kind round-trips identically; a drive request returns exactly one terminal frame with matching `id` preceded by its progress frames; the handshake negotiates `v <= v_max` and is fatal on an unsupported version; shutdown returns `{ok}` and the core exits on stdin close; a kill-and-respawn replays the journaled prefix with no model-loop re-run; and each fault row (malformed line, unknown method, adapter throw, unexpected exit) surfaces its typed response.
  - *Status:* ☐ unverified

## Regression check

- **Task 04 (Host Port + fakes).** Trace: each Bridge-backed proxy implements its Host Port trait and is consumed as `Arc<dyn Trait>` — confirm the ten traits stay object-safe `Send + Sync`, the layering guard still holds (no port, fake or proxy, reachable from the sandbox surface), and that swapping a fake for a Bridge-backed proxy changes only the host-edge implementation, not the trait contract the core depends on. ☐ (PRESERVED / REGRESSION)
- **Task 17 (run driver).** Trace: the driver still assembles the sandbox, binds the (now Bridge-backed) ports + budget + cancellation, loads the journal, runs one orchestrator thread, and returns a `RunOutcome` for a full script — confirm a full script driven through Bridge-backed proxies produces the same `RunOutcome` shape (`result`/`agent_count`/`logs`/`failures`) the Task 17 end-to-end test expects, with no second orchestrator forked. ☐ (PRESERVED / REGRESSION)
- **Task 19 (control: gating spine).** Trace: injecting the proxy set at `control` does not alter the gating chain — confirm the ordered six-gate chain still stops on the earliest failing gate with its stable code and still persists the resolved script (returning `script_path`) unconditionally of the gating outcome, now that `control` also wires the Bridge proxies. ☐ (PRESERVED / REGRESSION)
- **Task 20 (control: RunWorkflow).** Trace: the `RunWorkflow` surface still launches/resumes/saves and runs its approval and pre-run re-gating flow — confirm a `RunWorkflow` invocation behaves as in Task 20 with host calls now flowing through Bridge-backed proxies rather than fakes, and that control telemetry still emits. ☐ (PRESERVED / REGRESSION)
- **Task 21 (control: Agent tool).** Trace: the `Agent` surface still performs single/parallel/chain delegation, the background FIFO, subagent approval, and CRUD + doctor — confirm an `Agent` invocation behaves as in Task 21 with host calls now reaching the host through Bridge-backed proxies. ☐ (PRESERVED / REGRESSION)

## Residue

- The Bridge capability-handshake richness (how much beyond `{v, capabilities}` the negotiation should carry) is a spec-level open question deferred to the owning task; this task negotiates a single version `v <= v_max` and advertises capabilities, and does not settle the richer-handshake question.
- The host (TypeScript) side of the JSON-RPC link — the adapter shell that spawns the core, registers the tools + command, and implements each Host Port adapter against the Pi SDK — is owned by Task 23 and is out of this task's scope; this task is the core side only.
- The consolidated Bridge contract + crash-replay corpus and the 85 % coverage floor are gated in Task 25; this task carries its own crash-replay and fault-table coverage and the corpus placement may later collapse into Task 25's CI wiring (plan open question), affecting where the corpus lives, not this task's obligations.
- Error-code-to-abort/continue mapping policy for adapter throws is exercised here on the emitting port call; the per-port semantics of which codes abort versus continue follow the Host Port contracts (Task 04) and are not redefined by this task.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
