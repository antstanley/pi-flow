# 06 — Budgets and Limits

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page owns the budget accounting rules and the bounded-resource guards for
Pi Flow. It defines the `Budget` handle a script sees, the two guards
that run before every subagent spawn, the catalogue of constants and what each one
bounds, and the error semantics that govern what happens to in-flight and new
agents when a cap or budget is reached.

It does not own where the guards fire inside the spawn lifecycle ([05 — Agent
Runner](05-agent-runner.md)), the concrete numeric values of the constants ([12 —
Development](12-development.md)), or the telemetry payloads emitted when a cap or
budget trips ([10 — Observability](10-observability.md)). The entity vocabulary for
`Budget` and the run is defined in [01 — Domain Model](01-domain-model.md). The
engine resource limits that bound script execution itself (operations, nesting,
string and collection sizes) are configured in [03 — Execution Engine](03-execution-engine.md);
this page covers the agent-facing budget and call cap, not the interpreter limits.

The machine-readable shape of the `Budget` handle lives in the sidecar
[canonical-types.schema.json](./canonical-types.schema.json).

## Why bounds exist

Pi Flow runs unattended. Once the orchestrator program is handed off, it
fans out subagents in code, consuming zero model turns per step. Nothing pauses to
ask a human whether to keep going. Every resource a script can grow therefore has
an explicit ceiling, so a malformed or runaway program halts on its own instead of
draining the turn. Two of these ceilings are agent-facing and visible to the
script through the `Budget` handle and the agent-call cap; the rest are fixed
constants enforced by the runtime.

## The Budget handle

`Budget` is a read-only handle injected into the script as the global `budget`. It
exposes the turn's token target and the live spend, never letting a script mutate
either. It has three members.

| Member               | Kind   | Returns                                                                    |
| -------------------- | ------ | -------------------------------------------------------------------------- |
| `budget.total`       | field  | The turn's output-token target as a number, or unit when no target is set. |
| `budget.spent()`     | method | Output tokens spent **this turn** across the whole harness, as a number.   |
| `budget.remaining()` | method | When `total` is unit, unbounded; otherwise `max(0, total - spent())`.      |

Three properties of this handle drive everything else on the page.

- **Shared turn pool.** `spent()` reports output tokens spent this turn across the
  whole harness — the host's main loop and every workflow (including children run
  via the `workflow` primitive) draw from one pool. It is not per-workflow and not
  per-agent. A child workflow shares the parent's token budget, as stated in
  [04 — Orchestration Primitives](04-orchestration-primitives.md). The figures come
  from the host `TokenMeter` (see [08 — Host Port](08-host-port.md)); the extension
  reads them and never accounts tokens itself.
- **Hard ceiling.** `total` is not advisory. Once `spent()` reaches `total`,
  further `agent()` calls raise `BudgetExceeded`. There is no soft warning band and
  no overshoot allowance inside the extension.
- **Unbounded when unset.** When no target is set for the turn, `total` is unit and
  `remaining()` is unbounded. A script that loops "while remaining" with no target
  set therefore never stops on budget — which is the failure the agent-call cap
  exists to catch (see below).

`remaining()` is the value a script reads to decide whether to launch more work. It
is a snapshot: because the pool is shared and agents settle concurrently, the
number can fall between two reads even with no `agent()` call in between. A script
must treat it as a best-effort lower bound, not a reservation.

```
            turn token pool (one TokenMeter)
        +--------------------------------------+
        |  main loop spend   workflow spend    |
        |  (host)            (this + children) |
        +--------------------------------------+
                          |
                 spent() reads this
                          |
   total (target or unit) - spent()  ->  remaining()
```

## The two guards

Two guards run before every subagent spawn, in this fixed order: the agent-call cap
first, then the budget guard. The precise place they sit inside the spawn
lifecycle — after the cancellation check and before index assignment and the
journal lookup — is specified in [05 — Agent Runner](05-agent-runner.md). This page
defines what each guard tests and what it raises.

### Guard 1 — Agent-call cap

The cap bounds the **count** of `agent()` calls a single run may launch. The runner
threads a running tally of launched calls. Before launching a new one it compares
the tally against `MAX_AGENT_CALLS`. When the next call would exceed the cap, the
guard raises `AgentCallCapExceeded` and the run launches no further agents.

The cap is the backstop for the unbounded-loop failure described above. A script
that writes `while budget.remaining() > 0 { agent(...) }` with no token target set
loops forever, because `remaining()` is unbounded when `total` is unit. The
agent-call cap stops that loop. For this reason the `AgentCallCapExceeded` message
warns that an unbounded `while remaining` loop with no budget set is the usual
cause, and points the author at setting a token target or bounding the loop
explicitly.

### Guard 2 — Budget guard

The budget guard bounds the **token spend** of the run against the shared turn
pool. Before launching a new call it compares `spent()` against `total`. Once
`spent() >= total`, the guard raises `BudgetExceeded` and the run launches no
further agents. When `total` is unit (no target set) the budget guard never trips —
only the agent-call cap can stop an otherwise unbounded run.

### Guard summary

| Guard          | Bounds                              | Trips when                                    | Raises                 | Quiet when                         |
| -------------- | ----------------------------------- | --------------------------------------------- | ---------------------- | ---------------------------------- |
| Agent-call cap | Number of `agent()` calls per run   | Launched tally would exceed `MAX_AGENT_CALLS` | `AgentCallCapExceeded` | Never; the cap is always in force. |
| Budget guard   | Output tokens against the turn pool | `spent() >= total`                            | `BudgetExceeded`       | `total` is unit (no target set).   |

Both guards are checked at the same point on every spawn, so a run with no token
target is still bounded by the call cap, and a run that sets a small target is
bounded by whichever guard trips first.

## Error semantics: in-flight versus new agents

A cap or budget error stops the run from launching **new** work; it never abandons
**in-flight** work. The two raises behave identically here.

- **New agents.** The next `agent()` call that would cross a guard does not spawn.
  It raises the corresponding error. From that point the run stops launching new
  agents.
- **In-flight agents.** Agents already spawned and still running are left to finish.
  Their results are preserved and returned through the normal paths — positional
  slots in `parallel`, per-item results in `pipeline`, or the direct return of a
  bare `agent()` call. The guard does not cancel them.
- **Within a barrier.** When a guard trips inside a `parallel` or `pipeline`
  closure, the over-budget thunk or item yields unit in its slot and is counted as a
  dropped slot, rather than aborting the whole call. This error-to-unit rule is
  specified in [04 — Orchestration Primitives](04-orchestration-primitives.md); the
  guard supplies the error that the primitive converts to unit.
- **At the top level.** A guard raised by a bare top-level `agent()` call propagates
  as a script error. The Run Driver returns a `RunOutcome` carrying the error and no
  result, with the agents that did complete recorded in `agent_count` and their
  outputs in the journal. The run status is `Failed`.

This is distinct from cancellation. Cancellation (see [03 — Execution Engine](03-execution-engine.md))
actively aborts in-flight agents and tears the run down; a budget or cap trip lets
in-flight agents settle and only blocks the next launch. Preserving settled work is
what makes a budget-bounded run resumable — the completed prefix is journaled and
replays on resume (see [07 — Journal and Resume](07-journal-and-resume.md)).

```
  agent() call N+1
        |
   [cancelled?] --yes--> call never completes; run torn down (see 03)
        | no
   [agent-call cap]  --over--> raise AgentCallCapExceeded ----+
        | under                                                |
   [budget guard]    --over--> raise BudgetExceeded ----------+
        | under                                                |
   spawn N+1                                          new launches stop;
        |                                             in-flight agents finish
   ... runs to completion                             and are preserved
```

## The constants

The runtime enforces a fixed set of bounds. Logical names are stable and used
across pages; concrete values are the [12 — Development](12-development.md) page's
responsibility and are not restated here. The two constants this page is most
concerned with are `MAX_AGENT_CALLS` (the agent-call cap) and, by absence of a
target, the budget guard; the rest are listed so a reader sees the full bounded
surface in one place.

| Logical name                   | Bounds                                        | Role                                                                                                       |
| ------------------------------ | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `MAX_SCRIPT_BYTES`             | Source size of a submitted script             | Rejects oversized scripts before compilation.                                                              |
| `MAX_AGENT_CALLS`              | Count of `agent()` calls per run              | The agent-call cap; backstops unbounded loops.                                                             |
| `DEFAULT_CONCURRENCY`          | Worker-pool permit count                      | Caps how many subagents run at once; derived from available parallelism.                                   |
| `DEFAULT_STALL_TIMEOUT`        | Time a subagent may run with no progress      | Watchdog window before a stalled attempt is cancelled (see [05](05-agent-runner.md)).                      |
| `MAX_STALL_RESPAWNS`           | Respawns of a stalled attempt                 | Bounds retry of an agent that keeps stalling.                                                              |
| `THROTTLE_BACKOFF`             | Wait before a single throttle retry           | Pause inserted when the throttle heuristic fires.                                                          |
| `THROTTLE_OUTPUT_TOKEN_FLOOR`  | Output-token floor for the throttle heuristic | Below this, with no stop reason and past half the stall window, a throttle is inferred.                    |
| `MAX_STRUCTURED_RETURN_NUDGES` | Nudges to force a structured return           | Bounds reprompts when a schema is required and not satisfied.                                              |
| `LOG_BUFFER_CAP`               | Buffered progress log lines                   | Bounds the in-memory log buffer (see [10](10-observability.md)).                                           |
| `PREVIEW_CHARS`                | Characters in a truncated preview             | Bounds label and log previews.                                                                             |
| `MAX_BACKGROUND_SUBAGENTS`     | Concurrent background direct subagents        | The direct Agent-tool delegation budget; independent of `DEFAULT_CONCURRENCY` (see [13](13-subagents.md)). |
| `DEFAULT_SUBAGENT_DEPTH`       | Direct subagent delegation depth              | Bounds recursive delegation; ancestry cycles are also blocked (see [13](13-subagents.md)).                 |
| `DEFAULT_MAX_TURNS`            | Per-subagent turn cap                         | Default turns before turn governance applies (see [05](05-agent-runner.md)).                               |
| `GRACE_TURNS`                  | Turns past `max_turns` before a hard abort    | Soft-steer grace window before a subagent is force-aborted (see [05](05-agent-runner.md)).                 |
| `STEP_KEY_VERSION`             | Version tag on a `StepKey`                    | Invalidates replay across key-derivation changes (see [07](07-journal-and-resume.md)).                     |
| `RUN_DIR_MODE`                 | Permission mode of run directories            | Restricts on-disk access to run artifacts.                                                                 |
| `RUN_FILE_MODE`                | Permission mode of run files                  | Restricts on-disk access to journal, record, and scripts.                                                  |

Every constant bounds exactly one resource and has no unbounded fallback. A reader
verifying that "every loop, buffer, queue, recursion depth, string, and collection
has an explicit limit" can trace each to one row here or to the engine limits in
[03 — Execution Engine](03-execution-engine.md).

## Authoring pattern: loop until budget

A script that wants to keep producing work until the turn's tokens run out reads
`budget.remaining()` and stops when it reaches zero. The pattern is sound **only
when a token target is set for the turn**, because `remaining()` is unbounded when
`total` is unit. The agent-call cap is the safety net for the case where no target
is set; an author should not rely on it as the primary loop bound.

```rhai
// Loop until the turn's token budget is (about to be) exhausted.
// Requires a token target to be set; otherwise remaining() is unbounded
// and the run stops only at MAX_AGENT_CALLS.
let results = [];
let i = 0;
while budget.remaining() > 0 {
    // Derive per-call inputs from the index/label, not from a clock or RNG.
    let r = agent("process shard " + i, #{ label: "shard-" + i });
    results.push(r);
    i += 1;
}
results
```

Two cautions for this pattern.

- `remaining()` is a shared, live snapshot. Other agents settling concurrently and
  the host main loop can lower it between iterations. The loop may launch one more
  call than a single reading suggested; that call is the one the budget guard
  catches, raising `BudgetExceeded`, so the loop terminates cleanly either way.
- When no target is set, `remaining()` never reaches zero. The loop relies entirely
  on `MAX_AGENT_CALLS` and will run that many agents before raising
  `AgentCallCapExceeded`. Prefer setting a target or bounding the loop with an
  explicit count derived from `args`.

For multi-stage fan-out, prefer `pipeline` over a hand-written budget loop: it
spreads items across stages without a barrier and yields unit for any over-budget
item rather than raising at the top level (see [04 — Orchestration Primitives](04-orchestration-primitives.md)).

## Observability

When either guard trips, the runner emits a telemetry event so the trip is visible
outside the run: `agent_cap_exceeded` for the agent-call cap and
`budget_cap_exceeded` for the budget guard. The payload shapes are owned by
[10 — Observability](10-observability.md). The dropped or unit slots produced by an
in-barrier trip surface as `failures` in the `RunOutcome` and as `Error` agent
states in the progress stream.

## Assumptions and open questions

**Assumptions**

- The host `TokenMeter` reports output tokens for the whole turn across the main
  loop and all workflows from a single pool, and is the sole source of `spent()`.
- A target, when present, is set on the turn by the host before the run starts; the
  extension reads it through the `Budget` handle and does not set or change it.
- Reading `budget.remaining()` has no side effect and does not itself consume
  budget.
- The agent-call cap counts launches, so cached replay hits (which do not spawn) do
  not advance the tally; only live launches do.

**Decisions**

- _Two guards, fixed order._ **Agent-call cap is checked before the budget guard
  on every spawn.** The cap is the only bound that holds when no token target is
  set, so it runs first and unconditionally; the budget guard is a no-op when
  `total` is unit.
- _Budget is a hard ceiling._ **No soft band or overshoot allowance.** A single,
  predictable stop point keeps replay deterministic and keeps spend inside the
  turn target the host set.
- _Trips block new launches only._ **In-flight agents finish and their results are
  preserved.** Discarding settled work would waste spent tokens and break resume,
  which replays the completed prefix.
- _Shared turn pool._ **`spent()` is harness-wide, not per-workflow.** A child
  workflow draws from the same pool as its parent, so nesting cannot multiply the
  turn's token spend.

**Open questions**

- Whether a script should be able to read a per-run subtotal of tokens it alone
  caused, in addition to the harness-wide `spent()`, for finer self-throttling.
- Whether an over-budget `parallel` slot and an over-call-cap slot should be
  distinguishable in `failures`, or whether one "dropped slot" category suffices.
