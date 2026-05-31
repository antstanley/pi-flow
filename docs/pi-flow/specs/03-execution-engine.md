# 03 — Execution Engine and Sandbox

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page covers how a workflow script is compiled and run: engine configuration,
sandbox hardening, the determinism guards, resource limits, the bounded-worker-pool
concurrency model, the Run Driver lifecycle, and cancellation. It owns the runtime
mechanics; it does not own the script-facing semantics ([04 — Orchestration
Primitives](04-orchestration-primitives.md)), the agent spawn lifecycle ([05 —
Agent Runner](05-agent-runner.md)), the budget accounting rules ([06 — Budgets and
Limits](06-budgets-and-limits.md)), the journal and replay machinery ([07 —
Journal and Resume](07-journal-and-resume.md)), or the Host Port traits ([08 —
Host Port](08-host-port.md)). The concrete module layout and thread topology in
context is in [11 — Architecture](11-architecture.md).

The engine is an embedded interpreter for the sandboxed scripting language. A
script is compiled once to a reusable abstract syntax tree and run by the engine
with a fixed, narrow surface. The sandbox has no filesystem, network, clock,
environment, or process access. The only effects available to a script are the
injected primitives.

## Inputs to the engine

The engine consumes a `ScriptBody`, the runnable remainder of a `ParsedScript`
after the manifest header has been split off (see [02 — Script Contract](02-script-contract.md)
and [01 — Domain Model](01-domain-model.md)). The manifest is parsed and validated
before the body is ever compiled. The engine never re-parses the manifest.

| Input               | Source                                       | Notes                                                              |
| ------------------- | -------------------------------------------- | ------------------------------------------------------------------ |
| `ScriptBody`        | `ParsedScript.body` from the manifest parser | Opaque source compiled to an AST.                                  |
| `args`              | The caller-supplied input value              | Passed verbatim as a script global.                                |
| Budget              | Assembled from the `TokenMeter` Host Port    | Read-only handle; see [06](06-budgets-and-limits.md).              |
| Cancellation signal | The Run Driver                               | Cooperative; trips the progress callback.                          |
| Journal             | Loaded by the driver when resuming           | Replay map keyed by `StepKey`; see [07](07-journal-and-resume.md). |
| Host Port adapters  | Provided by the host                         | Reached only through trait objects; see [08](08-host-port.md).     |

## Compilation to a reusable AST

The body compiles once. The resulting AST is held for the lifetime of the run and
reused for replay, so a resumed run compiles the same source to the same AST and
re-executes it deterministically. Compilation is a pure step with no host effects.

```
ScriptBody (source)
      |
      v
  [compile]  --- compile error ---> RunOutcome with error, no result
      |
      v
   AST (cached)
      |
  reused on replay / resume (same source -> same AST -> same key sequence)
```

A compile error is returned as a value, never a panic. The driver maps it to a
`RunOutcome` carrying the error and no result.

The script source itself is bounded: a body larger than `MAX_SCRIPT_BYTES` is
rejected before compilation. See the constant table in [06](06-budgets-and-limits.md)
and [12 — Development](12-development.md) for the concrete value.

## Engine configuration and hardening

The engine is configured once, before any script runs, with a fixed registered
surface and hard limits. The configuration is identical on the orchestrator engine
and on every cloned worker engine, so a closure evaluated on a worker sees exactly
the same surface and the same limits as the top-level script.

### Registered surface

The engine registers ONLY:

- The orchestration primitives: `agent`, `parallel`, `pipeline`, `phase`, `log`,
  `workflow`, plus the `args` and `budget` globals. Their semantics live in
  [04 — Orchestration Primitives](04-orchestration-primitives.md).
- Pure value operations over the language's own value types (arithmetic, string
  and array and map construction and access, comparison, boolean logic, control
  flow).

The engine registers NO clock, NO random number generator, NO filesystem, NO
network, NO environment access, and NO process access. These facilities are not
present in the scope at all; a script that references them fails to compile or
resolve, because there is nothing to resolve to. This absence is the determinism
guard: a script cannot read wall-clock time or generate randomness because the
engine never provides a way to do so. Any time or randomness a script needs is
passed in through `args` or derived from a per-call index or label.

### Hard limits

Every engine instance is configured with the following ceilings. None of these is
optional and none is unbounded.

| Limit                             | Role                                                                             |
| --------------------------------- | -------------------------------------------------------------------------------- |
| Max operations                    | Caps total interpreter operations per script execution; a runaway loop trips it. |
| Max call/expression nesting depth | Caps recursion and expression nesting; deep recursion trips it.                  |
| Max string size                   | Caps any single string value built in the script.                                |
| Max array/map size                | Caps any single collection value built in the script.                            |
| Progress callback interval        | The point at which the engine yields to the wall-time and cancellation check.    |

The progress callback is the engine's cooperative checkpoint. It fires periodically
during execution and is used to enforce two things: a wall-time bound on the run and
cooperative cancellation. When the callback observes that the cancellation signal is
tripped, or that the run has exceeded its wall-time bound, it stops further script
execution. Because the callback is the only place execution can be interrupted,
interruption is cooperative: the engine never preempts mid-operation.

```
        running script
              |
   every interval -> [progress callback]
              |              |
              |        cancelled? wall-time exceeded?
              |              |
              |             yes ---> stop further execution
              v
        continue
```

## Threading and concurrency model

### Orchestrator thread

The top-level script runs on a dedicated orchestrator thread. That thread owns one
engine instance and one scope. All top-level statements, `phase` and `log` calls,
and the structure of `parallel` and `pipeline` calls execute there. The orchestrator
thread runs to completion or until cancellation stops it.

### Bounded worker pool

`parallel` and `pipeline` submit their closures (thunks and stages) to a bounded
worker pool. The pool exists so that closures run concurrently while the number of
simultaneously running closures stays bounded.

Each worker evaluates a closure on its OWN cloned engine instance with a cloned
snapshot of the enclosing scope. The snapshot captures the variables the closure
closes over at submission time. Because each worker has its own engine and its own
cloned scope:

- Mutations a closure makes to captured variables are NOT visible to the parent
  scope.
- Mutations a closure makes are NOT visible to sibling closures running on other
  workers.

The canonical pattern is therefore to return values from closures and combine them
AFTER the barrier, in the orchestrator scope. For genuine shared accumulation across
concurrent closures, the host may expose a synchronized collector handle as a
primitive; that handle is the documented escape hatch, not the default path. Full
state-isolation rules and the accumulator handle are specified in
[04 — Orchestration Primitives](04-orchestration-primitives.md).

### Permit pool

A permit pool of size equal to the concurrency limit caps how many closures run at
once. A worker acquires a permit before evaluating its closure and releases it when
the closure settles. The concurrency limit defaults to `DEFAULT_CONCURRENCY`
(see [06](06-budgets-and-limits.md) and [12](12-development.md) for the concrete
value). When more closures are submitted than there are permits, the surplus waits
for a permit to free.

### Blocking agent() calls

`agent()` inside a worker BLOCKS that worker until the subagent outcome is available.
The host bridges its asynchronous subagent runner to this blocking call: the worker
thread parks while the host runs the subagent, and resumes with the outcome. Every
spawn passes through the `ConcurrencyLimiter` permit pool described in
[05 — Agent Runner](05-agent-runner.md).

Because a worker is blocked for the whole duration of its `agent()` call, the
effective concurrency of agent work is `min(pool size, in-flight agents)`. The pool
size bounds how many workers can be blocked on agents at once; the number of
in-flight agents bounds it from below when fewer closures are running.

```
                      ORCHESTRATOR THREAD
                   (one engine, one scope)
                            |
            parallel(thunks) / pipeline(items, stages...)
                            |
                  submit closures to pool
                            |
        +-------------------+-------------------+
        |                   |                   |
   acquire permit      acquire permit      (waiting for permit)
        |                   |                   |
   WORKER A             WORKER B                ...
   cloned engine        cloned engine
   cloned scope         cloned scope
        |                   |
   eval closure        eval closure
        |                   |
   agent() BLOCKS      agent() BLOCKS
        |                   |
   host async-spawns   host async-spawns
   subagent            subagent
        |                   |
   outcome -> resume   outcome -> resume
        |                   |
   release permit      release permit
        +---------+---------+
                  |
        results collected at barrier
                  |
            back to orchestrator scope
```

Permit-pool size caps concurrent workers; effective agent concurrency is
`min(pool size, in-flight agents)`. A closure that errors or hits the budget limit
yields unit in its slot and is recorded rather than aborting the call; those rules
belong to [04 — Orchestration Primitives](04-orchestration-primitives.md).

## The Run Driver lifecycle

The Run Driver assembles the sandbox, runs it, and returns a `RunOutcome`. It is the
single owner of a `WorkflowRun` from assembly to outcome.

```
  [assemble sandbox] -> [load journal] -> [run orchestrator] -> [RunOutcome]
         |                    |                  |
   engine + injected     replay map        completion,
   primitives +          keyed by          cancellation,
   budget + cancel       StepKey           or error
```

1. **Assemble the sandbox.** Build the configured engine, inject the primitives,
   bind the budget handle from the `TokenMeter` Host Port, and wire the cancellation
   signal into the engine's progress callback. Bind `args`. The engine surface and
   limits are exactly those in the hardening section above.
2. **Load the journal.** When the run is a resume of a prior `RunId`, load the
   `RunJournal` into a map of completed results keyed by `StepKey` plus a record of
   prior started attempts. A fresh run starts with an empty map. Journal format,
   `StepKey` chaining, and the divergence rule are specified in
   [07 — Journal and Resume](07-journal-and-resume.md).
3. **Run the orchestrator thread to completion or cancellation.** Execute the cached
   AST on the orchestrator engine. Worker closures run on the pool as described
   above. The driver observes completion, cancellation, or an error.
4. **Return a `RunOutcome`.** On success the outcome carries the script's single
   return value. On error or cancellation it carries no result and the relevant
   error or cancelled status.

### RunOutcome shape

| Field         | Meaning                                                                                |
| ------------- | -------------------------------------------------------------------------------------- |
| `result`      | The script's single return value, present on success; absent on error or cancellation. |
| `agent_count` | Number of `agent()` calls that ran in the run.                                         |
| `logs`        | Buffered progress log lines, capped at `LOG_BUFFER_CAP`.                               |
| `failures`    | Recorded closure and item failures (slots that yielded unit).                          |
| `duration_ms` | Wall-clock duration of the run, stamped by the host clock.                             |

On error or cancellation the driver returns the same shape with an error and no
`result`. The host clock supplies `duration_ms`; the script never reads it. The
`RunRecord` snapshot derived from a finished run and its on-disk layout are owned by
[07 — Journal and Resume](07-journal-and-resume.md).

## Cancellation semantics

Cancellation is cooperative. A cancellation signal does three things:

- Aborts in-flight agents through the Host Port. In-flight agents that have ALREADY
  returned are preserved; their results stay in the run.
- Trips the engine progress callback so the script stops launching new work and
  stops executing further statements at the next checkpoint.
- Causes the driver to return a cancelled `RunOutcome` with no `result`.

A worker blocked on an `agent()` call observes cancellation when the host aborts the
subagent it is bridging; the worker then unblocks into a cancelled state. The
orchestrator thread observes cancellation at its next progress callback. Because the
engine never preempts mid-operation, a script is never torn down at an arbitrary
point; it stops at a checkpoint boundary.

A cancellation check also runs at the start of every `agent()` call: when the run is
already being torn down, that call never completes. That guard is part of the agent
runner lifecycle in [05 — Agent Runner](05-agent-runner.md).

## Determinism summary

The engine guarantees that the same script plus the same `args` reproduces the same
sequence of `agent()` calls and the same chained `StepKey` sequence. Three properties
combine to give this:

- No clock and no randomness are registered, so a script cannot introduce
  nondeterminism from time or chance.
- Compilation produces a stable AST that is reused on replay.
- Concurrent closures run on cloned scopes and combine results at a barrier, so the
  parent scope's evolution does not depend on worker scheduling order.

This determinism is what makes replay and resume sound. The replay map and the
divergence rule that consume it are specified in
[07 — Journal and Resume](07-journal-and-resume.md).

## Assumptions and open questions

**Assumptions**

- The host async subagent runner can be bridged to a blocking call on a worker
  thread without the worker holding a lock that the host needs to make progress.
- `available_parallelism` is readable by the host when computing the default
  concurrency limit; the script never reads it.
- The cloned-scope snapshot captures captured variables by value, so a clone is
  independent of later parent-scope mutation.
- The host clock is reachable only on the driver and never from within the sandbox.

**Decisions**

- _Cooperative interruption._ **The progress callback is the only interruption
  point.** Mid-operation preemption is not used, so a script always stops at a
  checkpoint boundary, which keeps wall-time enforcement and cancellation
  deterministic in where they take effect.
- _Cloned engines per worker._ **Each worker runs its own cloned engine and cloned
  scope.** This isolates concurrent closures from one another and from the parent,
  making the combine-after-barrier pattern the default and shared mutation an
  explicit, host-provided escape hatch.
- _Blocking agent bridge._ **`agent()` blocks its worker for the call's full
  duration.** Effective agent concurrency is `min(pool size, in-flight agents)`,
  which keeps the concurrency model a single bounded pool rather than two.
- _Single AST reuse._ **The body compiles once and the AST is reused for replay.**
  Recompiling on resume is avoided so that the key sequence is provably identical.

**Open questions**

- (None at this stage.)
