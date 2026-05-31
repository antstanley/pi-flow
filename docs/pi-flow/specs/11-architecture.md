# 11 — Architecture (extension-specific)

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

Read first: [architecture-principles.md](../../specs/architecture-principles.md). That
global page fixes the five principles (hexagonal layering, determinism by
construction, bounded everything, errors as values, inward dependency), the module
roster, the inward dependency rule, and the concurrency principles. This page does
not restate them. It records only the per-app deltas: the two-process split, the
concrete crate and module layout of the Rust core, the ports-and-adapters wiring
(which module reaches which Host Port trait, now over the Bridge), the thread and
task topology, and a dependency diagram for this extension.

Two sibling pages carry the detail this page references. The runtime mechanics of the
engine, the bounded worker pool, and the Run Driver lifecycle are in
[03 — Execution Engine](03-execution-engine.md). The Host Port trait signatures and
invariants are in [08 — Host Port](08-host-port.md). The TypeScript adapter shell, the
Pi SDK bindings, and packaging are in
[14 — Pi Integration and Packaging](14-pi-integration-and-packaging.md). The subagent
subsystem owned by the core is in [13 — Subagents](13-subagents.md). This page wires
those together; it does not duplicate them.

## 1. Two processes — TypeScript adapter shell + Rust core

The extension is two cooperating parts, split across a process boundary:

- A thin **TypeScript adapter shell** — the actual Pi extension. Pi loads it as a
  TypeScript module (a default-exported factory receiving an `ExtensionAPI`). The
  shell registers the two tools (`RunWorkflow` and the `Agent` tool) and the command,
  and it implements every Host Port adapter against Pi's SDK. The shell holds no
  workflow logic and no subagent logic; it is the host side of the ports.
- A **Rust core** engine — pure, Tiger Style, host-agnostic through the Host Port
  traits. The core owns the Rhai workflow engine, the orchestration primitives, the
  run driver, the journal and resume machinery, the budget and step-key logic, the
  subagent subsystem, and the gating logic. The core never calls Pi directly.

The two parts are bridged by the **Bridge**: a line-delimited JSON-RPC channel on
stdio. The core emits Host Port requests as JSON-RPC calls; the shell forwards them to
Pi and returns results on the same channel. The workflow script language stays Rhai,
inside the Rust core. The shell never runs a script; TypeScript is only the host
shell.

```
   +-----------------------------------------------------------+
   |                        Pi host                            |
   |   model+tool agent-session primitive, session manager,    |
   |   layered settings, model registry, event bus             |
   +-----------------------------+-----------------------------+
                                 ^
                  Pi SDK / ExtensionAPI (TypeScript)
                                 |
   +-----------------------------+-----------------------------+
   |              TypeScript adapter shell (the extension)     |
   |  registers RunWorkflow + Agent tools and the command;    |
   |  implements Host Port adapters against the Pi SDK:        |
   |    SubagentSpawner, SessionStore, Settings, TokenMeter,  |
   |    Telemetry, WorkspaceIsolator, Clock, PermissionGate,  |
   |    WorkflowRegistry                                       |
   +-----------------------------+-----------------------------+
                                 ^
              JSON-RPC Bridge (line-delimited, stdio)
            core -> Host Port requests; shell -> results
                                 |
   +-----------------------------+-----------------------------+
   |                       Rust core                           |
   |  bridge | control | driver | sandbox | primitives |       |
   |  runner | subagents | manifest | script | journal |       |
   |  budget | observe | host                                  |
   +-----------------------------------------------------------+
```

Determinism and replay are unaffected by the split. The journal caches subagent
results at the `agent()` boundary, so a replayed prefix returns cached results without
re-running any model loop, regardless of execution substrate
([07 — Journal and Resume](07-journal-and-resume.md)).

## 2. Rust core module layout

The core is one crate with a pure interior and no Pi-specific code. The host (the
TypeScript shell) supplies the adapters that satisfy the Host Port traits over the
Bridge. The crate exposes the `control` surface and the `host` traits as its public
boundary; every other module is internal.

```
ext/pi-flow core  (one Rust crate)
├── manifest      parse + validate the manifest header; value-typed errors
├── script        compile the body to a reusable AST; cache it; hold ScriptBody
├── sandbox       engine config, determinism, hard limits, the worker pool
├── primitives    agent, parallel, pipeline, phase, log, workflow, budget, args
├── runner        one agent: resolve a definition, compute the allowlist, pick
│                 context/isolation, spawn, structured return, stall/respawn/throttle
├── subagents     definition parsing, registry, name resolution, tool-allowlist
│                 computation; the discovery/precedence scan; CRUD support
├── driver        assemble the sandbox, run the orchestrator thread, return RunOutcome, cancel
├── journal       RunJournal, RunRecord, compute_step_key, replay
├── budget        Budget handle, TokenMeter binding, the two guards
├── control       RunWorkflow + Agent surfaces: gating, approval, registry, persistence
├── observe       ProgressEvent and TelemetryEvent models, subagent lifecycle events
├── bridge        the core side of the JSON-RPC link: frame, dispatch, await replies
└── host          the Host Port trait definitions (the only outward-facing boundary)
```

The module roster and its responsibilities are fixed by the global
[architecture-principles.md](../../specs/architecture-principles.md). The delta this
page adds is that the roster maps one-to-one onto crate modules; that the roster gains
a `subagents` module (the subagent subsystem) and a `bridge` module (the core side of
the JSON-RPC link); and that `host` and `control` are the crate's only public
surfaces. `host` is what an adapter satisfies; `control` is what the shell invokes.

### 2.1 The inward dependency rule, concretely

Every module depends toward the core and toward the `host` trait boundary, never
toward a concrete adapter, and never in a cycle. The `bridge` module is the transport
under the `host` traits, not a dependency target of any inner module: an inner module
names a `host` trait object, and the wiring binds that trait to a Bridge-backed
adapter at the boundary. The concrete edges in this crate:

| Module       | Depends on (within the crate)                                             | Host Port traits reached                                                                                |
| ------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `host`       | nothing in the crate                                                      | — (defines the traits)                                                                                  |
| `bridge`     | `host`                                                                    | — (transport for all ports; binds none itself)                                                          |
| `observe`    | `host`                                                                    | `Telemetry`                                                                                             |
| `budget`     | `host`                                                                    | `TokenMeter`                                                                                            |
| `journal`    | `host`                                                                    | `SessionStore`, `Clock`                                                                                 |
| `manifest`   | — (pure parsing and validation)                                           | none                                                                                                    |
| `script`     | `manifest`                                                                | none                                                                                                    |
| `subagents`  | `host`                                                                    | `SessionStore`, `Settings` (definition discovery, scopes)                                               |
| `sandbox`    | `script`, `primitives`                                                    | `Settings` (limit overrides, default model)                                                             |
| `primitives` | `runner`, `budget`, `observe`, `host`                                     | `WorkflowRegistry`                                                                                      |
| `runner`     | `subagents`, `budget`, `observe`, `host`                                  | `SubagentSpawner`, `WorkspaceIsolator`, `PermissionGate` (concurrency limiter is internal to `sandbox`) |
| `driver`     | `sandbox`, `primitives`, `journal`, `budget`, `observe`                   | `SessionStore`, `Clock`, `Settings`                                                                     |
| `control`    | `driver`, `subagents`, `manifest`, `script`, `journal`, `observe`, `host` | `Settings`, `PermissionGate`, `SessionStore`, `WorkflowRegistry`, `Telemetry`                           |

No row names a concrete adapter type. A module names a trait object from `host`
(`Arc<dyn Trait>` or `&dyn Trait`) and nothing else. An edge that pointed outward, or
a cycle between two modules, is a layering defect. `control` sits at the outer edge of
the core and depends on the rest; `host` sits at the inner edge and depends on
nothing; `bridge` carries the trait calls outward to the shell.

## 3. Ports and adapters wiring

The core reaches the host only through the traits in
[08 — Host Port](08-host-port.md). Every trait call leaves the core through `bridge`
as a JSON-RPC request and is satisfied by the matching adapter in the TypeScript shell
([14 — Pi Integration and Packaging](14-pi-integration-and-packaging.md)). This
section binds each port to the module that holds it, and states where the adapter is
injected.

### 3.1 Where each port is held

| Host Port trait                | Held by                                                     | Shell adapter (over the Bridge)                                      |
| ------------------------------ | ----------------------------------------------------------- | -------------------------------------------------------------------- |
| `SubagentSpawner`              | `runner`                                                    | Pi in-process agent-session primitive. The single most-awaited port. |
| `WorkspaceIsolator` (optional) | `runner`                                                    | git worktree or jj workspace, chosen by `IsolationBackend`.          |
| `PermissionGate`               | `control`; `runner` references it for per-invocation policy | Permission gating implemented by the shell.                          |
| `Settings`                     | `control`, `driver`, `sandbox`, `subagents`                 | Pi layered settings (global plus project).                           |
| `SessionStore`                 | `driver`, `journal`, `control`, `subagents`                 | Pi session manager and data directories.                             |
| `TokenMeter`                   | `budget`                                                    | Pi session usage events.                                             |
| `Telemetry`                    | `observe`                                                   | Pi event bus.                                                        |
| `WorkflowRegistry`             | `control`, `primitives`                                     | Saved-workflow resolution via Pi data directories.                   |
| `Clock`                        | `driver`, `journal`                                         | The system clock.                                                    |

Every port the core stores and shares across the orchestrator thread and the worker
pool is object-safe and `Send + Sync`, as fixed in [08 — Host Port](08-host-port.md).
A single instance of each port is shared, not re-resolved per call. `subagents` holds
`SessionStore` and `Settings` to scan the user and project Pi agents directories for
definitions ([13 — Subagents](13-subagents.md)).

### 3.2 Injection: who hands the ports in

The shell starts the core, opens the Bridge, and the core's `control` surface receives
the full set of Host Port trait objects — each one a Bridge-backed proxy that forwards
to a shell adapter. `control` mints or reopens a `RunId` through `SessionStore`, and
constructs the `driver` with the ports the driver and the modules beneath it need. The
`driver` then assembles the sandbox and threads the ports down to `primitives`,
`runner`, `subagents`, `budget`, and `journal`.

```
   TypeScript adapter shell (Pi SDK adapters)
                     |
        Bridge: JSON-RPC over stdio (line-delimited)
                     |
                     v
   bridge  --(binds each Host Port to a proxy)-->  host traits
                     |
                     |  passed as Arc<dyn Trait> proxies
                     v
   control  --(constructs)-->  driver  --(assembles)-->  sandbox + primitives + budget + journal
      |                           |                              |
   Settings, PermissionGate,   SessionStore, Clock,          runner holds SubagentSpawner,
   SessionStore,               Settings                      WorkspaceIsolator; resolves a
   WorkflowRegistry, Telemetry,                              definition via subagents; budget
   subagents (registry)                                      holds TokenMeter; observe holds
                                                             Telemetry
```

No core module constructs an adapter. The adapter set originates in the shell and
enters the core as Bridge-backed proxies, injected once per run at the `control`
boundary. This keeps the dependency arrow pointing inward: the core names traits, the
shell names the core's request and outcome types (`SubagentRequest`,
`SubagentOutcome`, `TelemetryEvent`, and the rest, defined in
[01 — Domain Model](01-domain-model.md)).

### 3.3 The async bridge boundary

Two ports are `async`: `SubagentSpawner` and `WorkspaceIsolator` (see
[08 — Host Port](08-host-port.md)). They are awaited inside `runner`, on a worker
thread, during a blocking `agent()` call. The call leaves the core as a JSON-RPC
request on the Bridge; the shell drives the Pi agent session (or creates the isolated
working copy) and returns the result, which resumes the parked worker. The bridge from
the worker's blocking call to the shell's asynchronous work lives at this single
boundary; the other ports are synchronous JSON-RPC lookups callable from any thread.
The mechanics are owned by [03 — Execution Engine](03-execution-engine.md); this page
states only that `runner` is the one module that crosses the async boundary and that
the crossing rides the Bridge.

## 4. Thread and task topology

The topology is fixed by the global concurrency principles and detailed in
[03 — Execution Engine](03-execution-engine.md). The per-app delta is the concrete
mapping of those principles onto threads and the modules that own each one, plus the
Bridge crossing on every spawn.

- **One orchestrator thread per run.** The `driver` spawns a dedicated orchestrator
  thread that owns one engine instance and one scope. The top-level `ScriptBody` AST,
  every `phase` and `log` call, and the structure of `parallel` and `pipeline` calls
  run there. There is exactly one orchestrator per `WorkflowRun`.
- **One bounded worker pool.** `sandbox` owns a worker pool with a permit pool sized to
  the concurrency limit (`DEFAULT_CONCURRENCY`; concrete value in
  [12 — Development](12-development.md)). `parallel` and `pipeline` submit their
  closures to this pool. Each worker evaluates a closure on its own cloned engine
  instance and a cloned snapshot of the enclosing scope, so a mutation inside a
  concurrent closure is invisible to the parent and to siblings. The canonical pattern
  is to combine returned values after the barrier; the synchronized collector handle is
  the documented escape hatch ([04 — Orchestration Primitives](04-orchestration-primitives.md)).
- **agent() blocks a worker and crosses the Bridge.** An `agent()` call inside a worker
  resolves its `SubagentDefinition` through `subagents`, then blocks that worker for the
  full duration of the call while `runner` awaits the host's async `SubagentSpawner`.
  The spawn travels over the Bridge to the shell, which drives an in-process Pi agent
  session. Effective agent concurrency is `min(pool size, in-flight agents)`. Every
  spawn passes through the same permit pool, so the concurrency limit caps both worker
  occupancy and in-flight subagents.
- **Isolation crosses the Bridge too.** When a definition requests
  `IsolationMode::Workspace`, `runner` awaits `WorkspaceIsolator`; the shell creates a
  git worktree or a jj workspace as a sibling directory (the `IsolationBackend`,
  auto-detected from the repository type) and points the subagent's working directory
  there ([13 — Subagents](13-subagents.md)).
- **Cooperative cancellation.** A cancellation signal aborts in-flight agents through
  the Host Port over the Bridge, trips the engine progress callback so the orchestrator
  stops at its next checkpoint, and causes the `driver` to return a cancelled
  `RunOutcome`. Agents already returned are preserved. No core thread busy-waits or
  polls a clock to cancel.

### 4.1 Topology diagram

```
                         driver (owns the WorkflowRun)
                                |
                    spawns one orchestrator thread
                                |
                 +--------------v--------------+
                 |     ORCHESTRATOR THREAD      |
                 |  one engine, one scope       |
                 |  runs the ScriptBody AST     |
                 +--------------+--------------+
                                |
              parallel(thunks) / pipeline(items, stages...)
                                |
                   submit closures to the pool
                                |
                 +--------------v--------------+
                 |   BOUNDED WORKER POOL        |  permits = concurrency limit
                 |   (owned by sandbox)         |
                 +------+------------+----------+
                        |            |
                  acquire permit  acquire permit   (surplus waits for a permit)
                        |            |
                   WORKER A      WORKER B
                   cloned        cloned
                   engine+scope  engine+scope
                        |            |
                   agent() in    agent() in
                   runner        runner
                   (resolve def  (resolve def
                    via subagents) via subagents)
                        |  BLOCKS     |  BLOCKS
                        v            v
            +-----------+------------+------------+
            |        async bridge boundary        |
            |  runner awaits Host Port (async)     |
            |  over the JSON-RPC Bridge:            |
            |  SubagentSpawner / WorkspaceIsolator  |
            +-----------+------------+------------+
                        |            |
                  (TypeScript shell drives an in-process Pi
                   session; git worktree / jj workspace for isolation)
                        |            |
                   SubagentOutcome resumes the worker
                        |            |
                   release permit  release permit
                        +-----+------+
                              |
                  results collected at the barrier
                              |
                    back to the orchestrator scope
                              |
                        driver -> RunOutcome
```

The orchestrator thread and every worker run the same engine configuration and the
same hard limits ([03 — Execution Engine](03-execution-engine.md)). A nested child
workflow run through the `workflow` primitive runs inline, one level deep, sharing the
parent's concurrency budget, agent counter, cancellation signal, and token budget; it
does not spawn a second orchestrator thread or a second pool. The `Agent` tool surface
(direct subagent delegation: single / parallel / chain) shares the same `subagents`
registry and the same `SubagentSpawner` port; its own concurrency bounds are described
in [09 — Control Surface and Approval](09-control-surface-and-approval.md) and
[13 — Subagents](13-subagents.md).

## 5. Dependency diagram

The arrows point inward. `control` is the outer edge of the core; `host` is the inner
edge; `bridge` carries `host` calls out to the shell. No edge points outward to a
concrete adapter, and no cycle exists.

```
   TypeScript adapter shell  ==(JSON-RPC Bridge)==>  bridge module
        ^                                                |
        |  Host Port results                             v
        |                                          (binds proxies)
        |                                                |
   +---------+        +----------+        +---------+     v
   | control | -----> |  driver  | -----> | sandbox | --> engine limits + worker pool
   +----+----+        +----+-----+        +----+----+
        |  \  \            |  \                | \
        |   \  \           |   \               |  \--> primitives --> runner --> subagents
        |    \  \          |    \              |
        v     \  \         v     \             v
   +---------+ \  \   +---------+  \      +-----------+        +-----------------+
   | observe | \  \   | journal |   \     | primitives|        |   budget        |
   +----+----+  \  \  +----+----+    \    +-----+-----+        +--------+--------+
        |        \  \      |          \         |                       |
        v         \  v     v           v        v                       v
   (Telemetry)    (subagents)     (SessionStore,  (WorkflowRegistry)  (TokenMeter)
                  registry        Clock)
                  reaches
                  SessionStore,
                  Settings
                                  \                                    /
                                   \                                  /
                                    v                                v
                              runner --> (SubagentSpawner, WorkspaceIsolator,
                                          PermissionGate)
                                              \
                                               v
                            +------------------------------------------+
                            |                  host                    |
                            |  (the Host Port trait boundary; the only |
                            |   thing every module ultimately reaches; |
                            |   carried out over the Bridge)           |
                            +------------------------------------------+
```

Reading the diagram:

- `control` depends on `driver`, `subagents`, `manifest`, `script`, `journal`, and
  `observe`, plus the `Settings`, `PermissionGate`, `SessionStore`,
  `WorkflowRegistry`, and `Telemetry` ports. It serves both the `RunWorkflow` and the
  `Agent` surfaces.
- `driver` wires `sandbox`, `primitives`, `journal`, and `budget` together and reaches
  `SessionStore`, `Clock`, and `Settings`.
- `sandbox` configures the engine and owns the worker pool; it depends on `script` and
  `primitives` and reads `Settings` for limit overrides.
- `primitives` depends on `runner`, `budget`, and `observe`, and reaches
  `WorkflowRegistry` to run a saved child workflow.
- `runner` depends on `subagents` to resolve a definition and compute the allowlist,
  and reaches `SubagentSpawner`, `WorkspaceIsolator`, and `PermissionGate`; the
  concurrency limiter is internal to `sandbox`.
- `subagents` reaches `SessionStore` and `Settings` to scan the user and project Pi
  agents directories under the discovery/precedence rule.
- `budget` reaches `TokenMeter`; `journal` reaches `SessionStore` and `Clock`;
  `observe` reaches `Telemetry`.
- Every reach to a port resolves through `host`, the inner edge that depends on
  nothing, and is carried to the shell by `bridge`.

## 6. What this delta does not change

This page changes none of the principles or contracts owned elsewhere. The engine
configuration, the worker-pool mechanics, the progress-callback checkpoint, and the
`RunOutcome` shape are owned by [03 — Execution Engine](03-execution-engine.md). The
trait signatures and invariants are owned by [08 — Host Port](08-host-port.md). The
inward dependency rule and the module roster are owned by the global
[architecture-principles.md](../../specs/architecture-principles.md). The journal,
`StepKey` chaining, and replay are owned by
[07 — Journal and Resume](07-journal-and-resume.md). The gating order, approval flow,
and persistence for both surfaces are owned by
[09 — Control Surface and Approval](09-control-surface-and-approval.md). The subagent
definition format, discovery and precedence, registry, allowlist resolution, context
modes, and isolation are owned by [13 — Subagents](13-subagents.md). The shell, the
Pi SDK bindings, the Bridge protocol, and packaging are owned by
[14 — Pi Integration and Packaging](14-pi-integration-and-packaging.md). This page only
maps those onto concrete crate modules, the port-holding modules, the process split,
and the thread topology.

## Assumptions and open questions

**Assumptions**

- The TypeScript shell starts the Rust core, opens the Bridge, and injects every Host
  Port adapter as a Bridge-backed proxy at the `control` boundary; the core constructs
  no adapter and resolves no port by name.
- A single instance of each port is shared across the orchestrator thread and the
  worker pool, as the object-safe `Send + Sync` constraint in
  [08 — Host Port](08-host-port.md) permits.
- The worker pool, the engine clones, and the permit pool all live within the Rust core
  process for the run; the shared token pool is a per-turn process resource
  ([06 — Budgets and Limits](06-budgets-and-limits.md)).
- A nested child workflow reuses the parent's orchestrator and pool rather than
  starting its own, consistent with single-level nesting.
- The `Agent` tool surface and the `RunWorkflow` surface share one `subagents`
  registry and one `SubagentSpawner` port, so a definition resolves identically from
  either entry point.

**Decisions**

- _TypeScript shell, Rust core, one Bridge._ **Pi loads the TypeScript shell; the shell
  bridges to a pure Rust core over line-delimited JSON-RPC on stdio.** The shell holds
  every Pi SDK touch and the core holds every workflow and subagent decision, so the
  core stays host-agnostic and testable behind the Host Port traits.
- _One core crate, modules map to the roster._ **The global module roster maps
  one-to-one onto Rust core modules, plus `subagents` and `bridge`.** A single mapping
  keeps the dependency rule auditable: a module boundary is also a compilation
  boundary, so an outward edge or a cycle is visible at the crate graph.
- _Two public surfaces._ **`host` and `control` are the only public boundaries of the
  core.** The shell satisfies `host` over the Bridge and invokes `control`; everything
  else is internal, so the port boundary and the invocation boundary are the only two
  the shell sees.
- _Ports injected once at `control`._ **Bridge-backed adapters enter at the `control`
  surface and thread down through `driver`.** A single injection point keeps
  construction in one place and the dependency arrow pointing inward; no inner module
  reaches outward for an adapter.
- _`runner` owns the async boundary._ **The async bridge to `SubagentSpawner` and
  `WorkspaceIsolator`, carried over the JSON-RPC Bridge, lives only in `runner`.**
  Concentrating the blocking-on-async crossing in one module keeps the rest of the core
  synchronous and the concurrency model a single bounded pool.

**Open questions**

- (None at this stage.)
