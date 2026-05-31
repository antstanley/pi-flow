# 09 — Control Surface and Approval

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page owns the two entry points the extension registers with Pi and the gating
and approval they share. The first is the `RunWorkflow` tool/command, through which
a caller starts or resumes a workflow. The second is the `Agent` tool/command,
through which the main Pi agent delegates to a named `SubagentDefinition` directly
and performs definition development. Both surfaces share one `SubagentRegistry` and
one `SubagentRunner`, and both pass through the same gating and the same
`PermissionGate`. The extension owns permission gating because Pi provides none.

This page defines, for `RunWorkflow`, the input and output contracts, how a
workflow reference resolves, where the resolved script is persisted, the order in
which gating checks run and the stable error code each failure carries, the
approval flow that runs when no rule pre-allows a workflow, and how saved/named
workflows are stored and resolved. For the `Agent` tool it defines the modes
(single, parallel, chain), the definition CRUD and doctor actions, and the shared
gating and approval keyed on the subagent name.

It builds on:

- [01-domain-model.md](./01-domain-model.md) for the `ApprovalRequest`,
  `ApprovalDecision`, `WorkflowManifest`, `PhaseSpec`, `RunId`, `SubagentDefinition`,
  `SubagentScope`, and `SubagentRegistryEntry` shapes.
- [05-agent-runner.md](./05-agent-runner.md) for the `SubagentRunner` that both
  surfaces drive, definition resolution, allowlist computation, and isolation.
- [07-journal-and-resume.md](./07-journal-and-resume.md) for resume by `RunId`
  and the run directory layout.
- [08-host-port.md](./08-host-port.md) for the `Settings`, `PermissionGate`,
  `SessionStore`, and `WorkflowRegistry` traits these surfaces drive.
- [10-observability.md](./10-observability.md) for the telemetry events emitted
  along the way, including subagent lifecycle events.
- [13-subagents.md](./13-subagents.md) for the `SubagentDefinition` format,
  discovery, precedence, and the registry the `Agent` tool reads and writes.
- [14-pi-integration-and-packaging.md](./14-pi-integration-and-packaging.md) for
  how the TypeScript adapter shell registers both tools and the command with Pi.

## Scope

The control surface is the boundary between the caller (a model turn or a user
action) and the extension's runners. Each surface accepts a request, resolves it,
gates it, obtains approval when required, and hands off. The `RunWorkflow` surface
hands a script to the run driver; the `Agent` surface hands a delegation to the
`SubagentRunner`. Neither surface executes a script (that is the run driver,
[03-execution-engine.md](./03-execution-engine.md)) and neither spawns subagents
itself (that is the agent runner, [05-agent-runner.md](./05-agent-runner.md)).

```
caller (model turn or user action)
  |
  +---------------------------+---------------------------+
  |                                                       |
  v                                                       v
RunWorkflow tool/command                          Agent tool/command
  |  resolve reference (path > name > inline)        |  resolve definition (by name)
  |  persist resolved script  ----> SessionStore     |  or CRUD / doctor action
  |  gate (ordered checks)     ----> Settings        |  gate (shared checks) ---> Settings
  |  approve if not pre-allowed -> PermissionGate     |  approve if not pre-allowed -> PermissionGate
  |  mint / reopen RunId       ----> SessionStore     |
  v                                                   v
run driver  (03 execution engine)               SubagentRunner (05 agent runner)
        \                                            /
         \------ shared SubagentRegistry -----------/
```

## Two registered surfaces

The TypeScript adapter shell registers two tools and one command with Pi (see
[14-pi-integration-and-packaging.md](./14-pi-integration-and-packaging.md)):

- `RunWorkflow` — start or resume a dynamic workflow. The workflow's own
  `agent()` calls reach subagents indirectly through the run driver and the
  `SubagentRunner`.
- `Agent` — delegate to a named `SubagentDefinition` directly, and create, update,
  delete, read, and list definitions.

Both surfaces resolve and drive the same `SubagentRegistry` and the same
`SubagentRunner -> SubagentSpawner` port, so a definition created through the
`Agent` tool is visible to a workflow's `agent(prompt, { definition })` call and
the reverse. Both surfaces pass through the same gating and the same
`PermissionGate`. The sections below cover `RunWorkflow` first, then the `Agent`
tool, then the gating and approval the two share.

## The RunWorkflow tool/command

There is one workflow entry point, logical name `RunWorkflow`, invocable as a
`workflow` command. It is the externally callable surface for dynamic workflows.

### Input contract

| Field           | Type   | Required    | Description                                                                             |
| --------------- | ------ | ----------- | --------------------------------------------------------------------------------------- |
| `script`        | string | conditional | Inline script source, including the manifest header.                                    |
| `name`          | string | conditional | A saved/named workflow to resolve through `WorkflowRegistry`.                           |
| `path`          | string | conditional | A path-referenced workflow file to resolve through `SessionStore`.                      |
| `args`          | value  | no          | The caller-supplied input value, passed verbatim to the script as `args`.               |
| `title`         | string | no          | Accepted and ignored. The run title comes from the manifest.                            |
| `description`   | string | no          | Accepted and ignored. The run description comes from the manifest.                      |
| `resume_run_id` | string | no          | A prior `RunId`. When present, the call resumes that run instead of starting a new one. |

At least one of `script`, `name`, or `path` is required. When more than one is
present, resolution precedence is **`path` > `name` > inline `script`**: a
present `path` wins over a present `name`, which wins over an inline `script`.
The losing fields are not consulted. `title` and `description` are part of the
input contract for caller convenience and forward compatibility but never affect
behavior; the canonical title and description always come from the parsed
`WorkflowManifest` (see [01-domain-model.md](./01-domain-model.md)).

`args` is opaque to the control surface. It is not inspected, validated, or
canonicalized here; it is forwarded to the run driver and reaches the script as
the `args` global.

### Output contract

| Field            | Type   | Present when                                                | Description                                                                                                          |
| ---------------- | ------ | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `status`         | string | always                                                      | Outcome class of the call. One of `started`, `resumed`, `awaiting_approval`, `declined`, `error`.                    |
| `task_id`        | string | always                                                      | An identifier for this control invocation, stable for the life of the call. Distinct from `run_id`.                  |
| `run_id`         | string | when a run is started or resumed                            | The `RunId` of the run. The resume token IS this value (see [07-journal-and-resume.md](./07-journal-and-resume.md)). |
| `summary`        | string | when a run completes synchronously, or for an error/decline | Short human-facing summary of the outcome.                                                                           |
| `transcript_dir` | string | when a run directory exists                                 | Path to the run directory holding journal, record, and subagent transcripts.                                         |
| `script_path`    | string | on every invocation that reaches persistence                | Path to the persisted resolved script, so the caller can edit and re-run.                                            |
| `warning`        | string | when a non-fatal advisory applies                           | Advisory text (for example, a usage warning surfaced without blocking).                                              |
| `error`          | string | when `status` is `error` or `declined`                      | The stable error code (see gating below) plus a message.                                                             |

`task_id` names the control invocation and is always present; `run_id` names the
execution and appears only once a run is started or reopened. The two are never
the same value. `script_path` is returned on every invocation that gets as far as
persistence, including invocations that later fail a downstream gate, so a caller
always has an editable artifact to fix and resubmit.

### Script persistence

Every invocation that resolves to a concrete script persists that resolved script
before gating completes. The script is written under the session directory at:

```
<session>/workflows/scripts/<slug>-<run_id>.rhai
```

`<slug>` derives from the manifest `name`; `<run_id>` is the `RunId` for this
invocation (minted up front for a new run, or the prior `RunId` on resume). The
file is created with mode `RUN_FILE_MODE` and its parent directory with mode
`RUN_DIR_MODE`. The path is returned as `script_path` so the caller can edit and
re-run. Persistence is unconditional for resolved scripts: it happens whether or
not approval is later required and whether or not a downstream gate fails, because
the persisted, editable artifact is the caller's means of correcting a rejected
script.

Persistence emits the `workflow.saved` telemetry event
([10-observability.md](./10-observability.md)) only when the persist is a save to
a named workflows directory (see Saved/named workflows below). Routine
per-invocation persistence of the resolved script under `scripts/` is not a save
and does not emit `workflow.saved`.

### Saved/named workflows

A workflow can be saved so a later invocation references it by `name` instead of
inlining its source. There are two save locations, both resolved through
`WorkflowRegistry` ([08-host-port.md](./08-host-port.md)):

- a **project** workflows directory, scoped to the current project, and
- a **user** workflows directory, scoped to the user across projects.

#### Save

A save writes the resolved script into one of those directories under a filename
derived from the manifest `name`. A save refuses to clobber an existing saved
workflow of the same name unless an overwrite is explicitly requested; without
the overwrite flag, a name collision is refused and the existing file is left
untouched. A successful save emits the `workflow.saved` telemetry event
([10-observability.md](./10-observability.md)).

#### Resolve

When `RunWorkflow` receives a `name` (and no winning `path`), it resolves that
name through `WorkflowRegistry`. The registry enumerates available names and
returns the source for a requested name. Resolution that finds no matching name
is a step-3 `resolution_error`. The registry is consulted only for the `name`
path of the precedence rule; `path` resolution goes through `SessionStore` and
inline `script` needs no resolution beyond reading the field.

The registry is also the source for the keyword-trigger suggestion surface: when
`Settings` enables the keyword-trigger toggle and a turn matches a saved
workflow's trigger conditions, the host may surface a suggestion and emit
`workflow.keyword_suggested` ([10-observability.md](./10-observability.md)). The
suggestion is advisory; it does not invoke `RunWorkflow` on its own.

### Resume through this surface

A resume is an ordinary `RunWorkflow` invocation that carries `resume_run_id`.
The control surface reuses that `RunId` so the same run directory is reopened, and
the reference (`script`/`name`/`path`) plus `args` must match the original run for
the replay to be sound; the determinism rules in
[07-journal-and-resume.md](./07-journal-and-resume.md) govern what replays and
what runs live. Resume is same-session only; a `resume_run_id` minted in another
session does not resolve and fails at the resolution gate. A resume whose target
run is still `Running` fails the step-6 `resume_still_running` gate. A successful
resume returns `status` `resumed` and the same `run_id`.

## The Agent tool/command

The `Agent` tool/command lets the main Pi agent delegate to a named
`SubagentDefinition` directly and develop definitions. It is registered alongside
`RunWorkflow` and shares the `SubagentRegistry` and the `SubagentRunner`. Selection
of a subagent is always **by name**: the registry enumeration exposes each
definition's `name` and `description` for the caller to choose from, and there is
no automatic description-matching dispatcher. The caller names the definition; the
registry resolves the name (case-insensitive) with precedence project over user
over built-in, re-scanned on each invocation (see
[13-subagents.md](./13-subagents.md)).

The `Agent` tool carries an `action` field selecting one of two families:
delegation (run a definition) or development (CRUD plus doctor).

### Delegation modes

Delegation runs one or more subagents through the shared `SubagentRunner`. There
are three modes.

| Mode       | Input                                                                   | Behavior                                                                                                                                                                                                |
| ---------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `single`   | `{ definition, task }`                                                  | Resolve `definition` by name; run one subagent with `task` as its prompt.                                                                                                                               |
| `parallel` | `{ tasks: [ { definition, task, count? } ], concurrency?, isolation? }` | Run the listed delegations concurrently. `count` fans a single entry into that many copies; `concurrency` bounds in-flight subagents; `isolation` overrides the per-definition isolation for this call. |
| `chain`    | ordered list of steps, each `{ definition, task }`                      | Run the steps in order; each step's output feeds the next step as input.                                                                                                                                |

In every mode, `definition` names a `SubagentDefinition` and resolves through the
registry; `task` is the prompt handed to that subagent. The runner computes the
tool allowlist, picks the context mode and isolation, and spawns through the
`SubagentSpawner` port, as described in [05-agent-runner.md](./05-agent-runner.md).
Background direct subagents are bounded by `MAX_BACKGROUND_SUBAGENTS` and direct
delegation depth by `DEFAULT_SUBAGENT_DEPTH` (constants in
[12-development.md](./12-development.md)); foreground subagents bypass the
background queue. The direct background bound and the workflow `ConcurrencyLimiter`
are two independent budgets ([05-agent-runner.md](./05-agent-runner.md)). A
`parallel` or `chain` delegation may also carry an optional `approval_granularity`
of `combined` (default) or `per_name`, which controls how the delegation is gated
when approval is required (see [Subagent approval](#subagent-approval)).

Delegation output reports, per subagent, its resolved definition name, status, and
result, and for `chain` the ordered step results. Subagent lifecycle events are
emitted to telemetry ([10-observability.md](./10-observability.md)).

### Definition development (CRUD and doctor)

The development actions operate on `SubagentDefinition` files through the registry
and its scopes. Each write action names a `scope` of `user` or `project`; the
built-in scope is read-only and is never a write target.

| Action   | Input                             | Effect                                                                                                                                                                                                                                   |
| -------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `create` | `{ scope, definition }`           | Write a new definition markdown file (YAML frontmatter plus body) under the named scope's Pi agents directory. Refuses to clobber an existing name in that scope unless overwrite is explicitly requested.                               |
| `update` | `{ scope, name, definition }`     | Replace an existing definition of `name` in the named scope.                                                                                                                                                                             |
| `delete` | `{ scope, name, warn_dangling? }` | Remove the definition of `name` from the named scope. The removal is silent by default; with `warn_dangling: true`, the action also reports any saved workflows whose `definition` field references `name`, without blocking the delete. |
| `get`    | `{ name, scope? }`                | Return the resolved definition for `name` (name + description + fields + source). With `scope`, read that scope's copy; without, the resolved winner by precedence.                                                                      |
| `list`   | `{ scope? }`                      | Enumerate definitions as name + description + scope + `source_path`. With `scope`, list that scope only; without, the merged resolved set.                                                                                               |
| `doctor` | `{}`                              | Read-only diagnostics: report definitions that fail validation, name collisions across scopes, missing required frontmatter, and unresolvable tool or model references. Mutates nothing.                                                 |

A markdown file is a valid definition only if its frontmatter carries both `name`
and `description`; `create` and `update` reject a body that does not. `get`,
`list`, and `doctor` are read-only; `doctor` never writes and reports findings
without changing the registry. The write scopes are `user` (the user's Pi agents
directory) and `project` (the project's Pi agents directory); the built-in scope
ships with the extension and is not writable.

## Shared gating and error codes

Both surfaces run an ordered sequence of gating checks. The first check that fails
stops the invocation, sets `status` to `error`, and returns that check's stable
error code in `error`. The codes are stable strings; callers may branch on them.
The order is fixed so that the same input always fails on the same, earliest
applicable reason.

Gates 1 and 2 are shared by both surfaces and run first, before any resolution or
development work. Gates 3 through 6 below are the `RunWorkflow` resolution chain.
The `Agent` tool runs gates 1 and 2, then a resolution gate of its own.

| Order | Check                    | Error code                 | Fails when                                                                                                                                                                                                                                                                                              |
| ----- | ------------------------ | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Policy-disabled          | `policy_disabled`          | A managed setting or an explicit off switch disables the extension. Read from `Settings`.                                                                                                                                                                                                               |
| 2     | Not enabled for session  | `not_enabled_for_session`  | The org capability, availability, or the per-session toggle does not enable the extension for this session. Read from `Settings`.                                                                                                                                                                       |
| 3     | Resolution error         | `resolution_error`         | The reference cannot be resolved to source: missing reference, unknown `name`, unreadable `path`, or script exceeding `MAX_SCRIPT_BYTES`. For the `Agent` tool, an unknown `definition` name or a missing target for an `update`/`delete`/`get` also fails here.                                        |
| 4     | Invalid manifest         | `invalid_manifest`         | The manifest header is missing, is not a pure constant literal, or fails validation (for example a missing or empty `name`/`description`). Returned as a value by the parser; never a panic. For an `Agent` `create`/`update`, a definition whose frontmatter lacks `name` or `description` fails here. |
| 5     | Non-deterministic script | `non_deterministic_script` | The body reads the current time or generates randomness, or otherwise reaches for a facility the sandbox does not provide. (`RunWorkflow` only; the `Agent` tool has no Rhai body to check.)                                                                                                            |
| 6     | Resume still running     | `resume_still_running`     | `resume_run_id` names a run whose status is `Running`; an in-flight run cannot be resumed until it stops. (`RunWorkflow` only.)                                                                                                                                                                         |

Notes on the order:

- Policy and session gates (1 and 2) run before any resolution work on both
  surfaces, so a disabled extension reveals nothing about the reference or the
  registry.
- Resolution (3) precedes manifest/definition validation (4) because there is
  nothing to validate until the reference resolves. For `RunWorkflow`,
  `MAX_SCRIPT_BYTES` is enforced here, before parsing, so an oversized script
  fails fast. For the `Agent` tool, an unresolvable `definition` name is a step-3
  `resolution_error`.
- Manifest validation (4) precedes the determinism check (5) because the
  determinism check inspects the compiled body, which is produced after the
  manifest parses. The parser returns a `ParsedScript` or a `ManifestError`
  value; a `ManifestError` maps to `invalid_manifest`. For `Agent`
  `create`/`update`, frontmatter that omits `name` or `description` maps to
  `invalid_manifest`.
- The determinism check (5) rejects a body that reaches for the clock or
  randomness. Determinism is the property that makes journaling and replay sound
  (see [07-journal-and-resume.md](./07-journal-and-resume.md)); a script that
  could read time or chance is refused before it can run. The `Agent` tool has no
  Rhai body and skips this gate.
- The resume gate (6) is last among gates because it concerns the target run, not
  the script: it applies only when `resume_run_id` is present and runs after the
  script is confirmed valid and deterministic. Resume is same-session only; a
  `resume_run_id` from another session resolves to nothing and fails at step 3.

Each gate failure emits no run; for `RunWorkflow`, `script_path` is still returned
when persistence (which precedes gating for a resolved script) succeeded. The
usage-warning and approval steps below run only after all applicable gates pass.

```
   input (RunWorkflow or Agent)
     |
  [1] policy_disabled? --------------------- yes --> error
     | no
  [2] not_enabled_for_session? ------------- yes --> error
     | no
  resolve
     |  RunWorkflow: reference (path > name > inline), persist -> script_path
     |  Agent:       definition by name, or CRUD/doctor target
     |
  [3] resolution_error? -------------------- yes --> error
     | no
  [4] invalid_manifest? --------------------- yes --> error
     | no
  [5] non_deterministic_script? (RunWorkflow) yes --> error
     | no
  [6] resume_still_running? (RunWorkflow)  -- yes --> error
     | no
  approval / pre-allow (PermissionGate)
     |
  start run  | run subagent  | apply CRUD action
```

## Shared approval flow

After gating passes, the control surface asks the `PermissionGate`
([08-host-port.md](./08-host-port.md)) to resolve the invocation. The gate is
name-keyed and returns `Deny`, `Ask`, or `Allow`. The extension owns this gate
because Pi provides no permission gating of its own. The key is the workflow's
manifest `name` for `RunWorkflow` and the subagent's `name` for the `Agent`
delegation modes.

- `Allow` (a rule pre-allows this name): the invocation proceeds immediately. No
  `ApprovalRequest` is presented.
- `Deny`: the invocation is refused with `status` `declined`.
- `Ask`: an `ApprovalRequest` is presented to the user.

### Workflow approval

When no rule pre-allows the workflow, the control surface builds and presents an
`ApprovalRequest` ([01-domain-model.md](./01-domain-model.md)) carrying:

- the parsed `WorkflowManifest` (name, description, optional title and
  `when_to_use`),
- the parsed phase list (the `PhaseSpec` entries from the manifest), and
- a usage warning describing that the workflow runs unattended, fans out
  subagents, and spends from the turn's shared token budget.

The user responds with an `ApprovalDecision`. The outcomes are:

| Outcome                          | Effect                                                                                                                                                | Rule change                    | Telemetry                             |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------- |
| Run once                         | The run starts this one time. No rule is added; the next invocation asks again.                                                                       | none                           | `workflow.usage_warning_acknowledged` |
| Always allow this named workflow | An allow rule keyed on the manifest `name` is added through `PermissionGate`; the run starts. Future invocations of the same name resolve to `Allow`. | add allow rule keyed on `name` | `workflow.usage_warning_acknowledged` |
| Decline                          | The run does not start. `status` is `declined`.                                                                                                       | none                           | `workflow.usage_warning_acknowledged` |

The allow rule added by "Always allow this named workflow" is keyed on the
manifest `name`, so it pre-allows every future invocation that resolves to a
workflow with that name, regardless of whether it arrives as inline `script`, by
`name`, or by `path`.

#### Pre-run script edit

Before confirming any outcome, the user may edit the script. An edit replaces the
resolved source and re-enters gating from step 3 (resolution is already done, but
the edited source is re-parsed, re-validated, and re-checked for determinism)
before approval is requested again on the edited script. An edit re-persists the
script under the same `script_path` so the returned path always reflects what
actually runs. An edit does not carry over a prior "Always allow" decision; the
edited script is approved on its own terms.

### Subagent approval

The `Agent` delegation modes resolve through the same `PermissionGate`, keyed on
the subagent `name`. When no rule pre-allows the named subagent, the control
surface presents an `ApprovalRequest` carrying the resolved `SubagentDefinition`
(name, description, model, resolved tool allowlist, context mode, isolation) and a
usage warning that the subagent runs autonomously and spends from the turn's
shared token budget. The decision outcomes mirror the workflow flow: run once;
always allow this named subagent (adds an allow rule keyed on the subagent
`name`); or decline. A `parallel` or `chain` delegation is gated once by default:
one combined `ApprovalRequest` lists every distinct subagent `name` in the
delegation, and "always allow" then adds an allow rule for each listed name.
Setting `approval_granularity: per_name` instead presents one `ApprovalRequest`
per distinct subagent `name`, so each name is gated on its own. A name already
pre-allowed by a rule is never re-presented in either mode.

The development actions (`create`, `update`, `delete`, `get`, `list`, `doctor`)
do not run a subagent and so do not present a subagent run-approval. They still
pass the shared policy and session gates (1 and 2); write actions
(`create`/`update`/`delete`) follow the host's standard file-write confirmation
through Pi, and the read-only actions (`get`/`list`/`doctor`) need no approval.

```
  PermissionGate.resolve(name)         (name = workflow name or subagent name)
        |
   +----+--------------------+
   |        |                |
 Allow     Ask             Deny
   |         |               |
proceed  present           status =
         ApprovalRequest    declined
            |
        +---+-----------------------------+
        |          |                      |
    Run once   Always allow          Decline
        |        (key = name)             |
     proceed    add allow rule;        status =
                proceed                 declined
        |          |
        +----+-----+
             |
   (workflow only: user may edit script first -> re-gate from step 3)
```

## Telemetry emitted by the control surface

The control surface emits the following events (payloads defined in
[10-observability.md](./10-observability.md)):

| Event                                                       | Emitted when                                                                                                                                                                              |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workflow.launched`                                         | A run is started or resumed by a `RunWorkflow` invocation.                                                                                                                                |
| `workflow.saved`                                            | A resolved script is saved to a project or user workflows directory.                                                                                                                      |
| `workflow.usage_warning_acknowledged`                       | The user acknowledges a usage warning by choosing Run once, Always allow, or Decline (the `decision` payload field records which).                                                        |
| `workflow.keyword_suggested`                                | A saved workflow is suggested by the keyword-trigger surface.                                                                                                                             |
| `subagent.spawned`, `subagent.completed`, `subagent.failed` | An `Agent` delegation (single, parallel, or chain) dispatches subagents; the runner emits these lifecycle events per subagent (payloads in [10-observability.md](./10-observability.md)). |
| `subagent.definition_saved`                                 | An `Agent` `create` or `update` action persists a definition.                                                                                                                             |

Run-lifecycle events (`workflow.completed`, `workflow.phase_completed`,
`workflow.agent_cap_exceeded`, `workflow.budget_cap_exceeded`,
`workflow.journal_respawn`) and the per-subagent lifecycle events come from the
run driver and runner, not from this surface; they are listed in
[10-observability.md](./10-observability.md).

## Assumptions and open questions

**Assumptions**

- The host presents the `ApprovalRequest` and collects the `ApprovalDecision`
  through its own UI; the control surface supplies the request contents and
  consumes the decision but does not render anything itself.
- `Settings` exposes enough to evaluate the policy-disabled and
  not-enabled-for-session gates without resolving the reference or the registry,
  so gates 1 and 2 can run first on both surfaces.
- `WorkflowRegistry` filenames derive deterministically from the manifest `name`,
  so a save target and a later resolve agree on the same path; the same holds for
  `SubagentDefinition` filenames under each scope's Pi agents directory.
- The `task_id` for a control invocation is allocated by the host independently of
  the `RunId` and is meaningful even when no run starts (for example, on a gate
  failure or a decline).
- The same `PermissionGate` keying scheme serves both surfaces because workflow
  manifest names and subagent definition names occupy distinct, recognizable
  namespaces, so an allow rule for one does not pre-allow the other.

**Decisions**

- _Two surfaces, one runner and one gate._ **`RunWorkflow` and `Agent` are
  registered separately but share the `SubagentRegistry`, the `SubagentRunner`,
  the gating chain, and the `PermissionGate`.** A definition is reachable from a
  workflow and from direct delegation without duplicated resolution or policy.
- _Selection by name, no auto-dispatcher._ **The caller names the
  `SubagentDefinition`; the registry resolves the name case-insensitively and
  exposes name + description for selection.** There is no description-matching
  dispatcher, so dispatch is explicit and reproducible.
- _Path > name > inline precedence._ **A present `path` wins over `name`, which
  wins over inline `script`.** The losing fields are not consulted, so a caller
  that pins a `path` always runs that file even if a `name` or inline body is also
  supplied, which removes ambiguity about which source ran.
- _Persist before gating._ **A resolved script is persisted, and `script_path`
  returned, before the manifest, determinism, and resume gates run.** A caller
  whose script is rejected still receives an editable artifact to fix and
  resubmit.
- _Stable, ordered error codes._ **Each gate carries a distinct stable code and
  the gates run in a fixed order.** The same input always fails on the earliest
  applicable reason with the same code, which lets callers branch on the code.
- _Title and description are ignored._ **The input `title` and `description` are
  accepted for forward compatibility but never used.** The canonical values come
  from the parsed `WorkflowManifest`, so there is one source of truth for run
  identity.
- _Allow rule keyed on name._ **"Always allow" adds an allow rule keyed on the
  manifest `name` for a workflow or the subagent `name` for a delegation.** The
  pre-allow then applies regardless of how a later invocation arrives.
- _Save refuses clobber by default._ **A save and an `Agent` `create` both refuse
  a name collision unless overwrite is explicitly requested.** An accidental
  re-save cannot silently replace a saved workflow or a definition.
- _Built-in scope is read-only._ **`Agent` write actions target only the `user`
  and `project` scopes.** Built-in definitions ship with the extension and are not
  writable through the tool.
- _Combined approval by default._ **A multi-subagent `parallel`/`chain` delegation is
  gated once with one combined `ApprovalRequest` that lists every distinct subagent
  `name`; `approval_granularity: per_name` opts into one request per distinct name.**
  Gating once keeps the common case to a single decision while still allowing per-name
  review when a caller asks for it.
- _Dangling references cleaned silently._ **An `Agent` `delete` removes the definition
  without checking references by default; `warn_dangling: true` reports saved workflows
  whose `definition` field names the deleted subagent but still completes the delete.**
  A delete is never blocked by a reference, so cleanup stays simple, and the warning is
  available when a caller wants to find now-dangling references.

**Open questions**

- Whether an edited script during approval may change the manifest `name`, and if
  so whether a prior name-keyed allow rule should apply to the new name, is not
  settled. The current text treats an edit as approved on its own terms with no
  carried-over allow.
- Whether a save may target both the project and user directories in a single
  invocation, or only one at a time, is not specified here.
