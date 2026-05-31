# 02 — Script Contract

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page is the contract between a workflow script author and the engine. It
defines the manifest header, the script-facing API surface, the language subset
the sandbox admits, and the authoring and determinism rules a script must obey.

A script is a single text source within [`MAX_SCRIPT_BYTES`](./06-budgets-and-limits.md).
It has two parts in fixed order: a manifest header, then the script body. The
manifest is parsed as a pure constant before the body is compiled or run. The
body is compiled to a reusable AST and executed by the engine described in
[03 — Execution Engine](./03-execution-engine.md).

```
+----------------------------------------------------------+
|  workflow script source (<= MAX_SCRIPT_BYTES)            |
|                                                          |
|  +---------------------------+                           |
|  | const manifest = #{ ... } |  <- parsed first, pure    |
|  +---------------------------+     constant literal      |
|                                                          |
|  <script body>               <- compiled to AST, run by  |
|     phase("plan");              the engine; calls the    |
|     let a = agent("...", #{}); injected primitives only  |
|     ...                                                  |
|     a                        <- last expression is the   |
|                                 run return value         |
+----------------------------------------------------------+
```

## The manifest header

The first item in the source is a constant declaration of an object literal named
`manifest`. The parser reads it before the body so that a caller can inspect a
workflow's identity, intended use, and phase plan without compiling or running the
body. The manifest must be a pure constant literal: no variables, no calls, no
string interpolation, no computed keys. Only literal scalars, arrays, and nested
object literals are permitted on its right-hand side.

The parser produces a `ParsedScript { manifest, body }` or a `ManifestError`. It
never panics. Errors are values, not exceptions, in keeping with the error-as-
values principle in the global
[architecture principles](../../specs/architecture-principles.md). The manifest
populates the `WorkflowManifest` entity defined in
[01 — Domain Model](./01-domain-model.md).

### Manifest fields

| Field         | Type                 | Required | Meaning                                                       |
| ------------- | -------------------- | -------- | ------------------------------------------------------------- |
| `name`        | string (non-empty)   | yes      | Stable identifier for the workflow; used when saving by name. |
| `description` | string (non-empty)   | yes      | What the workflow does. Shown in approval and listings.       |
| `title`       | string               | no       | Human-facing heading for progress UI.                         |
| `when_to_use` | string               | no       | Guidance on when this workflow is the right choice.           |
| `phases`      | array of `PhaseSpec` | no       | Declared progress groups; informs the UI before the run.      |

Each entry in `phases` is a `PhaseSpec` object literal:

| Field    | Type   | Required | Meaning                                             |
| -------- | ------ | -------- | --------------------------------------------------- |
| `title`  | string | yes      | Phase heading.                                      |
| `detail` | string | no       | One-line elaboration of the phase.                  |
| `model`  | string | no       | Suggested model for agents opened under this phase. |

`phases` is declarative. Declaring a phase here does not open it; the body opens a
phase at runtime with `phase(title)`. Declared phases let the UI render the plan
before any agent runs.

### Manifest validation rules

The parser rejects a manifest, returning a `ManifestError`, when any of these hold:

- The first item is not a `const manifest = #{ ... }` declaration.
- `name` or `description` is missing, not a string, or empty after trimming.
- Any optional field has the wrong type.
- `phases` is present but is not an array, or any entry is not an object literal
  with a non-empty string `title`.
- The right-hand side uses a variable, a call, interpolation, or a computed key
  (it is not a pure constant literal).

A valid manifest yields `ParsedScript { manifest, body }`, where `body` is the
opaque `ScriptBody` (source/AST) of everything after the manifest declaration.

### Manifest example

```rhai
const manifest = #{
    name: "release-notes",
    description: "Draft release notes from a list of merged change summaries.",
    title: "Release notes",
    when_to_use: "When you have several change summaries and want one combined note.",
    phases: [
        #{ title: "summarize", detail: "Condense each change to one line." },
        #{ title: "assemble",  detail: "Combine lines into a single note." },
    ],
};
```

## Script-facing API surface

These globals are the only names the engine injects. The body sees no other
host capabilities. Full semantics, including error-to-unit and short-circuit
rules, live in [04 — Orchestration Primitives](./04-orchestration-primitives.md);
this page lists signatures and one-line meanings so an author can read a script.

| Name       | Signature                                       | One-line semantics                                                                                     |
| ---------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `agent`    | `agent(prompt, options) -> result`              | Spawns one subagent; returns its final text, or a schema-validated value when `options.schema` is set. |
| `parallel` | `parallel(thunks) -> array`                     | Barrier. Runs zero-argument closures concurrently, waits for all, returns positional results.          |
| `pipeline` | `pipeline(items, stage1, stage2, ...) -> array` | No barrier between items. Each item flows through every stage independently.                           |
| `phase`    | `phase(title)`                                  | Opens or selects a named progress group inherited by later `agent()` calls.                            |
| `log`      | `log(message)`                                  | Emits one progress log line.                                                                           |
| `workflow` | `workflow(reference, args) -> value`            | Runs another saved or path-referenced workflow inline as a child, one level deep.                      |
| `args`     | value                                           | The caller-supplied input value, passed verbatim.                                                      |
| `budget`   | handle                                          | Read-only budget handle: `budget.total`, `budget.spent()`, `budget.remaining()`.                       |

### `agent(prompt, options)`

`prompt` is the instruction text. `options` is an object literal whose fields are
the `AgentOptions` entity:

| Field              | Type            | Default                                | Effect                                                                   |
| ------------------ | --------------- | -------------------------------------- | ------------------------------------------------------------------------ |
| `label`            | string          | trimmed prompt preview                 | Display name in progress events.                                         |
| `phase`            | string          | the current phase                      | Progress group for this call.                                            |
| `model`            | string          | the host's main model                  | Model for this subagent.                                                 |
| `schema`           | schema value    | unit (none)                            | When set, forces a validated structured return value.                    |
| `definition`       | string          | the built-in default workflow-subagent | Name of a `SubagentDefinition` to adopt; per-call overrides still apply. |
| `isolation`        | `IsolationMode` | `None`                                 | `Workspace` requests a host-provided isolated working copy.              |
| `stall_timeout_ms` | number          | `DEFAULT_STALL_TIMEOUT`                | Watchdog window before a stalled attempt is cancelled.                   |

`definition` names a `SubagentDefinition` whose model, tool allowlist, system
prompt, context mode, and isolation the call adopts; the other `options` fields
override the adopted values per call. With no `definition` named, a built-in
default workflow-subagent is used. Subagent definitions, their fields, discovery,
and precedence are documented in [13 — Subagents](./13-subagents.md).

Without `schema`, the call returns the subagent's final text as a string. With
`schema`, the subagent must produce a structured value validated against the
schema, and that value is returned. A skipped agent yields unit. Errors propagate
as script errors. The spawn lifecycle, structured return, and stall handling are
specified in [05 — Agent Runner](./05-agent-runner.md).

### `parallel(thunks)` and `pipeline(items, ...stages)`

Both take closures, not already-computed values, so the engine controls when each
unit of work starts. `parallel` is a barrier over zero-argument closures and
returns one positional slot per closure. `pipeline` runs each item through every
stage closure independently, with no barrier between items; a stage closure
receives `(previous_result, original_item, index)`. A closure that errors or runs
out of budget yields unit in its slot. The default for multi-stage work is
`pipeline`; reach for `parallel` only when a true barrier is needed. Closures run
on cloned scopes in the bounded worker pool, so mutations inside a closure are not
visible to the parent or to siblings; combine results after the barrier. See
[04 — Orchestration Primitives](./04-orchestration-primitives.md) for the exact
rules and the synchronized accumulator escape hatch.

### `phase(title)` and `log(message)`

`phase` opens or selects a named progress group. Later `agent()` calls without an
explicit `phase` option inherit it. `log` emits one line to the progress stream.
Both feed the observability model in [10 — Observability](./10-observability.md).

### `workflow(reference, args)`

Runs another workflow inline as a child, one level deep. The child shares the
parent's concurrency budget, agent counter, cancellation signal, and token
budget. Inside a child the `workflow` primitive is absent, which enforces single-
level nesting. `reference` resolves through the host registry described in
[09 — Control Surface and Approval](./09-control-surface-and-approval.md).

### `args` and `budget`

`args` is the caller's input, passed verbatim, and is the only channel for
external data into a run. A script that needs a time value, a seed, or any other
environment-derived input receives it through `args`. `budget` is read-only:
`budget.total` is the turn's token target or unit when none is set; `budget.spent()`
and `budget.remaining()` report turn-scoped token usage. The budget model and its
guards are specified in [06 — Budgets and Limits](./06-budgets-and-limits.md).

## The language subset

The body is written in Rhai. The engine admits a deliberately narrow subset and
injects no capabilities beyond the surface above. Configuration of the limits
below lives in [03 — Execution Engine](./03-execution-engine.md).

### Present

- Value bindings with `let`, reassignment, and block scope.
- Pure value operations on numbers, strings, booleans, arrays, and object maps:
  arithmetic, comparison, boolean logic, indexing, and string concatenation.
- Object map and array literals, including the manifest literal.
- Control flow: `if`/`else`, `while`, `loop`, `for`, `break`, `continue`,
  `return`, and `switch`.
- Closures, including the zero-argument thunks `parallel` consumes and the
  three-argument stages `pipeline` consumes. Closures capture by snapshot when run
  in the worker pool.
- The injected globals: `agent`, `parallel`, `pipeline`, `phase`, `log`,
  `workflow`, `args`, `budget`.

The last expression of the body is the run's return value, surfaced as `result`
in the `RunOutcome` of [03 — Execution Engine](./03-execution-engine.md). Every
value that crosses the script boundary — `args`, an `agent()` return, and the run
result — is a `ScriptValue`: unit, boolean, number, string, array, or map.

### Absent

The sandbox provides no ambient effects. None of the following are reachable from
a script:

- Reading the current time or any wall clock.
- Generating randomness or any non-deterministic value.
- Filesystem access.
- Network access.
- Environment or configuration access outside `args` and `budget`.
- Spawning processes, or any host capability other than the injected primitives.

There is no facility to read the clock or draw a random number; the engine does
not register one. This is not a runtime check the author can defeat. It is the
absence of the capability. The result is that the same script with the same
`args` produces the same sequence of `agent()` calls every time, which is what
makes journal replay sound. See [07 — Journal and Resume](./07-journal-and-resume.md)
for why this determinism guarantee matters and how the step-key chain depends on
it.

### Bounded by construction

Every resource a script can consume is bounded. Operation count, call and
expression nesting depth, string size, and array and map size are capped by the
engine. Agent calls are capped by `MAX_AGENT_CALLS`, and token spend is bounded by
the budget. There are no unbounded resources. The concrete caps are owned by
[03 — Execution Engine](./03-execution-engine.md) and
[06 — Budgets and Limits](./06-budgets-and-limits.md).

## Authoring and determinism rules

An author follows these rules. The tool and command help surface them, and the
gating in [09 — Control Surface and Approval](./09-control-surface-and-approval.md)
rejects a script that breaks the first or fifth rule.

1. The manifest must be the first item and a pure constant literal.
2. Reading the current time or generating randomness is unavailable. Pass such
   inputs through `args`, or derive them from the per-call index or label.
3. `parallel` and `pipeline` take closures (thunks and stages), not already-
   started values, so the engine schedules them.
4. Default to `pipeline` for multi-stage work. Use `parallel` only when a true
   barrier across all units is required.
5. Combine results after a barrier. A mutation inside a concurrent closure is not
   visible to the parent or to siblings, because closures run on cloned scopes.

### Why the index and label substitute for time and randomness

A call that needs a distinct value per unit derives it from the 1-based index the
runner assigns to each `agent()` call, or from the `label` an author sets. Both
are stable across replay. A clock reading or a random draw is not, which would
change the step-key sequence and break replay. The substitution keeps every run
reproducible.

## Annotated example

```rhai
// Manifest first, pure constant literal. Parsed before the body.
const manifest = #{
    name: "fan-out-summary",
    description: "Summarize each input note, then assemble one combined summary.",
    title: "Fan-out summary",
    phases: [
        #{ title: "summarize" },
        #{ title: "assemble" },
    ],
};

// Body begins here. `args` carries the caller's input verbatim: a list of notes.
let notes = args.notes;

// Open the first declared phase. Later agents inherit it.
phase("summarize");

// pipeline: each note flows through one stage independently, no barrier between
// notes. The stage closure receives (previous_result, original_item, index).
// The index is the deterministic substitute for any per-item distinguishing value.
let lines = pipeline(notes, |prev, note, i| {
    agent(
        "Summarize this note in one line:\n" + note,
        #{ label: "summary-" + i }   // label derived from the index, not a clock
    )
});

// Barrier: the body resumes only after every note has a line.
phase("assemble");
log("assembling " + lines.len() + " lines");

// One more agent combines the lines. Its final text is the run's return value.
agent(
    "Combine these lines into a single coherent summary:\n" + lines,
    #{ label: "assemble" }
)
```

The example reads input only from `args`, derives per-unit labels from the index,
uses `pipeline` for the per-note stage and a final `agent()` call for the
barrier-followed combine, and ends with an expression that becomes the return
value. It reads no clock and draws no random value, so it replays identically.

## Assumptions and open questions

**Assumptions**

- An author has the script-facing surface and the manifest fields available
  through the tool and command help, and needs no host internals to write a
  correct script.
- Schema values passed to `agent` are constructed within the admitted value
  operations or carried in through `args`; this page does not define the schema
  representation, which [05 — Agent Runner](./05-agent-runner.md) owns.
- The last expression of the body is always the intended return value; an author
  who wants no value ends the body with a unit expression.

**Decisions**

- _Manifest as a parsed-first pure constant._ **The manifest is a constant
  literal read before the body compiles.** A caller inspects identity, intended
  use, and phases without running code, and the parse cannot trigger any body
  effect.
- _Determinism by absence, not by policy._ **The engine registers no clock and no
  randomness rather than checking for their use at runtime.** A capability that
  does not exist cannot be reached, which makes replay sound by construction
  rather than by enforcement.
- _Closures, not values, for `parallel` and `pipeline`._ **Both primitives take
  closures so the engine controls scheduling and scope cloning.** This is what
  lets the worker pool run units concurrently with isolated scopes.
- _Index and label as the deterministic distinguishers._ **Per-unit distinct
  values come from the 1-based call index or the author-set label.** These are
  stable across replay, unlike a clock reading or a random draw.

**Open questions**

- (None at this stage.)
