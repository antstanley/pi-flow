# 08 — Host Port

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page defines the Host Port: the narrow set of trait objects through which the
Rust core reaches every host capability it cannot own. The core parses scripts,
runs the engine, drives runs, journals them, enforces budgets, and owns the
subagent subsystem; it does not itself spawn subagents, own sessions, account
tokens, mint identifiers, read a clock, or create an isolated working copy. Each of
those is a host capability exposed as a trait. The TypeScript adapter shell
supplies the concrete adapters that implement these traits against Pi.

The Host Port is the core's only outward dependency, and it is the Rust-core side
of the JSON-RPC Bridge. The core never calls Pi directly: it emits Host Port
requests over the Bridge, and the shell forwards each to the matching Pi facility
and returns the result. Subagent spawning is supplied by this extension because Pi
has no native subagent primitive; the shell runs each subagent on Pi's in-process
agent-session primitive, but the orchestration of subagents is the core's, behind
`SubagentSpawner`.

The dependency direction is one-way. The core depends only on the trait
definitions on this page and never on a concrete adapter. This is the ports-and-
adapters boundary described in the global
[architecture-principles.md](../../specs/architecture-principles.md); the concrete
wiring of adapters into the core, the shell, and the Bridge is in
[11 — Architecture](11-architecture.md), and the Pi SDK bindings for each adapter
are in [14 — Pi Integration and Packaging](14-pi-integration-and-packaging.md).

The entities carried across this boundary (`SubagentRequest`, `SubagentOutcome`,
`AgentOptions`, `IsolationMode`, `IsolationBackend`, `RunId`, `TelemetryEvent`, and
the rest) are defined in [01 — Domain Model](01-domain-model.md). This page defines
the operations, not the data shapes; it references the canonical names.

## Boundary overview

```
              Pi Flow core (pure, Tiger Style)
   parser · engine/sandbox · primitives · runner ·
   driver · journal · budget · step-key · subagents · control
                        |
                        | emits Host Port requests only
                        v
+--------------------------------------------------------------+
|                        Host Port                             |
|  SubagentSpawner   Settings        PermissionGate            |
|  SessionStore      TokenMeter      Telemetry                 |
|  WorkspaceIsolator WorkflowRegistry Clock (host-side only)   |
+--------------------------------------------------------------+
                        |
                        | line-delimited JSON-RPC over stdio (the Bridge)
                        v
              TypeScript adapter shell (the Pi extension)
                        |
                        | maps each port to a Pi facility
                        v
                 Pi agent harness (SDK)
```

The core holds each port as a trait object (`Arc<dyn Trait>` or `&dyn Trait`).
Every port that the core stores and shares across the orchestrator thread and the
worker pool is object-safe and `Send + Sync`. Methods that perform host work the
runner must await are `async` (expressed below with `async fn` in a trait; the
adapter desugars to a returned future, and the future is dispatched as a Bridge
request). Methods that are pure lookups or accessors are synchronous; the shell
serves them from cached state where the Bridge round trip would otherwise block a
worker.

## Port catalog

| Port                | Purpose                                                        | Used by core module      | Pi facility the shell maps it to                                   |
| ------------------- | -------------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------ |
| `SubagentSpawner`   | Run the model + tool loop for one subagent.                    | runner                   | Pi's in-process agent-session primitive (createAgentSession-style) |
| `Settings`          | Read-only policy and configuration.                            | control, driver, sandbox | Pi settings (layered global + project)                             |
| `PermissionGate`    | Resolve an invocation to `Deny`/`Ask`/`Allow`; add rules.      | control                  | Pi settings + the shell's approval flow                            |
| `SessionStore`      | Directory roots, `RunId` minting, script and transcript paths. | driver, journal, control | Pi's session manager and data directories                          |
| `TokenMeter`        | Turn-scoped output-token accounting feeding the `Budget`.      | budget                   | Pi session usage events                                            |
| `Telemetry`         | Sink for `TelemetryEvent`.                                     | observe                  | Pi event bus                                                       |
| `WorkspaceIsolator` | Create and clean up an isolated working copy.                  | runner                   | git worktrees or jj workspaces                                     |
| `WorkflowRegistry`  | Resolve a saved workflow by name; enumerate names.             | control, primitives      | Pi data directories (project and user workflow sets)               |
| `Clock`             | Host-side timestamps for records. Never exposed to scripts.    | driver, journal          | system clock                                                       |

The core never assumes which adapter implements a port. It assumes only the
signatures, responsibilities, and invariants stated here. The shell's job is to
satisfy them against Pi, and nothing in the core changes if Pi's facility changes
behind a stable adapter.

## SubagentSpawner

The single most important port. It runs the model and tool loop for one subagent
and returns the outcome. The agent runner ([05 — Agent Runner](05-agent-runner.md))
calls `spawn` once per attempt; the host owns everything inside the subagent. Pi
has no native subagent primitive, so this port is what makes subagents real: the
shell maps `spawn` onto Pi's in-process agent-session primitive
(createAgentSession-style), constructing a fresh in-memory session per subagent
with the resolved tool allowlist applied at construction.

```rust
#[async_trait]
pub trait SubagentSpawner: Send + Sync {
    /// Run one subagent to completion and return its outcome.
    /// Cancellation is delivered out of band through the request's run scope;
    /// an aborted attempt resolves to a cancelled SubagentOutcome.
    async fn spawn(&self, request: SubagentRequest) -> SubagentOutcome;
}
```

Responsibilities:

- Drive the model + tool loop for the prompt, `resolved_tools`, model, context
  mode, and isolation given in the `SubagentRequest` (the request now carries
  `context_mode` and `resolved_tools`; see [01 — Domain Model](01-domain-model.md)).
  In `Fork` context the shell branches a snapshot of the parent conversation into
  the child; in `Fresh` it starts an empty in-memory session.
- Apply the fixed directive the core sets in `system_directive`: the subagent's
  final text is the return value, returned verbatim; it outputs literal results
  with no human-facing chatter; when a `schema_tool` is present, the subagent must
  call the structured-return tool exactly once.
- Record output tokens against the turn through the same accounting the
  `TokenMeter` reports (Pi session usage events), so `Budget.spent()` reflects this
  attempt.
- Write the subagent transcript under the location the `SessionStore` provides for
  this `run_id` and `agent_index`.

Invariants the core relies on:

- `spawn` does not panic. A failure is reported inside the returned
  `SubagentOutcome`, not as a panic or a Bridge transport error the core must
  interpret.
- The outcome carries the model-side accounting: the value (text or the structured
  value validated against the schema), tokens, tool-call count, stop reason, and
  stall state. The runner combines this with its own tracking — duration, skipped
  flag, structured-return attempt count, and last structured input — to populate the
  `AgentResult` ([01 — Domain Model](01-domain-model.md)).
- When `schema_tool` is set and the subagent completes a valid structured-return
  call, the outcome's value is the validated structured value. When it does not,
  the outcome reports the absence so the runner can apply the nudge and retry
  policy ([05 — Agent Runner](05-agent-runner.md)); the spawner does not itself
  implement the nudge ceiling.
- A cancelled attempt resolves; it never hangs. The runner relies on cancellation
  causing `spawn` to return so in-flight workers unwind.

What the core supplies and assumes: the core assembles the `SubagentRequest`
(prompt, directive, `resolved_tools`, model, optional `schema_tool`,
`context_mode`, isolation, `run_id`, `agent_index`) and never reaches into the
model API directly. The tool allowlist is computed by the core's subagent subsystem
([13 — Subagents](13-subagents.md)) and passed at session construction; the shell
applies it, it does not recompute it. The stall watchdog, respawn ceiling, and
throttle heuristic live in the runner, not in the spawner; the spawner only needs
to run one attempt and report what happened.

## Settings

Read-only policy and configuration. The control surface, driver, and sandbox read
settings to gate, to pick defaults, and to apply concrete limit overrides. The
shell serves these from Pi settings, deep-merged across the global and project
layers.

```rust
pub trait Settings: Send + Sync {
    /// Whether Pi Flow is disabled by a managed policy setting.
    fn is_policy_disabled(&self) -> bool;

    /// Whether the capability is enabled for the current session
    /// (org capability, availability, and the per-session toggle together).
    fn is_enabled_for_session(&self) -> bool;

    /// The host's main model, used when AgentOptions.model is unset.
    fn default_model(&self) -> ModelId;

    /// Whether the keyword-trigger suggestion is on.
    fn keyword_trigger_enabled(&self) -> bool;

    /// Concrete override for a named limit, or None to use the logical default.
    fn limit_override(&self, key: LimitKey) -> Option<u64>;
}
```

Responsibilities and invariants:

- Reads are pure and side-effect free; calling a getter never changes host state.
- `is_policy_disabled` and `is_enabled_for_session` are the first two gating
  checks the control surface consults, in that order
  ([09 — Control Surface and Approval](09-control-surface-and-approval.md)).
- `limit_override` lets the host raise or lower a logical constant
  ([06 — Budgets and Limits](06-budgets-and-limits.md)). When it returns `None`,
  the core uses the logical default for that key. The override never removes a
  bound; an unbounded value is not expressible through this port.
- `default_model` is the model the runner uses when `AgentOptions.model` is unset.

What the core assumes: settings can be read on any thread at any time, including
on a worker while resolving `AgentOptions`. To keep these synchronous reads off the
Bridge's request path, the shell snapshots the merged Pi settings at run start and
serves the getters from that snapshot; the values are stable for the duration of a
run, so the core reads them when it needs them and does not subscribe to change.

## PermissionGate

Resolves whether a tool or command invocation may proceed, and applies rule
additions when the user chooses to remember a decision. The shell backs this with
Pi settings for stored rules and with its own approval flow for the `Ask` path; the
same gate serves both registered surfaces (the RunWorkflow tool and the Agent
tool).

```rust
pub enum PermissionDecision {
    Deny,
    Ask,
    Allow,
}

pub trait PermissionGate: Send + Sync {
    /// Resolve an invocation against the name-keyed rules.
    fn resolve(&self, name: &str, request: &ApprovalRequest) -> PermissionDecision;

    /// Add an allow rule keyed by name (e.g. always-allow a named workflow).
    fn allow_always(&self, name: &str);
}
```

Responsibilities and invariants:

- `resolve` is keyed by name (the workflow, subagent definition, or command name)
  and returns exactly one of `Deny`, `Ask`, `Allow`. `Deny` stops the run; `Allow`
  proceeds without an approval prompt; `Ask` causes the control surface to present
  the `ApprovalRequest` and await an `ApprovalDecision`.
- `allow_always` records a persistent allow rule for the named item. It is called
  when the user selects "Always allow this named workflow" in the approval flow.
  After it returns, a later `resolve` for the same name returns `Allow`.
- The gate is the only place rule state changes. The core does not store or
  interpret rules itself; it asks and obeys.

What the core assumes: the mapping from a name to a decision is the host's; the
core supplies the name and the `ApprovalRequest` context (manifest, parsed phase
list, usage warning) and renders the outcome. The approval choices and their
effects, shared across both tools, are specified in
[09 — Control Surface and Approval](09-control-surface-and-approval.md).

## SessionStore

Owns the session and run directory roots, mints the `RunId`, and resolves the
on-disk locations the journal and runner write to. The shell maps this onto Pi's
session manager and data directories. The `RunId` is the only identifier a caller
needs, and the resume token is that `RunId`.

```rust
pub trait SessionStore: Send + Sync {
    /// Mint a fresh opaque, URL-safe RunId for a new run.
    fn mint_run_id(&self) -> RunId;

    /// The directory for a run's journal and record:
    /// <session>/workflows/runs/<run_id>/
    fn run_dir(&self, run_id: &RunId) -> PathBuf;

    /// The persisted-script path for an invocation:
    /// <session>/workflows/scripts/<slug>-<run_id>.rhai
    fn script_path(&self, slug: &str, run_id: &RunId) -> PathBuf;

    /// The directory under the run where subagent transcripts are written.
    fn transcript_dir(&self, run_id: &RunId, agent_index: u32) -> PathBuf;
}
```

Responsibilities and invariants:

- `mint_run_id` returns an opaque, URL-safe token. The core treats it as opaque
  and never parses or constructs it. Two calls return distinct tokens.
- `run_dir` is stable for a given `RunId`: resuming with a prior `RunId` reopens
  the same directory. This is what makes resume same-session and idempotent on the
  directory ([07 — Journal and Resume](07-journal-and-resume.md)).
- The journal at `<run_dir>/journal.jsonl` and the record at
  `<run_dir>/record.json` are written by the core; the store only provides the
  paths and the directory roots. Directories are created mode `RUN_DIR_MODE` and
  files mode `RUN_FILE_MODE` (the constants in
  [06 — Budgets and Limits](06-budgets-and-limits.md)); the store honors those
  modes when it creates roots, and the core honors them when it creates the
  per-run files.
- `script_path` is returned on every invocation so the caller can edit and re-run.

What the core assumes: the session directory exists and is writable. The shell
roots these paths under the Pi data directory for the active session tree. Path
resolution is pure; minting is the only state-changing method. The core does not
assume a particular filesystem layout beyond the four shapes above.

## TokenMeter

Turn-scoped output-token accounting. It is the source the `Budget` handle reads,
and it spans the whole harness for the turn, not one workflow. The shell feeds it
from Pi session usage events.

```rust
pub trait TokenMeter: Send + Sync {
    /// The turn's output-token target, or None when no target is set.
    fn total(&self) -> Option<u64>;

    /// Output tokens spent this turn across the whole harness:
    /// the main loop and all workflows share one pool.
    fn spent(&self) -> u64;
}
```

Responsibilities and invariants:

- `total` mirrors `Budget.total`: a number when a target is set, `None` when none
  is. `spent` mirrors `Budget.spent()`. The budget module derives `remaining()` as
  `max(0, total - spent())` when `total` is set and unbounded otherwise
  ([06 — Budgets and Limits](06-budgets-and-limits.md)).
- The pool is shared. `spent` counts the main loop's output and every workflow's
  output, including nested child workflows. A child workflow run inline shares this
  same meter and the same counter.
- Reads are monotonic within a turn: `spent` does not decrease while a turn runs.

What the core assumes: the meter is the single authority on the token pool. The
shell keeps the counter current from Pi session usage events so the synchronous
getters never block on the Bridge. The core reads it to evaluate the budget guard
before each spawn and never tracks tokens independently. The `Budget` exposed to
scripts is a thin read-only view over this port.

## Telemetry

A sink for `TelemetryEvent`. The observability module ([10 — Observability](10-observability.md))
emits events; the shell routes them to the Pi event bus.

```rust
pub trait Telemetry: Send + Sync {
    /// Record one telemetry event. Fire-and-forget from the core's view.
    fn emit(&self, event: TelemetryEvent);
}
```

Responsibilities and invariants:

- `emit` does not block run progress and does not fail back into the core. A
  telemetry failure is the host's concern and never aborts a run.
- The core emits events in the `workflow.` namespace (`launched`, `completed`,
  `phase_completed`, `agent_cap_exceeded`, `budget_cap_exceeded`,
  `journal_respawn`, `saved`, `keyword_suggested`, `usage_warning_acknowledged`)
  and events in the `subagent.` namespace (`spawned`, `completed`, `failed`,
  `definition_saved`, `recursion_depth_exceeded`), each defined with its payload in
  [10 — Observability](10-observability.md).
- The core never reads telemetry back; it is write-only across this port.

What the core assumes: the sink accepts events from any thread, including workers,
without ordering guarantees the core depends on. The shell publishes each onto the
Pi event bus. Progress events that drive the live UI are a separate stream; this
port carries telemetry only.

## WorkspaceIsolator

Optional. Creates and cleans up an isolated working copy for
`IsolationMode::Workspace(backend)`. Absent when the host offers no workspace
isolation, in which case only `IsolationMode::None` is available. The shell
implements it with git worktrees or jj workspaces, choosing the backend by
`IsolationBackend` (`GitWorktree | JjWorkspace`), auto-detected from the repository
type. The isolated copy is created as a sibling directory, and the subagent runs
with its working directory pointed there.

```rust
#[async_trait]
pub trait WorkspaceIsolator: Send + Sync {
    /// The isolation backends this adapter can serve, in detection order.
    /// The core asks before resolving Workspace isolation for a request.
    fn supported_backends(&self) -> &[IsolationBackend];

    /// Create an isolated working copy for one subagent attempt using the
    /// resolved backend (a git worktree or a jj workspace).
    async fn create(
        &self,
        backend: IsolationBackend,
        run_id: &RunId,
        agent_index: u32,
    ) -> WorkspaceHandle;

    /// Tear down the working copy. Always called for a handle that was created,
    /// including on error or cancellation. An untouched copy is cleaned up;
    /// changes are preserved on success.
    async fn cleanup(&self, handle: WorkspaceHandle);
}
```

Responsibilities and invariants:

- `supported_backends` reports which of `GitWorktree` and `JjWorkspace` the host
  can serve, in the order the shell auto-detects them from the repository type. The
  core consults it when resolving `IsolationMode::Workspace`; a request for an
  unsupported backend is a resolution-time error, not a runtime panic.
- `create` yields a handle the runner passes into the `SubagentRequest.isolation`
  so the subagent operates on the isolated sibling copy, not the live workspace.
  The handle names the working directory the spawner points the subagent at.
- Every created handle is cleaned up exactly once. The runner calls `cleanup` in
  all terminal paths of the attempt: success, error, stall, and cancellation. On
  cleanup the shell preserves changes when the attempt succeeded and removes the
  working copy when it was left untouched.
- Creation and cleanup are isolated per attempt and per `agent_index`; two
  concurrent isolated agents do not share a working copy.

What the core assumes: when the port is absent (`Option<Arc<dyn WorkspaceIsolator>>`
is `None`) or the requested backend is unsupported, a request for
`IsolationMode::Workspace` is a resolution-time error surfaced through the control
surface, not a runtime panic. When present, isolation is the host's mechanism; the
core only orders create-before-spawn and cleanup-after-settle and never touches git
or jj directly. The backend choice and the git/jj mechanics are detailed in
[05 — Agent Runner](05-agent-runner.md) and
[11 — Architecture](11-architecture.md).

## WorkflowRegistry

Resolves a saved workflow by name and enumerates the available names. The control
surface uses it to resolve a `name` reference; the `workflow` primitive uses it to
run a saved child one level deep. The shell reads the saved set from the Pi data
directories (project and user workflow sets).

```rust
pub trait WorkflowRegistry: Send + Sync {
    /// Resolve a saved workflow's source by name, or report it is unknown.
    fn resolve(&self, name: &str) -> Result<WorkflowSource, RegistryError>;

    /// Enumerate the available saved workflow names.
    fn names(&self) -> Vec<String>;
}
```

Responsibilities and invariants:

- `resolve` returns the saved script source for a name or a `RegistryError` the
  control surface maps to its resolution-error code
  ([09 — Control Surface and Approval](09-control-surface-and-approval.md)). It
  never returns an unparsed or partial source silently; an unknown name is an
  error value, not an empty success.
- `names` enumerates what `resolve` can satisfy; the two agree at any instant.
- Resolution returns source only. Parsing the manifest and compiling the body
  remain the core's job, so a saved workflow is gated and validated like an inline
  one.

What the core assumes: resolution is read-only and pure. Saving a named workflow
to a project or user workflows directory is a host action invoked from the
approval flow; this port reads the saved set. The `WorkflowRegistry` resolves saved
workflows only; subagent definitions are resolved by the core's own
`SubagentRegistry` from the discovered agents directories
([13 — Subagents](13-subagents.md)), not through this port. The single-level
nesting rule (the `workflow` primitive is absent inside a child) is enforced by the
core, not the registry.

## Clock

Host-side timestamps. This port is never exposed to a script. Determinism depends
on scripts having no access to the wall clock; the core reads the clock only on
the driver and journal, outside the sandbox. The shell backs it with the system
clock.

```rust
pub trait Clock: Send + Sync {
    /// The current host timestamp, used to stamp records.
    fn now(&self) -> Timestamp;
}
```

Responsibilities and invariants:

- `now` is the only time source for `RunRecord.created_at` and any host-side
  timestamp on a record. The engine registers no clock primitive, so a script can
  never reach this port ([03 — Execution Engine](03-execution-engine.md),
  [02 — Script Contract](02-script-contract.md)).
- The clock is read on the driver, which assembles the record, and never inside an
  evaluated closure. Two runs of the same script with the same `args` produce the
  same `StepKey` sequence regardless of what `now` returns, because the key
  derivation never folds in time ([07 — Journal and Resume](07-journal-and-resume.md)).

What the core assumes: the clock is monotonic enough to order records by
`created_at` for display, but the core never derives control flow from it. Time is
recorded, not branched on.

## The Bridge

The Host Port is realized over the Bridge: a line-delimited JSON-RPC channel on
stdio between the Rust core and the TypeScript adapter shell. The core never calls
Pi directly. Each async port method becomes a Bridge request the shell dispatches
to the matching Pi facility; the result returns as a Bridge response. Synchronous
ports avoid the round trip by reading shell-held snapshots described above.

```
   Rust core                 Bridge                 TS shell           Pi SDK
   ---------       line-delimited JSON-RPC          --------           ------
   spawn(req)  ---> {"method":"SubagentSpawner.spawn", ...} --->  createAgentSession
       ^                                                                |
       |       <--- {"id":N,"result": <SubagentOutcome>} <-------- session events
   outcome
```

Properties the core relies on:

- One request, one response, correlated by id; the transport is the only channel
  between core and shell.
- A transport-level failure surfaces as an error value the adapter maps into the
  port's outcome type (for example a failed `spawn` resolves to a failed
  `SubagentOutcome`), never as a panic into the core.
- Determinism and replay are unaffected by the split: the journal caches subagent
  results at the `agent()` boundary, so a replayed prefix returns cached results
  without crossing the Bridge or re-running any model loop
  ([07 — Journal and Resume](07-journal-and-resume.md)).

The framing, the method-to-facility mapping, the Pi SDK bindings, and the packaging
of the shell are specified in
[14 — Pi Integration and Packaging](14-pi-integration-and-packaging.md); the core
side of the Bridge and its place in the module topology are in
[11 — Architecture](11-architecture.md).

## Why the core depends only on these ports

- Substitutability: any host that implements these ten traits over the Bridge can
  run the core. Pi, through the TypeScript adapter shell, is one such host. The
  core's tests substitute deterministic fakes for every port, which is what makes
  deterministic replay testable
  ([development-guidelines.md](../../specs/development-guidelines.md)).
- No hidden I/O: the sandbox has no filesystem, network, clock, environment, or
  process access. Every effect a run has on the world goes through a method on a
  port on this page and across the Bridge. There is no other channel.
- One-way dependency: the core names the traits; the shell's adapters name the
  core's request and outcome types. The core never names an adapter or Pi. This
  keeps the dependency arrow pointing inward, as required by
  [architecture-principles.md](../../specs/architecture-principles.md).
- Object safety: every port the core stores as a trait object is object-safe and
  `Send + Sync`, so a single instance is shared across the orchestrator thread and
  the worker pool without re-resolution. The async ports return futures the runner
  awaits on a worker, dispatched as Bridge requests; the synchronous ports are
  plain lookups served from shell snapshots.

## Assumptions and open questions

**Assumptions**

- The host can bridge its async `SubagentSpawner::spawn` to the blocking
  `agent()` call a worker makes, without the worker holding a resource the host
  needs to make progress ([03 — Execution Engine](03-execution-engine.md)).
- Output-token accounting reported by `TokenMeter` from Pi session usage events is
  the same accounting the spawner writes to, so `Budget.spent()` reflects an
  attempt as soon as it settles.
- `SessionStore` paths under the Pi data directory are stable per `RunId` for the
  life of a session, so a resume reopens the same run directory.
- When `WorkspaceIsolator` is absent or the requested `IsolationBackend` is
  unsupported, the host rejects `IsolationMode::Workspace` at resolution time
  rather than at spawn time.
- `Telemetry::emit` and `Clock::now` are safe to call from any thread the core
  runs, including workers, and the shell's snapshots keep the synchronous ports off
  the Bridge's request path.

**Decisions**

- _Ten named ports, no more._ **The Host Port is exactly the traits on this page.**
  A capability the core needs is either expressible through one of these or is not
  the core's to have; this keeps the boundary auditable and the sandbox closed.
- _The Host Port is the Bridge._ **The traits are the Rust-core side of the
  line-delimited JSON-RPC Bridge, implemented by the TypeScript adapter shell
  against Pi.** The core emits port requests; it never calls Pi directly, which is
  what lets a Rust core and a TypeScript host cooperate without coupling.
- _Subagents are this extension's, not Pi's._ **`SubagentSpawner` supplies
  subagents because Pi has no native subagent primitive.** The shell runs each on
  Pi's in-process agent-session primitive, but the orchestration is the core's.
- _Async only where the runner awaits._ **`SubagentSpawner` and `WorkspaceIsolator`
  are async; the rest are synchronous.** Pure lookups and accessors do not pay for
  a future, and the only host work a run blocks on is spawning and isolating.
- _Isolation is backend-parametric._ **`WorkspaceIsolator` serves
  `IsolationBackend::GitWorktree` and `IsolationBackend::JjWorkspace`, reporting
  which it supports.** The core picks none-or-workspace and orders create and
  cleanup; the git/jj mechanics are the shell's.
- _Clock is host-side only._ **`Clock` is a port the driver and journal use and the
  engine never registers.** This preserves determinism: records carry time, scripts
  cannot read it, and key sequences never depend on it.
- _Errors are values across the boundary._ **`spawn` reports failure inside
  `SubagentOutcome`; `resolve` returns a `RegistryError`; a Bridge transport
  failure maps to the same outcome types.** No port panics into the core, so the
  core handles host failure as data, consistent with the error-as-values principle
  in [architecture-principles.md](../../specs/architecture-principles.md).
- _Settings cannot remove a bound._ **`limit_override` adjusts a logical limit but
  cannot express an unbounded value.** Every resource stays bounded regardless of
  host configuration.

**Open questions**

- (None at this stage.)
