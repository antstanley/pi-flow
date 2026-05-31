# 10 — Observability

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page owns the two observability models for the extension: the `ProgressEvent`
stream that drives the live run UI, and the `TelemetryEvent` stream that feeds the
host telemetry sink. Both models now cover two surfaces — the workflow run (the
`RunWorkflow` tool/command) and direct subagent delegation (the Agent tool/command).
This page defines the shape of each event, the buffering and truncation rules, and
the high-level point where each event is emitted.

It does not own the mechanics behind the emission points. The subagent spawn
lifecycle that produces agent state transitions lives in [05 — Agent
Runner](05-agent-runner.md). The cap and budget trips behind the cap and budget
telemetry events live in [06 — Budgets and Limits](06-budgets-and-limits.md). The
replay path behind cached agent states and respawn telemetry lives in [07 —
Journal and Resume](07-journal-and-resume.md). The tool invocation, gating,
approval, save, and keyword-suggestion flow behind the control-surface telemetry
events lives in [09 — Control Surface and Approval](09-control-surface-and-approval.md).
The subagent definitions, registry, recursion bound, and direct-delegation modes
behind the new subagent events live in [13 — Subagents](13-subagents.md). The
`Telemetry` port that receives `TelemetryEvent`, delivered to Pi's event bus by the
TypeScript adapter shell over the Bridge, is one of the Host Port traits in [08 —
Host Port](08-host-port.md). Entity names used here are defined in [01 — Domain
Model](01-domain-model.md); the constants `LOG_BUFFER_CAP`, `PREVIEW_CHARS`, and
`DEFAULT_SUBAGENT_DEPTH` get their numeric values in [12 —
Development](12-development.md).

The machine-readable shapes of `ProgressEvent` and `TelemetryEvent` live in the
sidecar [canonical-types.schema.json](./canonical-types.schema.json).

## Two streams, two audiences

A run emits two independent observability streams. They have different audiences,
different lifetimes, and different delivery paths.

| Stream           | Audience                | Path                                        | Lifetime                                       |
| ---------------- | ----------------------- | ------------------------------------------- | ---------------------------------------------- |
| `ProgressEvent`  | The live run UI         | Buffered in the run, surfaced as it happens | The run; a snapshot is kept in the `RunRecord` |
| `TelemetryEvent` | The host telemetry sink | Pushed to the `Telemetry` port              | Fire-and-forget; not part of the run result    |

The two streams are separate. A progress event is for a human watching a run
unfold. A telemetry event is a structured measurement for the operator of the
harness. The same underlying moment (an agent finishing, a cap tripping, a subagent
spawning) may emit one of each, but neither stream is derived from the other and
neither is required for the other to function.

```
   run activity
        |
        +---> ProgressEvent  --> buffer (cap LOG_BUFFER_CAP) --> live UI
        |                                  |
        |                                  +--> progress_snapshot in RunRecord
        |
        +---> TelemetryEvent  --> Telemetry port --> Bridge --> shell --> Pi event bus
```

Emitting either stream is best-effort and never blocks the orchestrator or a
worker. A full progress buffer drops the oldest entries (below); a telemetry sink
that is slow or absent does not stall a run. No observability event is ever a
journaled `JournalEntry`, so neither stream affects replay determinism.

## The ProgressEvent model

`ProgressEvent` is the live-UI event type. It is an enum with three variants:
`PhaseStarted`, `AgentStateChanged`, and `LogLine`. Every variant carries only
plain values, so an event can be rendered without reaching back into the run.

### PhaseStarted

Emitted when a phase progress group opens. The `phase()` primitive opens or selects
a named group, and the manifest `phases` list seeds the expected groups; opening a
group emits this event. See [04 — Orchestration
Primitives](04-orchestration-primitives.md) for `phase()` semantics.

| Field        | Type    | Meaning                                                                                                       |
| ------------ | ------- | ------------------------------------------------------------------------------------------------------------- |
| `index`      | integer | The 0-based ordinal of the phase within the run.                                                              |
| `title`      | string  | The phase title, from `phase(title)` or the manifest `PhaseSpec`.                                             |
| `phase_kind` | enum    | Whether the group came from the manifest plan or was opened ad hoc by a `phase()` call. `Planned` \| `AdHoc`. |

### AgentStateChanged

Emitted on every transition of one `AgentInvocation` through its lifecycle. The
`index` is the 1-based agent index local to the run (see [01 — Domain
Model](01-domain-model.md)). One invocation emits a sequence of these events as it
moves through its states; the UI keys on `index` to update a single row.

| Field         | Type     | Meaning                                                                                   |
| ------------- | -------- | ----------------------------------------------------------------------------------------- |
| `index`       | integer  | The 1-based agent index within the run.                                                   |
| `label`       | string   | The resolved agent label (an explicit `label`, else a trimmed prompt preview).            |
| `phase`       | string   | The phase group the agent belongs to, resolved at spawn.                                  |
| `state`       | enum     | The new state. One of `Queued` \| `Running` \| `Done` \| `Cached` \| `Error`.             |
| `tokens`      | integer? | Output tokens for the attempt, when known (present on `Done`).                            |
| `tool_calls`  | integer? | Tool-call count for the attempt, when known (present on `Done`).                          |
| `duration_ms` | integer? | Attempt wall time in milliseconds, when known (present on `Done`/`Cached`/`Error`).       |
| `preview`     | string?  | A truncated preview of the agent's returned value, capped at `PREVIEW_CHARS` (see below). |

The five states map to the runner lifecycle as follows. The mechanics that move an
invocation between them are owned by [05 — Agent Runner](05-agent-runner.md) and
[07 — Journal and Resume](07-journal-and-resume.md); this page only fixes the
state names and what each means to a viewer.

| State     | Reached when                                                                            |
| --------- | --------------------------------------------------------------------------------------- |
| `Queued`  | The invocation is waiting on a concurrency permit, not yet spawned.                     |
| `Running` | A subagent has been spawned and is in its model and tool loop.                          |
| `Done`    | The subagent finished and returned a value (text or structured).                        |
| `Cached`  | A journal lookup returned a completed result on replay; no subagent ran.                |
| `Error`   | The attempt failed (error propagated, or the slot was dropped by a cap or budget trip). |

A skipped agent yields unit at the script level; in the progress stream it settles
as `Done` carrying a unit value, not as `Error`. A `Cached` state is the replay
counterpart of `Done` and never carries fresh `tokens`/`tool_calls`, because no
subagent ran; it may carry `duration_ms` reflecting the lookup.

### Direct subagent delegation reuses AgentStateChanged

The Agent tool/command (single, parallel, chain) shares the single
`SubagentRunner` and `SubagentSpawner` port with the workflow surface (see [05 —
Agent Runner](05-agent-runner.md) and [13 — Subagents](13-subagents.md)). A
directly delegated subagent therefore progresses through the SAME five states and
emits `AgentStateChanged`; there is no separate spawn/turn/done progress variant for
the direct surface. The spawn maps to `Queued` then `Running`, each observed turn
keeps the row `Running`, and the terminal result maps to `Done` (or `Cached` on
replay, `Error` on failure). A background subagent waiting on the
`MAX_BACKGROUND_SUBAGENTS` FIFO queue sits in `Queued` until it drains. The chain
mode emits one row per step; the parallel mode emits one row per task instance. The
turn-governance steps (a soft steer at `max_turns`, the `GRACE_TURNS` window, then a
hard abort) are not distinct progress states: a steered subagent stays `Running`,
and a hard abort settles as `Error`. Turn-level detail surfaces only as telemetry,
below.

### LogLine

Emitted by the `log(message)` primitive.

| Field     | Type   | Meaning                                |
| --------- | ------ | -------------------------------------- |
| `message` | string | The log message, as passed to `log()`. |

### Buffering and truncation

Two bounds govern the progress stream, in keeping with the bounded-resource
principle.

- **Log buffer cap.** Progress events are buffered up to `LOG_BUFFER_CAP` entries.
  The buffer is a bounded ring: when it is full, the oldest entry is dropped to
  admit a new one. The buffer never grows without limit and never blocks a worker
  that is emitting. The retained tail is what the `RunRecord` keeps as its
  `progress_snapshot` and `logs`.
- **Preview truncation.** Any `preview` string, and any prompt-derived `label`, is
  truncated at `PREVIEW_CHARS` before it enters an event. Truncation is by
  character count; a truncated value is rendered with a trailing ellipsis marker so
  a viewer can tell it was cut. Full untruncated values are never carried in the
  progress stream.

Both `LOG_BUFFER_CAP` and `PREVIEW_CHARS` are constants; their values are listed
in [12 — Development](12-development.md). The progress snapshot retained in the
`RunRecord` is defined in [07 — Journal and Resume](07-journal-and-resume.md).

## The TelemetryEvent model

`TelemetryEvent` is the structured-measurement event type. Each event name lives in
one of two namespaces — `workflow.` for the run surface and `subagent.` for direct
subagent delegation — and each carries a small payload of plain values. Events are
pushed to the host `Telemetry` port (see [08 — Host Port](08-host-port.md)), which
the TypeScript adapter shell delivers to Pi's event bus over the Bridge; the core
does not store, batch, or query them.

Every payload below also carries the run's `run_id` (the opaque `RunId`) so the
sink can correlate events from one run. The per-event fields are listed in
addition to `run_id`.

### Workflow namespace

| Event                                 | Emitted at (high level)                                                | Payload (besides `run_id`)                                                                       |
| ------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `workflow.launched`                   | A run begins, after gating passes and the run driver starts.           | `manifest_name`, `source` (one of `inline` \| `name` \| `path`), `resumed` (bool).               |
| `workflow.completed`                  | A run reaches a terminal status.                                       | `status` (`Completed` \| `Failed` \| `Cancelled`), `agent_count`, `total_tokens`, `duration_ms`. |
| `workflow.phase_completed`            | A phase group has no further pending agents and the run moves past it. | `phase_index`, `title`, `agent_count`.                                                           |
| `workflow.agent_cap_exceeded`         | The agent-call cap guard trips on a spawn.                             | `agent_count`, `cap` (the `MAX_AGENT_CALLS` value in force).                                     |
| `workflow.budget_cap_exceeded`        | The budget guard trips on a spawn.                                     | `spent`, `total`.                                                                                |
| `workflow.journal_respawn`            | A stalled attempt is respawned, or a diverged replay re-spawns a step. | `agent_index`, `reason` (one of `stall` \| `divergence`).                                        |
| `workflow.saved`                      | A workflow script is saved to a named registry location.               | `manifest_name`, `scope` (one of `project` \| `user`).                                           |
| `workflow.keyword_suggested`          | The host suggests the extension from a keyword trigger.                | `manifest_name?`.                                                                                |
| `workflow.usage_warning_acknowledged` | The user acknowledges the usage warning in the approval flow.          | `manifest_name`, `decision` (one of `run_once` \| `always_allow` \| `declined`).                 |

### Subagent namespace

These events cover both surfaces' subagent lifecycle. The `definition` field is the
resolved `SubagentDefinition` name; `scope` is one of `builtin` \| `user` \|
`project` (the `SubagentScope`). The agent-call cap and the workflow budget still
report through the `workflow.` events above; the subagent events report
delegation-specific moments.

| Event                               | Emitted at (high level)                                                                              | Payload (besides `run_id`)                                                                                                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `subagent.spawned`                  | A subagent session is constructed and starts its loop, on either surface.                            | `definition`, `scope`, `agent_index`, `context_mode` (one of `fresh` \| `fork`), `isolation` (one of `none` \| `worktree` \| `jj_workspace`), `depth`, `background` (bool). |
| `subagent.completed`                | A subagent finishes and returns a value.                                                             | `definition`, `agent_index`, `tokens`, `tool_calls`, `turns`, `duration_ms`.                                                                                                |
| `subagent.failed`                   | A subagent attempt fails (error, hard abort after `GRACE_TURNS`, or isolation setup failure).        | `definition`, `agent_index`, `reason` (one of `error` \| `turn_abort` \| `isolation`), `duration_ms`.                                                                       |
| `subagent.definition_saved`         | The Agent tool's CRUD create or update persists a definition.                                        | `definition`, `scope`, `action` (one of `create` \| `update`).                                                                                                              |
| `subagent.recursion_depth_exceeded` | A delegation is refused because it would exceed `DEFAULT_SUBAGENT_DEPTH` or close an ancestry cycle. | `definition`, `depth`, `limit` (the `DEFAULT_SUBAGENT_DEPTH` value in force), `reason` (one of `depth` \| `cycle`).                                                         |

### Where these fire (and where the detail lives)

This page fixes the event names and payloads. The mechanics that produce each
emission point are owned elsewhere; the table below points each event at its owning
page so an engineer can find the exact trigger.

| Event                                                                                 | Owning page                                                                                                                                                                |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workflow.launched`, `workflow.completed`                                             | [09 — Control Surface](09-control-surface-and-approval.md) drives invocation; the run driver in [05 — Agent Runner](05-agent-runner.md) reports the terminal `RunOutcome`. |
| `workflow.phase_completed`                                                            | [04 — Orchestration Primitives](04-orchestration-primitives.md) (phase grouping); the runner settles the group.                                                            |
| `workflow.agent_cap_exceeded`, `workflow.budget_cap_exceeded`                         | [06 — Budgets and Limits](06-budgets-and-limits.md).                                                                                                                       |
| `workflow.journal_respawn`                                                            | [05 — Agent Runner](05-agent-runner.md) (stall respawn) and [07 — Journal and Resume](07-journal-and-resume.md) (divergence).                                              |
| `workflow.saved`, `workflow.keyword_suggested`, `workflow.usage_warning_acknowledged` | [09 — Control Surface and Approval](09-control-surface-and-approval.md).                                                                                                   |
| `subagent.spawned`, `subagent.completed`, `subagent.failed`                           | [05 — Agent Runner](05-agent-runner.md) (the runner and spawn substrate) and [13 — Subagents](13-subagents.md) (definition resolution, context mode, isolation).           |
| `subagent.definition_saved`                                                           | [09 — Control Surface and Approval](09-control-surface-and-approval.md) (the Agent tool's CRUD path) and [13 — Subagents](13-subagents.md) (definition format and scope).  |
| `subagent.recursion_depth_exceeded`                                                   | [13 — Subagents](13-subagents.md) (the recursion bound and ancestry-cycle check).                                                                                          |

A telemetry event is emitted at most once per logical occurrence. The cap and
budget events fire on the trip, not on each subsequent blocked spawn, so a run that
hits a ceiling and then keeps trying to launch agents emits one cap or budget
event, not one per attempt. The same single-signal rule governs
`subagent.recursion_depth_exceeded`: one refused delegation emits one event.

## Relationship to the run result

The `RunOutcome` returned by the run driver (`{ result, agent_count, logs,
failures, duration_ms }`, see [05 — Agent Runner](05-agent-runner.md)) and the
`RunRecord` snapshot (see [07 — Journal and Resume](07-journal-and-resume.md))
both draw on the progress stream: `logs` and `progress_snapshot` are the retained
tail of that stream. Telemetry events are not part of either structure; they are a
separate, fire-and-forget channel to the operator. A consumer that wants the full
history of a finished run reads the `RunRecord`; a consumer that wants live
movement subscribes to the `ProgressEvent` stream; a consumer that wants
aggregate operational measurements reads the `Telemetry` sink.

## Assumptions and open questions

**Assumptions**

- The host `Telemetry` port is fire-and-forget: pushing a `TelemetryEvent` does not
  block the orchestrator or any worker, and a slow or absent sink does not stall or
  fail a run. The Bridge hop to the shell and the Pi event bus inherits this
  best-effort contract.
- The live UI subscribes to the `ProgressEvent` stream directly and does not rely
  on telemetry to render run movement.
- `tokens`, `tool_calls`, and `duration_ms` on an `AgentStateChanged` event come
  from the same per-attempt `AgentResult` the runner already produces; this page
  surfaces them and does not measure them.
- A directly delegated subagent and a workflow `agent()` call share one runner and
  one progress vocabulary, so the live UI renders both with the same five-state row
  and needs no second progress model.
- `run_id` is available to the emitter for every telemetry event because the run
  directory and `RunId` are established before the first agent spawns.

**Decisions**

- _Two separate streams._ **`ProgressEvent` and `TelemetryEvent` are independent.**
  One serves a human watching a run, the other serves the operator of the harness;
  neither is derived from the other, so a change to one model does not perturb the
  other.
- _Direct subagents reuse AgentStateChanged._ **The Agent surface emits no new
  progress variant.** A directly delegated subagent moves through the same five
  states as a workflow `agent()` call, so the UI stays one model wide and the spawn,
  turn, and done moments map onto `Queued`/`Running`/`Done` rather than minting
  parallel states.
- _Subagent telemetry under its own namespace._ **Subagent lifecycle events live
  under `subagent.`, alongside the unchanged `workflow.` events.** A second closed
  namespace keeps the delegation signal distinct from the run signal in a shared
  sink while leaving the workflow catalogue untouched.
- _Bounded progress buffer._ **The progress buffer is a ring capped at
  `LOG_BUFFER_CAP` that drops oldest-first.** An unattended run can emit far more
  progress than a viewer needs; a bounded ring keeps memory flat and preserves the
  most recent activity, which is what the retained snapshot and a watcher want.
- _Truncate previews at the source._ **Every `preview` and prompt-derived `label`
  is cut to `PREVIEW_CHARS` before it enters an event.** Truncating at emission,
  not at render, keeps the buffer and the snapshot small and guarantees no
  full-size value ever rides the stream.
- _One event per occurrence._ **Cap, budget, and recursion-depth telemetry fire on
  the trip, not on each blocked attempt.** A run that keeps trying after a ceiling
  produces one signal, not a flood.

**Open questions**

- Whether `AgentStateChanged` should carry an attempt counter so the UI can
  distinguish a respawn (after a stall) from the first attempt of the same
  invocation, rather than reading respawns only from `workflow.journal_respawn`.
- Whether a per-turn telemetry event (rather than only the `turns` count on
  `subagent.completed`) is warranted for the direct surface, or whether the
  turn-governance moments are adequately observable through `subagent.failed` with
  `reason: turn_abort`.
- Whether a `workflow.cancelled` telemetry event is warranted, or whether the
  `status` field on `workflow.completed` covering `Cancelled` is sufficient.
- Whether the progress buffer should record a count of dropped entries so a viewer
  can tell that the oldest activity was evicted under load.
