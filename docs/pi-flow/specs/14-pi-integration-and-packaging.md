# 14 — Pi Integration and Packaging

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page describes how the extension plugs into the Pi agent harness. It covers
the TypeScript adapter shell (the actual Pi extension), the JSON-RPC Bridge that
links the shell to the Rust core, the mapping from each Host Port to a Pi facility,
and how the extension is packaged, discovered, installed, and configured.

Read this page together with [08 — Host Port](08-host-port.md), which defines the
Host Port trait contracts the shell implements, and [11 — Architecture](11-architecture.md),
which defines the overall topology (TypeScript shell + Rust core + Bridge). This
page is the integration and packaging view of that same split.

The workflow script language is Rhai, evaluated inside the Rust core. TypeScript is
the host shell only. Scripts are never TypeScript. See
[02 — Script Contract](02-script-contract.md) for the script surface.

## Two processes, one extension

```
+---------------------------- Pi host process ----------------------------+
|                                                                         |
|   Pi runtime  --loads-->  TypeScript adapter shell (the extension)      |
|     |                       |                                           |
|     |  ExtensionAPI         |  registers: RunWorkflow tool,             |
|     |  (default-export      |             Agent tool, the command       |
|     |   factory)            |  implements: Host Port adapters           |
|     |                       |                                           |
|     |                       |  spawns + owns the Bridge                 |
|     v                       v                                           |
|   Pi facilities      line-delimited JSON-RPC over stdio                 |
|   (session mgr,             |                                           |
|    settings, model          |                                           |
|    registry, event          v                                           |
|    bus, data dir)    +----------------------------+                     |
|                      |   Rust core (child proc)   |                     |
|                      |   Rhai engine, run driver, |                     |
|                      |   journal/resume, budgets, |                     |
|                      |   subagent subsystem,      |                     |
|                      |   gating logic             |                     |
|                      +----------------------------+                     |
+-------------------------------------------------------------------------+
```

The shell is the only thing Pi loads. The Rust core is a child process the shell
launches and talks to over the Bridge. The core never calls Pi directly; it emits
Host Port requests, and the shell fulfils them against Pi facilities.

## The TypeScript adapter shell

The shell is a Pi extension module. Pi loads it in factory form: the module
default-exports a function that receives an `ExtensionAPI` and performs all
registration and adapter wiring.

```typescript
// Shape only. The real module lives in the Pi package; see Packaging below.
export default function activate(api: ExtensionAPI): void {
  const bridge = startCore(api); // spawn core, handshake, hold transport
  registerRunWorkflowTool(api, bridge); // Surface 1 (page 09)
  registerAgentTool(api, bridge); // Surface 2 (page 09)
  registerCommand(api, bridge); // the slash command
  wireHostPortAdapters(api, bridge); // serve core Host Port requests
}
```

Responsibilities, in order:

1. **Spawn the core and bring up the Bridge.** Launch the bundled core binary,
   complete the handshake (below), and retain the `BridgeTransport`.
2. **Register the two tools and the command** with Pi. The `RunWorkflow` tool and
   command drive dynamic workflows; the `Agent` tool drives direct subagent
   delegation and definition CRUD. Both surfaces and their shared gating are
   specified in [09 — Control Surface and Approval](09-control-surface-and-approval.md).
3. **Implement every Host Port adapter** against Pi's SDK. The core issues Host
   Port requests over the Bridge; the shell maps each to a Pi facility and returns
   the result. The trait contracts are in [08 — Host Port](08-host-port.md); the
   bindings table below names the Pi facility behind each one.
4. **Forward and stream.** Carry request/response and streamed progress between
   core and Pi, and translate core lifecycle and progress events onto the Pi event
   bus per [10 — Observability](10-observability.md).

The shell holds no workflow or subagent logic. Resolution of a `SubagentDefinition`,
allowlist computation, context-mode selection, isolation choice, the journal, the
budget, and gating all live in the core (see [05 — Agent Runner](05-agent-runner.md)
and [13 — Subagents](13-subagents.md)). The shell is the host boundary.

## The JSON-RPC Bridge

The Bridge is a line-delimited JSON-RPC channel over stdio between the shell and
the core. The core writes requests and progress to its stdout; the shell writes
responses to the core's stdin. Each line is one complete JSON value followed by a
newline. `BridgeTransport` is the shell-side handle; the core holds the symmetric
end.

### Versioned envelope

Every message is a single envelope object. The `v` field carries the Bridge
protocol version, negotiated at handshake.

| Field    | Type                                             | Meaning                                    |
| -------- | ------------------------------------------------ | ------------------------------------------ |
| `v`      | integer                                          | Bridge protocol version                    |
| `kind`   | `request` \| `response` \| `progress` \| `error` | Message discriminant                       |
| `id`     | string                                           | Correlates a response/error to its request |
| `method` | string                                           | Host Port method (request only)            |
| `params` | object                                           | Method parameters (request only)           |
| `result` | object                                           | Method result (response only)              |
| `error`  | `{ code, message, data? }`                       | Failure payload (error only)               |
| `stream` | string                                           | Progress channel id (progress only)        |
| `event`  | object                                           | Progress payload (progress only)           |

Two request directions share the same envelope:

- **Core to shell** — Host Port calls. The core asks the shell to spawn a subagent
  session, read or write a session, read settings, meter tokens, isolate a
  workspace, emit telemetry, or read the clock. The shell answers with `response`
  or `error`, and may emit `progress` frames against a `stream` id before the final
  `response`.
- **Shell to core** — drive calls. A tool invocation from Pi (run a workflow,
  delegate to a subagent, perform CRUD) becomes a `request` to the core. The core
  answers with `response` and may emit `progress` for live run output.

### Streamed progress

Long-running calls stream `progress` frames keyed by `stream` before their final
`response`. Workflow run output, subagent turn events, and lifecycle transitions
arrive this way; the shell relays them to the Pi event bus. The terminal `response`
or `error` closes the stream. See [10 — Observability](10-observability.md) for the
progress and telemetry event shapes.

### Lifecycle

```
shell                                   core
  |                                       |
  |-- spawn child process --------------->|   (bundled core binary)
  |                                       |
  |-- request handshake { v_max } ------->|
  |<------- response { v, capabilities } -|   (negotiated version)
  |                                       |
  |==== requests / responses / progress ==|   (steady state)
  |                                       |
  |-- request shutdown ------------------>|
  |<------- response { ok } --------------|
  |-- close stdin ----------------------->|
  |   (await exit; SIGKILL after grace) ->|
```

1. **Spawn.** The shell launches the bundled core binary as a child process with a
   clean working directory and an inherited environment subset.
2. **Handshake.** The shell sends the maximum Bridge version it supports; the core
   replies with the agreed version and a capability set. A version the shell cannot
   satisfy is a fatal startup error reported through Pi.
3. **Steady state.** Requests, responses, and progress flow per the envelope.
4. **Shutdown.** On extension deactivation the shell sends `shutdown`, awaits the
   acknowledgement, closes the core's stdin, and waits for exit. If the core does
   not exit within a grace window the shell terminates it.

### Fault handling

| Fault                         | Detection                | Shell response                                                                |
| ----------------------------- | ------------------------ | ----------------------------------------------------------------------------- |
| Core fails to spawn           | process spawn error      | Surface a fatal activation error through Pi; tools register disabled          |
| Handshake version unsupported | handshake `response`     | Fatal startup error; do not enter steady state                                |
| Malformed line                | JSON parse failure       | Drop the line, emit telemetry; a malformed `request` returns a Bridge `error` |
| Unknown `method`              | method dispatch          | Return `error` with a method-not-found code                                   |
| Host Port adapter throws      | adapter exception        | Return `error` with the mapped code; the core decides whether to abort        |
| Core exits unexpectedly       | child exit / broken pipe | Fail in-flight tool calls; report through Pi; respawn on next invocation      |
| Shutdown grace exceeded       | timer after `shutdown`   | Terminate the child process                                                   |

A core crash never corrupts state: the journal lives in the core's run records on
disk via the SessionStore adapter, so a respawned core replays a journaled prefix
from cached results without re-running any model loop. Determinism and replay are
unaffected by the process split. See [07 — Journal and Resume](07-journal-and-resume.md).

## Pi SDK bindings

Each Host Port trait from [08 — Host Port](08-host-port.md) maps to one Pi facility.
The core depends only on the trait; the shell binds the trait to Pi.

| Host Port           | Pi facility                                                   | What the adapter does                                                                                                                                                                   |
| ------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SubagentSpawner`   | The in-process agent-session primitive (`createAgentSession`) | Constructs a fresh in-memory session per subagent, applies the resolved tool allowlist at construction, drives it via `prompt` / `steer` / `abort`, and observes turns via `subscribe`. |
| `SessionStore`      | Pi session manager and data directories                       | Reads and writes tree-structured sessions, transcripts, and run records under the Pi data directory.                                                                                    |
| `Settings`          | Pi layered settings                                           | Reads global-plus-project deep-merged settings for the extension's configuration block.                                                                                                 |
| `TokenMeter`        | Pi session usage events                                       | Reports per-turn token usage so the core enforces the workflow budget and throttle.                                                                                                     |
| `Telemetry`         | Pi event bus                                                  | Publishes progress and lifecycle events; relays streamed Bridge `progress` frames onto the bus.                                                                                         |
| `WorkspaceIsolator` | Git worktrees or jj (Jujutsu) workspaces                      | Creates a sibling isolated working copy per the chosen `IsolationBackend`, points the subagent there, preserves or cleans up.                                                           |
| `Clock`             | System clock                                                  | Supplies wall-clock readings for timeouts and step timing.                                                                                                                              |

Notes:

- **Model registry.** The core names a `model` (and `fallback_models`) on a
  `SubagentRequest`; the `SubagentSpawner` adapter resolves those names through Pi's
  model registry when constructing the session. The registry is reached through the
  spawner adapter, not as a separate Host Port.
- **`SubagentSpawner` and the agent-session primitive.** The default execution
  substrate is Pi's in-process agent-session primitive: one fresh session per
  subagent for context isolation, the declarative allowlist applied at construction,
  and turn governance observed via session events — a soft steer at `max_turns`,
  then `GRACE_TURNS`, then a hard abort. The runner contract is on
  [05 — Agent Runner](05-agent-runner.md).
- **`WorkspaceIsolator` and isolation backends.** When a `SubagentDefinition`
  requests `isolation` of `worktree` or `jj_workspace`, the adapter creates a git
  worktree or a jj workspace as a sibling directory, chosen by `IsolationBackend`
  auto-detected from the repository type. Changes are preserved on success or
  cleaned up if the working copy is untouched. The `IsolationMode` and
  `IsolationBackend` types are defined in [01 — Domain Model](01-domain-model.md);
  the isolation flow is on [05 — Agent Runner](05-agent-runner.md) and
  [13 — Subagents](13-subagents.md).
- **`context_mode` on the request.** A `SubagentRequest` carries `context_mode`
  (`Fresh` or `Fork`). For `Fork` the spawner adapter branches a snapshot of the
  parent conversation into the child session through the Pi session manager before
  the first prompt; for `Fresh` it starts an empty session.

## Registered surfaces

The shell registers exactly three entry points with Pi. All three share the single
`SubagentRegistry` and `SubagentRunner` inside the core; the shell only forwards.

| Entry point           | Pi registration | Drives                                                                                 |
| --------------------- | --------------- | -------------------------------------------------------------------------------------- |
| `RunWorkflow` tool    | tool            | Dynamic workflows (Surface 1)                                                          |
| `RunWorkflow` command | command         | The slash command form of Surface 1                                                    |
| `Agent` tool          | tool            | Direct subagent delegation (single / parallel / chain) and definition CRUD (Surface 2) |

The behavior of each surface, its arguments, and the shared gating and approval are
specified in [09 — Control Surface and Approval](09-control-surface-and-approval.md).
The subagent definition format, discovery, precedence, and registry consumed by both
surfaces are in [13 — Subagents](13-subagents.md).

## Packaging and install

The extension ships as a single Pi package.

```
pi-flow/                  (the Pi package)
  package manifest                  declares the extension entry module + metadata
  dist/
    extension.js                    the TypeScript adapter shell, compiled
  bin/
    dw-core-<target>                the bundled Rust core binary per platform
  agents/                           built-in SubagentDefinition markdown files
```

- **Package manifest.** Declares the extension and points Pi at the compiled shell
  module as the default-export factory entry. It also declares the package name,
  version metadata, and the extension's settings block schema.
- **Bundled core binary.** The Rust core ships as a prebuilt binary inside the
  package, one per supported platform target. The shell selects the matching binary
  at activation and launches it as the Bridge child process. No build step runs at
  install time; the core is shipped, not compiled on the host.
- **Built-in definitions.** Built-in `SubagentDefinition` files ship under the
  package `agents/` directory. They form the lowest precedence tier in discovery
  (`Project > User > Builtin`); see [13 — Subagents](13-subagents.md).

### Discovery and configuration

- **Definition discovery.** The core re-scans definitions on each invocation (hot
  reload): built-in definitions from the package, then user definitions under the
  user's Pi agents directory, then project definitions under the project's Pi agents
  directory. Precedence on name collision is project over user over built-in.
- **Settings layering.** The extension's configuration block is read through the
  `Settings` adapter, which exposes Pi's layered settings: global (user) settings
  deep-merged with project settings. Per-project configuration overrides per-user
  configuration field by field. Constant overrides for the new subagent constants
  (`DEFAULT_SUBAGENT_DEPTH`, `MAX_BACKGROUND_SUBAGENTS`, `GRACE_TURNS`,
  `DEFAULT_MAX_TURNS`) and the existing workflow constants are read here; their
  default values are on [12 — Development](12-development.md).
- **Scopes.** Definition CRUD through the `Agent` tool targets a scope of `user` or
  `project`, writing to the corresponding Pi agents directory. The resolved
  `SubagentScope` of a registry entry is `Builtin`, `User`, or `Project`.

### Install flow

```
1. Install the package into Pi (the package manifest names the extension).
2. Pi loads the shell module and calls its default-export factory with ExtensionAPI.
3. The shell selects the bundled core binary for the host target and spawns it.
4. The shell and core complete the Bridge handshake.
5. The shell registers the RunWorkflow tool, the Agent tool, and the command.
6. The shell wires the Host Port adapters; the extension is ready.
```

Activation is complete only after the handshake succeeds and the surfaces register.
A failed handshake or a missing core binary is a fatal activation error reported
through Pi; the tools register in a disabled state rather than silently absent.

## Assumptions and open questions

**Assumptions**

- The host is the Pi agent harness, and Pi loads TypeScript extension modules in
  default-export factory form receiving an `ExtensionAPI`.
- Pi exposes the facilities the bindings table names: the in-process agent-session
  primitive, a session manager with data directories, layered settings, a model
  registry, session usage events, and an event bus.
- The host platform has git, and where the repository is jj-managed it has jj, so
  the `WorkspaceIsolator` can create worktrees or workspaces.

**Decisions**

- _Core delivery._ **Ship the Rust core as a bundled prebuilt binary the shell
  launches.** Avoids a host build step at install time and keeps the core
  host-agnostic behind the Bridge.
- _Transport._ **Line-delimited JSON-RPC over the core's stdio.** One JSON value per
  line gives a simple, framing-free channel that carries request/response and
  streamed progress under one versioned envelope.
- _Crash recovery._ **Respawn the core on next invocation and replay from the
  journal.** The journal lives in on-disk run records via `SessionStore`, so a
  respawned core returns cached results for a journaled prefix without re-running any
  model loop.
- _Disabled-on-failure._ **Register the surfaces disabled when activation fails**
  rather than omitting them, so the failure is visible to the user through Pi.

**Open questions**

- Does the Bridge handshake need a capability handshake richer than a single version
  integer, or is version plus a capability set sufficient for forward compatibility?
- Where multiple core binary targets match a host (for example universal builds),
  what selection order does the shell use?
- Should streamed `progress` frames be backpressured when the Pi event bus is slow,
  or is best-effort relay acceptable for run output?
