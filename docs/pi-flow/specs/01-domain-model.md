# 01 — Domain Model

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page owns the entity vocabulary for Pi Flow. Every other per-app
page references the names defined here and does not redefine them. The
machine-readable shapes for these entities live in the sidecar
[canonical-types.schema.json](./canonical-types.schema.json); shared primitive
types are defined in the global
[canonical-types.schema.json](../../specs/canonical-types.schema.json).

For where these entities come from and flow to, see
[00-overview.md](./00-overview.md). The runtime semantics that produce and
consume them live in [02-script-contract.md](./02-script-contract.md),
[03-execution-engine.md](./03-execution-engine.md),
[04-orchestration-primitives.md](./04-orchestration-primitives.md),
[05-agent-runner.md](./05-agent-runner.md),
[06-budgets-and-limits.md](./06-budgets-and-limits.md),
[07-journal-and-resume.md](./07-journal-and-resume.md),
[08-host-port.md](./08-host-port.md),
[09-control-surface-and-approval.md](./09-control-surface-and-approval.md),
[10-observability.md](./10-observability.md), and
[13-subagents.md](./13-subagents.md).

## Scope

The domain model covers the durable and in-flight data of a workflow execution:
the parsed script, the run that executes it, the agent calls it makes, the
subagent definitions those calls resolve, the journal that records them, the
budget that bounds them, and the events that report progress. It defines field
sets, identifiers, relationships, and the run lifecycle. It does not define
behavior; behavior lives on the pages cited above. The subagent entities are
shared by both surfaces of the extension; their full lifecycle and the
direct-delegation modes live in [13-subagents.md](./13-subagents.md).

## Entity catalog

### WorkflowManifest

The declarative header of a script. It is parsed as a pure constant before the
body compiles or runs. It carries the identity and human-facing summary of a
workflow and the optional list of phases the run is expected to move through.

| Field       | Type               | Required | Description                                                                                                          |
| ----------- | ------------------ | -------- | -------------------------------------------------------------------------------------------------------------------- |
| name        | string             | yes      | Non-empty identity of the workflow. Used as `manifest_name` on records and as the slug source for persisted scripts. |
| description | string             | yes      | Non-empty summary of what the workflow does. Shown in approval.                                                      |
| title       | string             | no       | Display title for the live progress view.                                                                            |
| when_to_use | string             | no       | Guidance shown to a caller deciding whether to run this workflow.                                                    |
| phases      | array of PhaseSpec | no       | Ordered expected progress groups.                                                                                    |

### PhaseSpec

One declared phase inside a `WorkflowManifest`. A phase is a named progress
group; the run opens and selects phases at runtime through the `phase`
primitive, and unphased `agent()` calls inherit the current phase.

| Field  | Type   | Required | Description                               |
| ------ | ------ | -------- | ----------------------------------------- |
| title  | string | yes      | Phase name shown in progress events.      |
| detail | string | no       | Longer description of the phase.          |
| model  | string | no       | Suggested model for agents in this phase. |

### ParsedScript

The output of parsing a script source. It separates the validated manifest from
the runnable remainder. Parsing returns a `ParsedScript` or a `ManifestError`;
it never panics, and errors are returned as values.

| Field    | Type             | Required | Description             |
| -------- | ---------------- | -------- | ----------------------- |
| manifest | WorkflowManifest | yes      | The validated header.   |
| body     | ScriptBody       | yes      | The runnable remainder. |

### ScriptBody

The runnable remainder of a script after the manifest header. It is opaque at
the domain level: it holds the source text and the compiled, reusable AST. The
same `ScriptBody` is reused across the initial run and any replay so the engine
compiles once.

| Field    | Type       | Required | Description                                       |
| -------- | ---------- | -------- | ------------------------------------------------- |
| (opaque) | source/AST | yes      | The compiled remainder; not inspected by callers. |

### WorkflowRun

A single execution of a `ScriptBody`. A run is identified by a `RunId` and
carries a `Status`. It owns its on-disk journal and record, its agent counter,
its budget binding, and its cancellation signal. The run is the unit of resume.

| Field    | Type             | Required | Description                                           |
| -------- | ---------------- | -------- | ----------------------------------------------------- |
| run_id   | RunId            | yes      | Opaque token; also the resume token.                  |
| status   | RunStatus        | yes      | One of Running, Completed, Failed, Cancelled.         |
| manifest | WorkflowManifest | yes      | The header for this run.                              |
| body     | ScriptBody       | yes      | The script being executed.                            |
| args     | value            | yes      | Caller-supplied input, passed verbatim to the script. |

#### RunId

An opaque, URL-safe token minted by the host `SessionStore`. It is the only
identifier a caller needs. The resume token is the `RunId`: re-invoking with a
prior `RunId` reopens the same run directory and reuses the token. See the ID
scheme section below.

#### Status (lifecycle)

A `WorkflowRun` is in exactly one of four states. `Running` is the only
non-terminal state; the other three are terminal. The state machine is shown in
the lifecycle section below.

| Status    | Meaning                                                                 |
| --------- | ----------------------------------------------------------------------- |
| Running   | The run is in flight (or replaying). Not resumable until stopped.       |
| Completed | The run finished and produced a result.                                 |
| Failed    | The run ended with an error and no result.                              |
| Cancelled | The run was cancelled; in-flight agents already returned are preserved. |

### AgentOptions

The options object passed to an `agent()` call. Every field is optional. Field
roles are detailed in [05-agent-runner.md](./05-agent-runner.md); only the ones
listed affect the subagent outcome (and therefore the `StepKey`).

| Field            | Type          | Required | Affects StepKey | Description                                                                                                                                                                            |
| ---------------- | ------------- | -------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| label            | string        | no       | no              | Display label; defaults to a trimmed prompt preview.                                                                                                                                   |
| phase            | string        | no       | no              | Phase to record this call under; defaults to current phase.                                                                                                                            |
| model            | string        | no       | yes             | Model for the subagent; defaults to the host main model.                                                                                                                               |
| schema           | schema        | no       | yes             | Output schema; when set, a structured value is required and returned.                                                                                                                  |
| definition       | string        | no       | yes             | Name of a `SubagentDefinition` to resolve (model, tool allowlist, system prompt, context mode, isolation); defaults to a built-in workflow subagent. Replaces the former `agent_kind`. |
| isolation        | IsolationMode | no       | yes             | Working-copy isolation for the subagent; overrides the resolved definition.                                                                                                            |
| stall_timeout_ms | number        | no       | no              | Per-attempt stall timeout; defaults to DEFAULT_STALL_TIMEOUT.                                                                                                                          |

### IsolationBackend

The working-copy mechanism a `Workspace` isolation uses. The host
`WorkspaceIsolator` auto-detects the backend from the repository type. Backend
behavior lives in [05-agent-runner.md](./05-agent-runner.md) and
[08-host-port.md](./08-host-port.md).

| Variant     | Meaning                                                                 |
| ----------- | ----------------------------------------------------------------------- |
| GitWorktree | An isolated working copy as a git worktree sibling directory.           |
| JjWorkspace | An isolated working copy as a jj (Jujutsu) workspace sibling directory. |

### IsolationMode

The working-copy isolation selected for a subagent.

| Variant                     | Meaning                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| None                        | The subagent runs without an isolated working copy.                                                     |
| Workspace(IsolationBackend) | The host provides an isolated working copy via `WorkspaceIsolator`, using the named `IsolationBackend`. |

### AgentInvocation

One `agent()` call within a run. It carries a 1-based index assigned in call
order. The index is local to the run and is used in progress events and as the
agent ordinal; it is distinct from the derived `StepKey`.

| Field   | Type              | Required | Description                           |
| ------- | ----------------- | -------- | ------------------------------------- |
| index   | integer (1-based) | yes      | Position of this call within the run. |
| prompt  | string            | yes      | The prompt handed to the subagent.    |
| options | AgentOptions      | yes      | Resolved options for this call.       |

### AgentResult

The outcome of one attempt of an `agent()` call. A call may have several
attempts (stall respawns, throttle retry); this entity describes a single
attempt. The script receives `value`; the rest is recorded for the record and
events.

| Field                 | Type               | Required | Description                                                                            |
| --------------------- | ------------------ | -------- | -------------------------------------------------------------------------------------- |
| value                 | text or structured | yes      | Final text, or the validated structured value when a schema is set. Unit when skipped. |
| tokens                | number             | yes      | Tokens attributed to this attempt.                                                     |
| tool_calls            | number             | yes      | Tool-call count for this attempt.                                                      |
| stalled               | boolean            | yes      | Whether the attempt stalled.                                                           |
| stalled_reason        | string             | no       | Why it stalled, when known.                                                            |
| skipped               | boolean            | yes      | Whether the call was skipped (yields unit).                                            |
| duration_ms           | number             | yes      | Wall time of this attempt.                                                             |
| stop_reason           | string             | no       | The subagent stop reason, when present.                                                |
| output_tokens         | number             | no       | Output tokens for this attempt.                                                        |
| structured_attempts   | number             | yes      | How many structured-return attempts occurred.                                          |
| last_structured_input | value              | no       | The last structured input the subagent submitted.                                      |

### StepKey

A content-addressed key for an `agent()` call, chained over the prefix of prior
calls. It is the pair `{ version, digest }`: `version` is the integer
`STEP_KEY_VERSION` and `digest` is a SHA-256 hash computed over (in order) the
previous step key, the prompt, and a canonicalized form of the options; the
journal serializes it as the string `v<version>:<digest>` (see
[07-journal-and-resume.md](./07-journal-and-resume.md)). Because the previous key
is folded in, each key encodes the entire
prefix of prior agent calls. Option canonicalization keeps only the fields that
affect the subagent outcome (schema, model, isolation, definition, context),
sorts keys, and serializes deterministically; label, phase, and
stall_timeout_ms do not affect the key. `StepKey`s are derived, never assigned. Derivation detail lives
in [07-journal-and-resume.md](./07-journal-and-resume.md).

| Field   | Type    | Required | Description                                           |
| ------- | ------- | -------- | ----------------------------------------------------- |
| version | integer | yes      | The value of `STEP_KEY_VERSION`.                      |
| digest  | hash    | yes      | SHA-256 over previous key, prompt, canonical options. |

### JournalEntry

One line of a `RunJournal`. There are two variants. A `Started` entry records
that an attempt began; a `Completed` entry records its result. Both carry the
`StepKey` and an `agent_id`.

| Variant   | Fields                                      | Description                                     |
| --------- | ------------------------------------------- | ----------------------------------------------- |
| Started   | key: StepKey, agent_id                      | An attempt for this key began.                  |
| Completed | key: StepKey, agent_id, result: AgentResult | An attempt for this key finished with a result. |

### RunJournal

An append-only log of `JournalEntry` for one run, stored as JSONL (one entry per
line). It is the source of truth for replay: on resume it loads into a map of
completed results keyed by `StepKey`, plus a record of prior started attempts.
Format and path live in [07-journal-and-resume.md](./07-journal-and-resume.md).

| Field   | Type                  | Required | Description                          |
| ------- | --------------------- | -------- | ------------------------------------ |
| entries | array of JournalEntry | yes      | Append-only, ordered by append time. |

### RunRecord

A snapshot of a finished run, written when the run ends. It is the durable
summary used to list and inspect past runs. `created_at` is stamped by the host
`Clock`, outside the sandbox.

| Field             | Type               | Required | Description                                    |
| ----------------- | ------------------ | -------- | ---------------------------------------------- |
| run_id            | RunId              | yes      | The run identity.                              |
| created_at        | timestamp          | yes      | Host-stamped creation time.                    |
| status            | Status             | yes      | Terminal status of the run.                    |
| manifest_name     | string             | yes      | `WorkflowManifest.name`.                       |
| title             | string             | no       | `WorkflowManifest.title`.                      |
| description       | string             | yes      | `WorkflowManifest.description`.                |
| source            | string             | yes      | The resolved script source.                    |
| args              | value              | yes      | The caller-supplied input.                     |
| result            | value              | no       | The run return value, when Completed.          |
| error             | string             | no       | The error, when Failed.                        |
| agent_count       | number             | yes      | Number of agent calls launched.                |
| total_tokens      | number             | yes      | Tokens across the run.                         |
| total_tool_calls  | number             | yes      | Tool calls across the run.                     |
| duration_ms       | number             | yes      | Wall time of the run.                          |
| logs              | array of string    | yes      | Buffered log lines (capped at LOG_BUFFER_CAP). |
| phases            | array of PhaseSpec | yes      | Phases observed/declared.                      |
| progress_snapshot | object             | yes      | Final progress state for the view.             |

### Budget

A read-only handle exposed to scripts that reports the turn's token accounting.
`total` is the turn token target (a number) or unit when none is set. The budget
is turn-scoped and shared across the whole harness, not per-workflow. Semantics
and the guards that read it live in
[06-budgets-and-limits.md](./06-budgets-and-limits.md).

| Member      | Type                | Description                                                  |
| ----------- | ------------------- | ------------------------------------------------------------ |
| total       | number or unit      | The turn token target, or unit when unset.                   |
| spent()     | number              | Output tokens spent this turn across the harness.            |
| remaining() | number or unbounded | `max(0, total - spent())`, or unbounded when total is unset. |

### ProgressEvent

An event that drives the live progress view. Buffered logs are capped at
LOG_BUFFER_CAP; previews truncate at PREVIEW_CHARS. The full payload set lives in
[10-observability.md](./10-observability.md).

| Variant           | Key fields                 | Description                                                  |
| ----------------- | -------------------------- | ------------------------------------------------------------ |
| PhaseStarted      | index, title, phase_kind   | A phase group opened.                                        |
| AgentStateChanged | index, label, phase, state | An agent moved between Queued, Running, Done, Cached, Error. |
| LogLine           | message                    | A log line emitted by the script.                            |

### TelemetryEvent

An event delivered to the host `Telemetry` sink in the `workflow.` namespace.
The catalog of event names and payloads lives in
[10-observability.md](./10-observability.md).

| Field   | Type   | Description                                 |
| ------- | ------ | ------------------------------------------- |
| name    | string | An event name in the `workflow.` namespace. |
| payload | object | A small event-specific payload.             |

### SubagentDefinition

A reusable subagent persona, authored as a markdown file with a YAML frontmatter
header. The markdown body is the system prompt; the frontmatter carries the
fields below. A markdown file is a valid definition only if its frontmatter
carries both `name` and `description`. Definitions are shared by both surfaces of
the extension: an `agent()` call resolves one by `name`, and the Agent tool
delegates to one directly. The format, discovery, and precedence rules live in
[13-subagents.md](./13-subagents.md).

| Field             | Type                             | Required | Description                                                                                          |
| ----------------- | -------------------------------- | -------- | ---------------------------------------------------------------------------------------------------- |
| name              | string                           | yes      | Identity; resolution is by this name (case-insensitive).                                             |
| description       | string                           | yes      | Shown to the caller for selection.                                                                   |
| tools             | list                             | no       | Built-in tool allowlist; omitted means all built-in tools. May also select extension-provided tools. |
| disallowed_tools  | list                             | no       | Tools removed from the resolved allowlist.                                                           |
| model             | string                           | no       | Preferred model for the subagent.                                                                    |
| fallback_models   | list                             | no       | Ordered fallback models.                                                                             |
| thinking          | value                            | no       | Thinking configuration for the subagent.                                                             |
| prompt_mode       | replace \| append                | no       | How the body relates to the host prompt; defaults to replace.                                        |
| context           | ContextMode                      | no       | Conversation context for the child; defaults to Fresh.                                               |
| skills            | inherit toggle or list           | no       | Skills available to the subagent.                                                                    |
| extensions        | inherit toggle or list           | no       | Extensions available to the subagent.                                                                |
| max_turns         | number                           | no       | Per-subagent turn cap; defaults to DEFAULT_MAX_TURNS.                                                |
| isolation         | IsolationMode                    | no       | Working-copy isolation; defaults to None.                                                            |
| run_in_background | boolean                          | no       | Whether the subagent runs in the background.                                                         |
| enabled           | boolean                          | no       | Whether the definition is selectable.                                                                |
| display_name      | string                           | no       | Human-facing name for the live view.                                                                 |
| memory            | none \| user \| project \| local | no       | Memory scope the subagent reads and writes.                                                          |

### SubagentScope

The origin of a `SubagentDefinition`, used to order name collisions. Precedence
on collision is Project over User over Builtin.

| Variant | Meaning                                               |
| ------- | ----------------------------------------------------- |
| Builtin | A definition shipped with the extension.              |
| User    | A definition under the user's Pi agents directory.    |
| Project | A definition under the project's Pi agents directory. |

### ContextMode

The conversation context handed to a child subagent.

| Variant | Meaning                                                   |
| ------- | --------------------------------------------------------- |
| Fresh   | The child starts from a fresh, empty conversation.        |
| Fork    | The child branches a snapshot of the parent conversation. |

### SubagentRegistryEntry

One resolved definition together with where it came from. The registry holds one
entry per resolved name.

| Field       | Type               | Required | Description                              |
| ----------- | ------------------ | -------- | ---------------------------------------- |
| definition  | SubagentDefinition | yes      | The resolved definition.                 |
| scope       | SubagentScope      | yes      | The origin scope that won resolution.    |
| source_path | string             | yes      | The file the definition was parsed from. |

### SubagentRegistry

The resolved name -> `SubagentRegistryEntry` map. Resolution is by name
(case-insensitive); there is no automatic description-matching dispatcher. The
map applies Project over User over Builtin precedence on collision and is
re-scanned on each invocation (hot reload). Enumeration exposes each entry's
name and description for selection. Construction and tool-allowlist computation
live in [13-subagents.md](./13-subagents.md).

| Field   | Type                                 | Required | Description                  |
| ------- | ------------------------------------ | -------- | ---------------------------- |
| entries | map of name -> SubagentRegistryEntry | yes      | One entry per resolved name. |

### SubagentRequest

The spawn contract handed to the Host Port `SubagentSpawner` for one `agent()`
call. The runner computes `resolved_tools` from the definition's allowlist and
picks `context_mode` from the definition before the request is built. Trait
signatures live in [08-host-port.md](./08-host-port.md).

| Field            | Type          | Required | Description                                                                   |
| ---------------- | ------------- | -------- | ----------------------------------------------------------------------------- |
| prompt           | string        | yes      | The agent prompt.                                                             |
| system_directive | string        | yes      | The fixed directive (output literal results; final text is the return value). |
| resolved_tools   | list          | yes      | The computed tool allowlist for the subagent.                                 |
| model            | string        | yes      | The resolved model.                                                           |
| schema_tool      | tool          | no       | Synthesized structured-return tool, when a schema is set.                     |
| context_mode     | ContextMode   | yes      | The conversation context for the child (Fresh or Fork).                       |
| isolation        | IsolationMode | yes      | Working-copy isolation.                                                       |
| run_id           | RunId         | yes      | The owning run.                                                               |
| agent_index      | integer       | yes      | The 1-based index of the call.                                                |

### SubagentOutcome

The result the `SubagentSpawner` returns for a `SubagentRequest`. It carries the
subagent's final value and the accounting that becomes an `AgentResult`. Detail
lives in [08-host-port.md](./08-host-port.md).

| Field       | Type               | Description                    |
| ----------- | ------------------ | ------------------------------ |
| value       | text or structured | The subagent's final value.    |
| tokens      | number             | Tokens consumed.               |
| tool_calls  | number             | Tool calls made.               |
| stop_reason | string             | The stop reason, when present. |
| stalled     | boolean            | Whether the attempt stalled.   |

### ApprovalRequest

The request presented to the user when a run is not pre-allowed by a rule. It
carries enough to decide. The flow and outcomes live in
[09-control-surface-and-approval.md](./09-control-surface-and-approval.md).

| Field         | Type               | Description                           |
| ------------- | ------------------ | ------------------------------------- |
| manifest      | WorkflowManifest   | Identity and summary of the workflow. |
| phases        | array of PhaseSpec | The parsed phase list.                |
| usage_warning | string             | A usage warning shown to the user.    |

### ApprovalDecision

The user's choice in response to an `ApprovalRequest`.

| Variant     | Effect                                               |
| ----------- | ---------------------------------------------------- |
| RunOnce     | Run this once without adding a rule.                 |
| AlwaysAllow | Add an allow rule for this named workflow, then run. |
| Decline     | Do not run.                                          |

## ID scheme

| Identifier  | Kind                             | Minted by                 | Used for                                                   |
| ----------- | -------------------------------- | ------------------------- | ---------------------------------------------------------- |
| RunId       | Opaque, URL-safe token           | Host `SessionStore`       | Identifying a run; resume (the resume token IS the RunId). |
| agent index | Integer, 1-based, run-local      | The runner, in call order | Ordering agent calls; progress events.                     |
| StepKey     | Derived content hash (versioned) | Computed by the runner    | Journal keying; replay lookup; divergence detection.       |

A caller never constructs a `StepKey` or an agent index; both are produced by the
run. The only identifier a caller holds is the `RunId`, returned by the control
surface and supplied back to resume. Resume is same-session only, and a run that
is still in flight cannot be resumed until stopped.

## Relationships

```
WorkflowManifest ─owns─▶ PhaseSpec (0..*)
        ▲
        │ part-of
   ParsedScript ──▶ ScriptBody
        │
        │ executed-as
        ▼
   WorkflowRun ──identified-by──▶ RunId
        │  │  │
        │  │  └──reads──▶ Budget
        │  │
        │  └──emits──▶ ProgressEvent (0..*)
        │           └──emits──▶ TelemetryEvent (0..*)
        │
        ├──makes──▶ AgentInvocation (0..*) ──carries──▶ AgentOptions
        │                 │                       ├──selects──▶ IsolationMode ──▶ IsolationBackend
        │                 │                       └──names──▶ SubagentDefinition (via .definition)
        │                 │ produces
        │                 ▼
        │            AgentResult (1..* attempts)
        │                 │ keyed-by
        │                 ▼
        │              StepKey ◀──chained-over prior StepKey
        │
        ├──appends──▶ RunJournal ──holds──▶ JournalEntry (Started | Completed)
        │
        └──finishes-as──▶ RunRecord (snapshot)

Subagent resolution:
   SubagentDefinition (Builtin|User|Project)
        └──resolved-into──▶ SubagentRegistryEntry ──held-by──▶ SubagentRegistry
                                                                   │ resolve(name)
                                                                   ▼
   AgentInvocation.options.definition ──names──▶ SubagentRegistryEntry
        └──computes──▶ SubagentRequest { resolved_tools, context_mode, ... }

Host Port spawn:
   AgentInvocation ──▶ SubagentRequest ──(SubagentSpawner)──▶ SubagentOutcome ──▶ AgentResult

Control surface:
   ApprovalRequest ──(user)──▶ ApprovalDecision { RunOnce | AlwaysAllow | Decline }
```

A named `SubagentDefinition` flows from authoring to spawn along one path. The
registry resolves a definition (Project over User over Builtin) into a
`SubagentRegistryEntry`. An `AgentInvocation` whose `AgentOptions.definition`
names that entry resolves it to a model, a system prompt, a context mode, and a
tool allowlist; the runner folds those into a `SubagentRequest` (carrying
`resolved_tools` and `context_mode`) which the `SubagentSpawner` runs. With no
definition named, the runner uses the built-in default workflow subagent.

## WorkflowRun lifecycle

A run starts `Running` on launch or resume and moves to exactly one terminal
state. Terminal states do not transition.

```
            launch / resume
                  │
                  ▼
             ┌──────────┐   script returns a value
             │ Running  │ ─────────────────────────▶ ( Completed )
             │          │
             │          │   script error / spawn error / cap or budget with no result
             │          │ ─────────────────────────▶ (  Failed   )
             │          │
             │          │   cancellation signal (in-flight returns preserved)
             │          │ ─────────────────────────▶ ( Cancelled )
             └──────────┘
```

| From                           | Event                                                  | To                       |
| ------------------------------ | ------------------------------------------------------ | ------------------------ |
| (start)                        | launch or resume                                       | Running                  |
| Running                        | script returns a value                                 | Completed                |
| Running                        | script error, or terminal guard trip with no result    | Failed                   |
| Running                        | cancellation signal trips the engine progress callback | Cancelled                |
| Completed / Failed / Cancelled | —                                                      | terminal (no transition) |

Guard trips (AgentCallCapExceeded, BudgetExceeded) stop the run from launching
new agents; in-flight agents finish and their results are preserved. Whether the
run then reaches `Completed` (the script handled the error and returned) or
`Failed` (the error propagated out) depends on the script, per
[06-budgets-and-limits.md](./06-budgets-and-limits.md). A resume reuses the prior
`RunId` and reopens the same run directory; an in-flight run cannot be resumed
until it leaves `Running`.

## Required query patterns

| Pattern                  | Input             | Source                                           | Result                                                                                           |
| ------------------------ | ----------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Resume a run             | RunId             | `SessionStore` run directory                     | The reopened run with its `RunJournal` loaded; the run re-runs and replays its unchanged prefix. |
| List runs                | session directory | `SessionStore` run roots                         | The set of `RunRecord` snapshots under `runs/`.                                                  |
| Inspect a run            | RunId             | `RunRecord` at the run path                      | One `RunRecord` snapshot.                                                                        |
| Replay lookup            | StepKey (chained) | In-memory completed map loaded from `RunJournal` | The cached `AgentResult` for that key, or a miss that marks divergence.                          |
| Resolve a named workflow | name              | `WorkflowRegistry`                               | The saved `ParsedScript` source, or a resolution error.                                          |

The replay lookup uses the longest-unchanged-prefix rule: while the run has not
diverged, a `StepKey` found in the completed map returns its cached result
immediately; the first `StepKey` not found marks divergence, and every call from
that point runs live. The full rule lives in
[07-journal-and-resume.md](./07-journal-and-resume.md).

## Assumptions and open questions

**Assumptions**

- The shapes in [canonical-types.schema.json](./canonical-types.schema.json)
  mirror this page field-for-field; this prose is the description of record for
  each `$def`, and every `$def` is described here or on a page linked from here.
- `value` (used for `args`, `result`, `AgentResult.value`, and structured
  inputs) is a sandbox value type whose primitive shapes are defined in the
  global [canonical-types.schema.json](../../specs/canonical-types.schema.json).
- A run's agent index space and its `StepKey` space are independent: the index
  orders calls for humans; the `StepKey` keys them for replay.
- The sidecar [canonical-types.schema.json](./canonical-types.schema.json) carries
  the machine-readable shapes for the subagent entities (`SubagentDefinition`,
  `SubagentScope`, `ContextMode`, `IsolationBackend`, `SubagentRegistryEntry`,
  `SubagentRegistry`) alongside the workflow entities.

**Decisions**

- _RunId is the resume token._ **The opaque `RunId` is the only caller-held
  identifier and also the resume handle.** One token avoids a second
  resume-specific identifier and ties resume to the existing run directory.
- _StepKeys are derived, not assigned._ **No entity stores a caller-supplied
  step identifier.** Deriving the key from the chained prefix is what makes
  replay sound; an assigned key could drift from the call sequence.
- _Attempts versus calls._ **`AgentResult` describes a single attempt; an
  `AgentInvocation` may produce several.** This keeps stall respawns and throttle
  retries representable without overloading one record.
- _Definition replaces agent_kind._ **`AgentOptions.definition` names a
  `SubagentDefinition` by name; the former `agent_kind` field is gone.** Naming a
  reusable definition gives an `agent()` call the same persona surface the Agent
  tool delegates to, so one registry serves both surfaces.
- _Resolution is by name only._ **A caller names the `SubagentDefinition`; the
  registry does not match descriptions to dispatch.** Description-matching would
  make replay keys depend on the available set rather than the named call.

**Open questions**

- (None at this stage.)
