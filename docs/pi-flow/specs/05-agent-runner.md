# 05 — Agent Runner

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page covers the subagent spawn pipeline: the lifecycle of a single `agent()`
call from cancellation check through guards, index and option resolution, definition
resolution, journal lookup, spawn, structured return, stall handling, and the
concurrency limiter. It owns the runner mechanics and the per-attempt `AgentResult`
shape. It does not own the script-facing semantics of `agent()` and the other
primitives ([04 — Orchestration Primitives](04-orchestration-primitives.md)), the
cap and budget accounting rules ([06 — Budgets and Limits](06-budgets-and-limits.md)),
the step key and journal machinery ([07 — Journal and Resume](07-journal-and-resume.md)),
the subagent definition format, discovery, and registry
([13 — Subagents](13-subagents.md)), or the Host Port traits it calls
([08 — Host Port](08-host-port.md)). Entity names are defined in
[01 — Domain Model](01-domain-model.md); the engine, worker pool, and cancellation
model are in [03 — Execution Engine](03-execution-engine.md).

The agent runner is the code path behind one `AgentInvocation`. It runs on whatever
thread invoked `agent()`: the orchestrator thread for a top-level call, or a worker
thread for a call inside a `parallel` thunk or `pipeline` stage. The runner lives in
the Rust core; it spawns through the `SubagentSpawner` Host Port, which the
TypeScript adapter shell implements over Pi's in-process agent-session primitive.
The host asynchronous subagent runner is bridged to a blocking call, so the calling
thread parks for the duration of the spawn (see [03](03-execution-engine.md)).

## Lifecycle of an agent() call

The runner executes the following steps in order. Each step is a value-returning
checkpoint; none panics. An error at any step propagates to the script as a script
error unless stated otherwise.

```
  agent(prompt, options)
        |
   1. cancellation check  --- cancelled ---> call never completes (run tearing down)
        |
   2. guards: agent-call cap, then budget  --- trip ---> raise; stop launching new agents
        |
   3. resolve index + options (label, phase, model, definition, isolation, stall timeout)
        |
   4. resolve definition against the SubagentRegistry; compute the tool allowlist,
      context mode, and isolation
        |
   5. compute chained StepKey; journal lookup  --- hit (not diverged) ---> cached result, no spawn
        |
   6. acquire concurrency permit
        |
   7. spawn via SubagentSpawner (SubagentRequest)
        |
   8. structured return (when schema set): nudge loop
        |
   9. stall / respawn / throttle watchdog
        |
        v
   AgentResult -> value returned to script; journal Completed; release permit
```

### Step 1 — Cancellation check

The runner first checks the run's cancellation signal. When the run is being torn
down, the call never completes: the runner does not spawn, does not record a result,
and the thread unblocks only into the cancelled run state. In-flight agents that
have already returned are preserved by the driver; a call that has not yet spawned
produces no `AgentResult`. The cancellation model is owned by
[03 — Execution Engine](03-execution-engine.md).

### Step 2 — Guards

Two guards run before any spawn, in this order:

1. **Agent-call cap.** When the run has already launched `MAX_AGENT_CALLS` agents,
   the runner raises `AgentCallCapExceeded`.
2. **Budget guard.** When `budget.spent()` has reached `budget.total`, the runner
   raises `BudgetExceeded`.

On either trip the run stops launching new agents; agents already in flight finish
and their results are preserved. Both guards, their error messages, and the
constants behind them are specified in
[06 — Budgets and Limits](06-budgets-and-limits.md). The runner only invokes them;
it does not define their thresholds.

### Step 3 — Index and option resolution

The runner assigns the call its 1-based index within the run (the `AgentInvocation`
index) and resolves `AgentOptions` to concrete values:

| Option             | Resolution when absent                                                          |
| ------------------ | ------------------------------------------------------------------------------- |
| `label`            | A trimmed preview of the prompt, truncated at `PREVIEW_CHARS`.                  |
| `phase`            | The current phase selected by the most recent `phase()` call.                   |
| `model`            | The definition's model, or the host's main model from the `Settings` Host Port. |
| `schema`           | None; the call returns the subagent's final text verbatim.                      |
| `definition`       | The built-in default workflow subagent (see [13 — Subagents](13-subagents.md)). |
| `isolation`        | The definition's `isolation`, or `IsolationMode::None`.                         |
| `stall_timeout_ms` | `DEFAULT_STALL_TIMEOUT`.                                                        |

`AgentOptions`, `IsolationMode`, and `IsolationBackend` are defined in
[01 — Domain Model](01-domain-model.md). The index is local to the run and is the
same on replay because the call sequence is deterministic (see
[03](03-execution-engine.md)).

### Step 4 — Definition resolution and allowlist

The runner resolves `options.definition` (a `SubagentDefinition` name) against the
`SubagentRegistry`. Name resolution is case-insensitive and follows project over
user over built-in precedence; the registry, discovery, and precedence rules are
owned by [13 — Subagents](13-subagents.md). With no `definition` named, the runner
uses the built-in default workflow subagent. The resolved definition supplies the
model, system prompt, context mode, and isolation that the per-call options can then
override.

From the resolved definition the runner computes the tool allowlist once, before
the spawn:

```
   resolved_tools =
       (built-in tools named by definition.tools, or all built-ins if omitted)
       UNION  (selected extension tools)
       MINUS  definition.disallowed_tools
       MINUS  the orchestration tools (RunWorkflow and the Agent tool)
```

The orchestration tools are always removed, so a workflow subagent cannot itself
orchestrate. The runner then selects the context mode (`Fresh` or `Fork`, defined by
`ContextMode` in [01](01-domain-model.md)) and the isolation mode (`None`,
`Workspace(GitWorktree)`, or `Workspace(JjWorkspace)`) from the definition, with the
per-call `isolation` override applied. The computed allowlist and context mode are
carried on the `SubagentRequest` (step 7) and applied at session construction.

### Step 5 — Journal lookup

With the resolved options and definition, the runner computes the chained `StepKey`
for the call and consults the loaded journal. While the run has not diverged, a key
found in the completed map returns the cached result immediately, emitting a cached
progress event and performing no spawn. The first key not found marks divergence;
from that point every call runs live. Key derivation, option canonicalization (which
whitelists `schema`, `model`, `isolation`, `definition`, and `context`), and the
divergence rule are owned by [07 — Journal and Resume](07-journal-and-resume.md).
The journal caches subagent results at the `agent()` boundary, so a replayed prefix
returns cached results without re-running any model loop, regardless of execution
substrate. The runner threads the running "previous key" forward on every call,
whether the call was cached or spawned.

### Step 6 — Concurrency permit

Before spawning, the call acquires a permit from the `ConcurrencyLimiter` permit
pool (see [Concurrency limiter](#concurrency-limiter)). The permit is held for the
whole spawn, including every respawn and nudge, and released when the call settles.

### Step 7 — Spawn via the Host Port

The runner spawns through the `SubagentSpawner` Host Port (signatures in
[08 — Host Port](08-host-port.md)) by constructing a `SubagentRequest`. The shell
implements `SubagentSpawner` over Pi's in-process agent-session primitive: a fresh
in-memory session per subagent, the `resolved_tools` allowlist applied at session
construction, and turn governance observed through session events.

| `SubagentRequest` field | Source                                       | Meaning                                                                                                 |
| ----------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `prompt`                | The `agent()` first argument                 | The instruction for the subagent.                                                                       |
| `system_directive`      | The definition body plus the runner contract | The system prompt and return-value contract (see below).                                                |
| `resolved_tools`        | Computed in step 4                           | The allowlist applied at session construction.                                                          |
| `model`                 | Resolved `model` option or definition model  | The model the subagent runs on.                                                                         |
| `schema_tool?`          | Synthesized from `schema` when set           | The structured-return tool; absent without a schema.                                                    |
| `context_mode`          | Resolved `ContextMode`                       | `Fresh` (new session) or `Fork` (a snapshot of the parent conversation).                                |
| `isolation`             | Resolved `isolation` option                  | `None`, `Workspace(GitWorktree)`, or `Workspace(JjWorkspace)`; see [Isolation modes](#isolation-modes). |
| `run_id`                | The run's `RunId`                            | Identifies the owning run for transcript placement.                                                     |
| `agent_index`           | The 1-based index from step 3                | Identifies this invocation within the run.                                                              |

The spawn is the host's model-and-tool loop for one subagent, run by the shell over
the in-process agent-session primitive. The runner bridges its asynchronous outcome
to the blocking call and parks the calling thread until a `SubagentOutcome` is
available.

Turn governance is observed through session events: the shell issues a soft steer at
`max_turns`, allows `GRACE_TURNS` further turns, and then hard-aborts the session.
The turn cap comes from the definition (`DEFAULT_MAX_TURNS` when unset); the
governance constants live in [12 — Development](12-development.md).

### The fixed subagent directive contract

Every `SubagentRequest` carries a `system_directive` built from the definition body
plus the runner contract. The runner contract fixes the relationship between the
runner and the subagent:

- The subagent's final text **is** the return value. The runner returns that text
  verbatim to the script when no schema is set.
- The subagent outputs literal results only. No human-facing chatter, framing, or
  commentary; the script consumes the value directly.
- When a schema is required, the subagent must call the structured-return tool
  exactly once. Its final text is not the return value in that case; the validated
  structured value is.

The contract is identical for every definition and every model. The definition
selects the system prompt body, the tool allowlist, the context mode, and the
isolation; it does not change the return-value contract.

### Step 8 — Structured return

When `options.schema` is set, the runner enforces a structured return:

1. **Synthesize the tool.** A structured-return tool is derived from the schema and
   forced into the subagent's tool set as `schema_tool`. The subagent cannot opt out
   of it.
2. **Require exactly one call.** The subagent must call the structured-return tool
   exactly once. Its argument is validated against the schema; the validated value
   becomes the call's return value.
3. **Nudge loop.** When the subagent ends without calling the structured-return tool,
   a stop hook nudges it to do so. The runner nudges up to
   `MAX_STRUCTURED_RETURN_NUDGES` times.
4. **Failure.** When the subagent still has not produced a valid structured value
   after the nudge budget is exhausted, the call errors. The error propagates to the
   script as a script error.

```
   subagent ends
        |
   called schema_tool once with a value that validates?
        |                                   |
       yes                                  no
        |                                   |
   value = validated value           nudges remaining?
        |                              |          |
        |                            yes         no
        |                              |          |
        |                          nudge,     error (structured return failed)
        |                          resume
        v
   return value
```

Without a schema, step 8 is skipped and the subagent's final text is returned
verbatim.

### Step 9 — Stall, respawn, and throttle

A watchdog supervises every attempt. See
[Stall handling](#stall-handling) for the full rules. In summary: an attempt with no
progress within `stall_timeout_ms` is cancelled and respawned up to
`MAX_STALL_RESPAWNS` times; a throttle heuristic can instead trigger a single
`THROTTLE_BACKOFF` wait and one retry.

When all attempts settle, the runner assembles the `AgentResult`, records a
`Completed` journal entry keyed by the call's `StepKey` (format in
[07](07-journal-and-resume.md)), releases the concurrency permit, and returns the
result value to the script.

## Stall handling

The watchdog observes subagent progress during a spawn. Progress is any forward
movement reported through the session's events (a tool call, an output increment, a
stop). The watchdog enforces three behaviours.

### Stall timeout and respawn

When no progress occurs within `stall_timeout_ms` (resolved in step 3,
defaulting to `DEFAULT_STALL_TIMEOUT`), the watchdog cancels the current attempt. A
cancelled attempt is respawned with the same `SubagentRequest`. The runner respawns
up to `MAX_STALL_RESPAWNS` times. Each respawn is journaled (the respawn event is in
the telemetry model in [10 — Observability](10-observability.md)). When the respawn
budget is exhausted and the attempt is still stalled, the call errors.

### Throttle heuristic

Before treating a quiet attempt as a hard stall, the runner applies a throttle
heuristic for the case where the host is being rate-limited rather than the subagent
being stuck. The heuristic fires when ALL of the following hold:

- the attempt has produced no stop reason, AND
- it has emitted fewer than `THROTTLE_OUTPUT_TOKEN_FLOOR` output tokens, AND
- more than half of the stall window has elapsed.

When the heuristic fires, the runner waits one `THROTTLE_BACKOFF` interval and then
retries once. The throttle path is a single backoff-then-retry; it is distinct from
the respawn count and does not consume a respawn.

```
   attempt running
        |
   progress within stall window?
        |                       |
       yes                      no
        |                       |
   continue            throttle heuristic holds?
                          |               |
                        yes              no
                          |               |
                  wait THROTTLE_BACKOFF   respawns remaining?
                  retry once               |            |
                          |              yes           no
                          v               |             |
                    (back to attempt)  respawn,     error (stalled)
                                       up to
                                       MAX_STALL_RESPAWNS
```

The watchdog timing is host-side; the script reads no clock. The throttle wait and
the stall window are wall-clock intervals enforced by the runner, never exposed to
the sandbox.

## AgentResult shape

`AgentResult` records one attempt of an `agent()` call. The value returned to the
script is the `value` field of the settled result; the remaining fields feed
observability, journaling, and the run record.

| Field                    | Type               | Meaning                                                                          |
| ------------------------ | ------------------ | -------------------------------------------------------------------------------- |
| `value`                  | text or structured | The return value: verbatim final text, or the schema-validated structured value. |
| `tokens`                 | number             | Tokens attributed to this attempt.                                               |
| `tool_calls`             | number             | Count of tool calls the subagent made in this attempt.                           |
| `stalled`                | boolean            | Whether the attempt was cancelled by the stall watchdog.                         |
| `stalled_reason?`        | text               | Why the attempt stalled, when `stalled` is set.                                  |
| `skipped`                | boolean            | Whether the call was skipped; a skipped agent yields unit to the script.         |
| `duration_ms`            | number             | Wall-clock duration of the attempt, stamped by the host.                         |
| `stop_reason?`           | text               | The subagent's stop reason, when one is reported.                                |
| `output_tokens?`         | number             | Output tokens emitted, used by the throttle heuristic.                           |
| `structured_attempts`    | number             | How many structured-return attempts (including nudges) occurred.                 |
| `last_structured_input?` | value              | The last argument the subagent passed to the structured-return tool.             |

Notes:

- A skipped agent yields unit (`()`) to the script, with `skipped` set. Error-to-unit
  and short-circuit rules at the primitive level are owned by
  [04 — Orchestration Primitives](04-orchestration-primitives.md).
- `output_tokens?` and `stop_reason?` are the inputs to the throttle heuristic in
  [Stall handling](#stall-handling).
- `structured_attempts` and `last_structured_input?` capture the nudge loop from
  step 8, including a failed final attempt.
- `duration_ms` is stamped by the host clock; the sandbox never reads it.

## Isolation modes

`options.isolation` (or the definition's `isolation`) selects an `IsolationMode`
(defined in [01 — Domain Model](01-domain-model.md)):

| Mode                     | Behaviour                                                                                                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `None`                   | The subagent runs against the shared working context. No isolated copy.                                                                                                     |
| `Workspace(GitWorktree)` | The host creates a git worktree as a sibling directory through the `WorkspaceIsolator` Host Port before the spawn; the subagent's working directory points there.           |
| `Workspace(JjWorkspace)` | The host creates a jj (Jujutsu) workspace as a sibling directory through the `WorkspaceIsolator` Host Port before the spawn; the subagent's working directory points there. |

For a `Workspace` mode, the runner asks the `WorkspaceIsolator` (signatures in
[08 — Host Port](08-host-port.md)) to create the isolated working copy before the
spawn and to clean it up after the call settles, on every path: success, error,
stall exhaustion, and cancellation. The `IsolationBackend` (`GitWorktree` or
`JjWorkspace`) is auto-detected from the repository type when the definition does not
pin one. Changes are preserved on success or cleaned up if the working copy is left
untouched. Transcripts live under the run directory regardless of mode (layout in
[07](07-journal-and-resume.md)). The `WorkspaceIsolator` is optional in the Host
Port; when it is absent, a call requesting `Workspace` errors rather than silently
downgrading to `None`.

## Concurrency limiter

The `ConcurrencyLimiter` is the permit pool every spawn passes through. It is the
same bounded pool that backs the worker pool in
[03 — Execution Engine](03-execution-engine.md); the runner does not create a second
pool.

- A call acquires a permit before step 7 and releases it when the call settles.
- The permit is held across respawns, nudges, and the throttle backoff, so a single
  `agent()` call holds at most one permit for its whole lifetime.
- The pool size is the run's concurrency limit, defaulting to `DEFAULT_CONCURRENCY`
  (concrete value in [12 — Development](12-development.md)).
- Because a worker blocks on its `agent()` call for the call's full duration,
  effective agent concurrency is `min(pool size, in-flight agents)`.

A child workflow run via the `workflow` primitive shares the parent's concurrency
budget and agent counter, so child spawns draw permits from the same pool and count
against the same `MAX_AGENT_CALLS`. The child semantics are owned by
[04 — Orchestration Primitives](04-orchestration-primitives.md). The direct Agent
tool surface uses its own background bound (`MAX_BACKGROUND_SUBAGENTS`), described in
[13 — Subagents](13-subagents.md); the workflow surface uses this limiter.

```
        ConcurrencyLimiter (size = concurrency limit)
                 |  acquire (step 6)
                 v
        +------------------------------------------+
        |   one agent() call holds one permit      |
        |   across spawn -> respawn -> nudge ->     |
        |   throttle backoff -> settle             |
        +------------------------------------------+
                 |  release (on settle)
                 v
           permit returned to pool
```

## Assumptions and open questions

**Assumptions**

- The in-process agent-session primitive reports enough progress signal (tool calls,
  output increments, stop) through session events for the stall watchdog to
  distinguish a stalled attempt from a slow one.
- The `SubagentSpawner` outcome can be bridged to a blocking call on the calling
  thread without the thread holding a lock the host needs to make progress (carried
  over from [03 — Execution Engine](03-execution-engine.md)).
- The `Settings` Host Port supplies the main model used when neither the option nor
  the definition names a model.
- A respawned attempt receives the same `SubagentRequest`, so its `StepKey` is
  unchanged and journaling stays consistent.
- The resolved tool allowlist and context mode are fixed once at session
  construction and not renegotiated mid-spawn.

**Decisions**

- _Guards before journal lookup._ **The agent-call cap and budget run before the
  chained key is consulted.** A run that has tripped a guard never produces a new key
  or a new spawn, which keeps the cap and budget hard ceilings rather than advisory.
- _Cap before budget._ **The agent-call cap is checked before the budget guard.** A
  runaway unbounded loop with no budget set is caught by the cap even when the budget
  is unbounded, which is the failure the cap exists to name.
- _Definition resolves before the key._ **The runner resolves `definition` and
  computes the allowlist, context mode, and isolation before the `StepKey` is
  derived.** The canonicalization whitelists `definition` and `context`, so a key
  reflects the resolved persona and a definition change correctly diverges the
  replay.
- _Orchestration tools always removed._ **`resolved_tools` always subtracts the
  RunWorkflow and Agent tools.** A workflow subagent cannot recursively orchestrate
  unless explicitly permitted through the direct-delegation surface in
  [13 — Subagents](13-subagents.md).
- _One permit per call._ **A single `agent()` call holds at most one permit for its
  whole lifetime, including respawns and the throttle backoff.** This keeps effective
  agent concurrency equal to `min(pool size, in-flight agents)` and avoids a call
  multiplying its footprint when it retries.
- _Throttle is not a respawn._ **The throttle backoff-then-retry path is separate
  from the respawn count.** A rate-limited attempt is retried without consuming a
  stall respawn, so genuine stalls keep their full respawn budget.
- _Fixed contract, definition-supplied body._ **The return-value contract is
  identical for every definition and model; the definition supplies the system prompt
  body, allowlist, context mode, and isolation.** This keeps the return-value
  contract (final text verbatim, or one structured-return call) uniform across all
  agents in a run.
- _Workspace absence errors._ **A `Workspace` request with no `WorkspaceIsolator`
  errors rather than downgrading to `None`.** Silent downgrade would run a subagent
  against shared context when the author asked for isolation.
- _Two concurrency budgets._ **The workflow `ConcurrencyLimiter` and the direct Agent
  surface's `MAX_BACKGROUND_SUBAGENTS` are independent budgets, not one shared pool.**
  Workflow fan-out and ad-hoc background delegation are bounded separately so neither
  can exhaust the other's capacity; a child workflow still shares its parent's limiter.
  See [13 — Subagents](13-subagents.md).

**Open questions**

- (None at this stage.)
