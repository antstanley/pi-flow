# Architecture Principles

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** Repo-wide

This page states the architecture principles for the Pi Flow extension to
the Pi agent harness. It governs every per-app spec. The principles here are
binding: a per-app page that shadows a topic refines these rules but never
contradicts them. Concrete entity shapes live in
[the domain model](../pi-flow/specs/01-domain-model.md); concrete
constant values live in
[the per-app development page](../pi-flow/specs/12-development.md).

Pi Flow lets a model author a small orchestration program at runtime.
The harness executes that program unattended, deterministically, and within hard
resource bounds. The program fans out subagents and combines their results, then
returns a single value plus a stream of progress events. The extension is written
in Rust. It does not spawn subagents or own sessions itself; it reaches every host
capability through a narrow port boundary.

## 1. The five principles

1. **Hexagonal layering.** A pure core depends only on Host Port traits. The host
   provides the adapters that implement those traits.
2. **Deterministic by construction.** The core's script surface offers no clock and
   no randomness. Effects reach a script only through injected primitives.
3. **Bounded everything.** Every loop, buffer, queue, recursion depth, string, and
   collection has an explicit limit. There are no unbounded resources.
4. **Errors as values.** The core surfaces failure as typed results, not panics.
5. **Inward dependency.** Modules depend toward the core. The core never depends on
   an adapter.

The concurrency model and the unattended-execution property follow from these
principles and are stated in sections 7 and 8.

## 2. Hexagonal layering: core and ports

The extension is a hexagon. Inside sits a pure core. On the boundary sit the Host
Port traits. Outside sit adapters, which the host (Pi) supplies.

```
                +-------------------------------------------------+
                |                  ADAPTERS (host)                |
                |   SubagentSpawner   Settings   PermissionGate   |
                |   SessionStore   TokenMeter   Telemetry         |
                |   WorkspaceIsolator   WorkflowRegistry   Clock  |
                +------------------------+------------------------+
                                         |  implements
                                         v
                +-------------------------------------------------+
                |                  HOST PORT (traits)             |   boundary
                +------------------------+------------------------+
                                         ^  depends on (only)
                                         |
                +------------------------+------------------------+
                |                   PURE CORE                     |
                |   manifest  script  sandbox  primitives         |
                |   runner  driver  journal  budget               |
                |   control  observe                              |
                +-------------------------------------------------+
```

The core owns: script parsing, the sandbox and engine, the orchestration
primitives, the run driver, budgets and limits, the journal and resume machinery,
the control surface, the approval request shape, and the observability model. The
core does not own: subagent spawning, session storage, token accounting, the
permission decision, workspace isolation, or timestamps. Those are host
responsibilities reached through the Host Port. The full trait signatures and
invariants live in [the Host Port page](../pi-flow/specs/08-host-port.md).

Why a port boundary. The extension is host-agnostic. Every host capability is a
trait object. Pi provides the adapters; a different host could provide its own. The
core compiles, tests, and reasons against the traits, not against any one host. A
core function never names a concrete adapter type.

## 3. Determinism as a design property

A script cannot read the wall clock and cannot generate randomness. The engine does
not provide those facilities; they are absent rather than restricted. Any time or
randomness a script needs is passed in through `args` (the caller-supplied input)
or derived from the per-call index or label. This absence is what makes replay
sound: the same script with the same `args` produces the same sequence of agent
calls, and therefore the same sequence of content-addressed StepKeys, every time it
runs.

The host owns the one clock in the system, the `Clock` port. It stamps record
timestamps outside the sandbox. The `Clock` port is host-side only. It is never
exposed to scripts. The same separation applies to any nondeterministic input: it
enters as data through a port or `args`, never as an ambient capability inside the
engine.

No hidden I/O. The sandbox has no filesystem, network, clock, environment, or
process access. The only effects available to a script are the injected primitives
listed in [the script contract](../pi-flow/specs/02-script-contract.md):
`agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`, `budget`, and `args`.
The engine registers those primitives plus pure value operations and nothing else.

Determinism is also a gating condition. The control surface rejects a script whose
body reads time or randomness before the run starts; see
[the control surface page](../pi-flow/specs/09-control-surface-and-approval.md).

## 4. Bounded resources

Every resource has an explicit, enforced ceiling. The core never allocates without a
bound. The categories:

| Resource class            | Bound enforced by                               |
| ------------------------- | ----------------------------------------------- |
| Script source size        | A maximum script byte count                     |
| Engine operations         | A maximum operation count per run               |
| Call and expression depth | A maximum nesting depth                         |
| String size               | A maximum string length                         |
| Array and map size        | A maximum collection size                       |
| Wall time                 | A periodic engine progress callback             |
| Agent calls               | An agent-call cap guard before each spawn       |
| Token spend               | A budget guard before each spawn                |
| Stall and respawn         | A stall timeout and a maximum respawn count     |
| Log retention             | A bounded log buffer                            |
| Concurrency               | A permit pool sized to the concurrency limit    |
| Workflow nesting          | One level deep (a child cannot call `workflow`) |

The principle is that a script author can never request an unbounded resource. The
agent-call cap and the token budget are the two guards that run before every spawn;
their semantics live in
[the budgets and limits page](../pi-flow/specs/06-budgets-and-limits.md).
The logical names of these limits are stable across the spec set; the concrete
values are not fixed here. They live in the per-app
[development page](../pi-flow/specs/12-development.md) so that a single
table is the source of truth for numbers. Prose pages cite the logical name; the
development page binds it to a value.

A note on the budget pool. The token budget is turn-scoped and shared. The main
harness loop and all workflows on the turn draw from one pool; it is not per-workflow.
A workflow run inherits the remaining budget at the moment it starts. Once spend
reaches the total, further agent calls fail with a budget error; in-flight agents
finish and their results are preserved.

## 5. Errors as values, not panics

Across the core, failure is a typed result. Functions return outcomes; they do not
panic to signal an expected error. Two illustrative contracts:

- The manifest parser returns a `ParsedScript` or a `ManifestError`. It never panics.
  A malformed manifest is a value the caller inspects, not a crash.
- The run driver returns a `RunOutcome`. On success it carries `result`,
  `agent_count`, `logs`, `failures`, and `duration_ms`. On failure it carries the
  same shape with an error and no result. A cancelled run returns a cancelled
  outcome; agents already returned are preserved.

Failure does not abort more than it must. A thunk passed to `parallel` that errors
yields unit in its slot and is recorded as a failure; it does not abort the barrier.
A `pipeline` item that fails or runs over budget yields unit; later stages for that
item are skipped, but other items proceed. A stage that returns unit short-circuits
that item. The orchestration primitives convert local failure into a recorded unit
result rather than unwinding the whole run; see
[the orchestration primitives page](../pi-flow/specs/04-orchestration-primitives.md).

Panics are reserved for programmer errors that violate an internal invariant, in the
spirit of the
[development guidelines](development-guidelines.md). Defensive assertions guard
invariants; they are not the mechanism for handling expected, script-author-visible
failures. The gating path in the control surface assigns each distinct failure a
stable error code rather than a panic.

## 6. Module layout at a principles level

The core is organized into modules. Each module depends inward: toward the domain
vocabulary and the Host Port traits, never toward an adapter, and never in a cycle.
The layout:

| Module       | Responsibility                                                                                 |
| ------------ | ---------------------------------------------------------------------------------------------- |
| `manifest`   | Parse and validate the manifest header; return value-typed errors.                             |
| `script`     | Compile the body to a reusable AST; cache it; hold the ScriptBody.                             |
| `sandbox`    | Configure the engine, determinism, the resource limits, the worker pool.                       |
| `primitives` | Implement `agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`, `budget`, `args`.       |
| `runner`     | Run one agent: spawn, structured return, stall, respawn, throttle, isolation.                  |
| `driver`     | Assemble the sandbox, run the orchestrator thread, return the RunOutcome, handle cancellation. |
| `journal`    | Hold the RunJournal and RunRecord; compute the StepKey; replay.                                |
| `budget`     | Hold the Budget; bind to the TokenMeter port; run the two guards.                              |
| `control`    | The RunWorkflow tool: gating, approval, registry, persistence.                                 |
| `observe`    | The ProgressEvent and TelemetryEvent models.                                                   |
| `host`       | The Host Port trait definitions.                                                               |

Dependency direction. `host` defines the traits and depends on nothing in the core.
Every other module may depend on `host` (the trait boundary) and on the shared
domain vocabulary. No module depends on a concrete adapter. `primitives` depends on
`runner`, `budget`, and `observe`; `runner` depends on the `SubagentSpawner`,
`PermissionGate`, `WorkspaceIsolator`, and `ConcurrencyLimiter` surfaces through
`host`; `driver` wires `sandbox`, `primitives`, `journal`, and `budget` together;
`control` sits at the outer edge of the core and depends on the rest plus the
`Settings`, `SessionStore`, `WorkflowRegistry`, and `Telemetry` ports. The arrows
point inward; a cycle is a layering defect.

```
control --> driver --> sandbox --> engine limits + worker pool
   |          |  \--> primitives --> runner --> (Host Port: SubagentSpawner)
   |          |          \--> budget --> (Host Port: TokenMeter)
   |          \--> journal --> StepKey + replay
   \--> observe        (all modules) --> host (trait boundary only)
```

The full crate and module wiring, with the concrete adapter bindings, lives in
[the per-app architecture page](../pi-flow/specs/11-architecture.md). This
page fixes only the dependency rule and the module roster.

## 7. Concurrency principles

Three rules govern concurrency. Each is stated once here and refined in
[the execution engine page](../pi-flow/specs/03-execution-engine.md).

**One orchestrator per run.** The top-level script runs on a dedicated orchestrator
thread with one engine instance and one scope. There is exactly one orchestrator per
run. The orchestrator authors the program flow; it does not itself run the agent
work concurrently in its own scope.

**A bounded worker pool.** `parallel` and `pipeline` submit their closures to a
bounded worker pool. Each worker evaluates a closure on its own cloned engine
instance with a cloned snapshot of the enclosing scope. A permit pool sized to the
concurrency limit caps how many run at once. Because closures run on cloned scopes,
a mutation inside a concurrent closure is not visible to the parent or to sibling
closures. The canonical pattern is to return values from closures and combine them
after the barrier. Genuine shared accumulation uses a host-provided synchronized
collector handle exposed as a primitive; that is the documented escape hatch, not
the default.

```
orchestrator thread (one engine, one scope)
        |
        |  parallel(thunks) / pipeline(items, stages...)
        v
  +-----------------------------+
  |  bounded worker pool         |   permits = concurrency limit
  |  worker: cloned engine +     |
  |          cloned scope snapshot|
  +--------------+--------------+
                 |  agent(prompt, options)
                 v   (blocks this worker)
        Host Port: SubagentSpawner (async)
```

**Blocking at the host boundary.** An `agent` call inside a worker blocks that worker
until the subagent outcome is available. The host bridges its asynchronous subagent
runner to this blocking call. Effective concurrency is therefore the smaller of the
pool size and the number of in-flight agents. Every spawn passes through the permit
pool, so the concurrency limit caps both worker occupancy and in-flight subagents.

Cancellation is cooperative. A cancellation signal aborts in-flight agents, trips the
engine progress callback to stop further script execution, and causes the driver to
return a cancelled outcome. Agents that already returned are preserved. No part of
the core busy-waits or polls a clock to cancel; cancellation rides the same progress
callback that enforces wall time.

## 8. Unattended, deterministic execution

The properties above combine into the headline guarantee. Once the program is handed
off, orchestration runs in code, consuming zero model turns per step. The run is
deterministic because the engine offers no clock and no randomness, so replay
reproduces the same StepKey sequence. The run is bounded because every resource has a
ceiling. The run is observable because it emits a stream of progress events and is
journaled so it can be resumed and replayed. The journal, StepKey chaining, and the
divergence rule that lets the longest unchanged prefix replay instantly live in
[the journal and resume page](../pi-flow/specs/07-journal-and-resume.md).

## Assumptions and open questions

**Assumptions**

- The host supplies a faithful adapter for every Host Port trait. The core's
  guarantees hold only when the `SubagentSpawner` honors cancellation and the
  `TokenMeter` reports turn-scoped output tokens accurately.
- Available parallelism is queryable by the host so the default concurrency can be
  derived; the floor still applies when parallelism is low.
- One process hosts one harness turn; the shared token pool is a per-turn process
  resource, not a cross-process one.

**Decisions**

- _Hexagonal over layered._ **A pure core behind Host Port traits.** A trait boundary
  keeps the core host-agnostic, testable against fakes, and free of any concrete
  adapter dependency.
- _Determinism by absence._ **The engine provides no clock or randomness at all.**
  Removing the facility, rather than restricting it, is what makes replay sound and
  what lets the control surface gate nondeterministic scripts statically.
- _Errors as values across the core._ **Typed outcomes, panics only for invariant
  violations.** Expected failures are inspectable values; panics signal programmer
  error, matching the development guidelines.
- _Bounded worker pool with cloned scopes._ **Concurrency through cloned engine
  instances, combine after the barrier.** Cloned scopes remove shared-mutable-state
  hazards by construction; the synchronized collector is the single, documented
  escape hatch.
- _Constants live per-app._ **Logical names here, concrete values in the development
  page.** One table owns the numbers, so prose pages never drift on a value.

**Open questions**

- (None at this stage.)
