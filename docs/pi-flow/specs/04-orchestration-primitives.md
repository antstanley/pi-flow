# 04 — Orchestration Primitives

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page gives the precise, implementable semantics of every primitive a workflow
script can call: `agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`, and
the `args` and `budget` globals. It owns the script-visible behaviour: return
values, error-to-unit and unit short-circuit rules, the state-isolation rule for
concurrent closures, and the host accumulator-handle escape hatch.

It does not own runtime mechanics. The bounded worker pool, cloned engines, and
cancellation live in [03 — Execution Engine](./03-execution-engine.md). The
subagent spawn lifecycle, structured return, stall and respawn handling, and the
`AgentResult` shape live in [05 — Agent Runner](./05-agent-runner.md). The budget
accounting rules and the two guards live in [06 — Budgets and Limits](./06-budgets-and-limits.md).
Reference resolution for `workflow` lives in [09 — Control Surface and Approval](./09-control-surface-and-approval.md).
The `SubagentDefinition` system — its fields, discovery, precedence, the registry,
and tool-allowlist resolution — is owned by [13 — Subagents](./13-subagents.md).
The entity vocabulary these primitives produce and consume is owned by
[01 — Domain Model](./01-domain-model.md), and the authoring rules an author reads
are owned by [02 — Script Contract](./02-script-contract.md).

A note on terms used throughout. **Unit** is the language's no-value value; it is
what a skipped, errored, or over-budget unit of work yields. A **thunk** is a
zero-argument closure. A **stage** is a three-argument closure. A **barrier** is a
point where the script waits for every outstanding unit of work to settle before
proceeding.

## Surface summary

| Name       | Signature                                       | Returns                                                           | Barrier                   |
| ---------- | ----------------------------------------------- | ----------------------------------------------------------------- | ------------------------- |
| `agent`    | `agent(prompt, options) -> result`              | subagent final text, or schema-validated value; unit when skipped | n/a (one call)            |
| `parallel` | `parallel(thunks) -> array`                     | one positional slot per thunk                                     | yes, over all thunks      |
| `pipeline` | `pipeline(items, stage1, stage2, ...) -> array` | one positional slot per item                                      | only the final collection |
| `phase`    | `phase(title)`                                  | unit                                                              | no                        |
| `log`      | `log(message)`                                  | unit                                                              | no                        |
| `workflow` | `workflow(reference, args) -> value`            | the child run's return value                                      | n/a (inline child)        |
| `args`     | value                                           | the caller's input, verbatim                                      | n/a                       |
| `budget`   | handle                                          | `budget.total`, `budget.spent()`, `budget.remaining()`            | n/a                       |

Every primitive returns a value or raises a script error; none performs hidden
I/O. The only effects a script can cause flow through these names.

## `agent(prompt, options)`

`agent` spawns one subagent and returns its outcome. This section specifies only
the script-visible contract. The spawn lifecycle, guards, structured-return tool
synthesis, stall and respawn handling, isolation, and the `AgentResult` shape are
specified in [05 — Agent Runner](./05-agent-runner.md).

### Arguments

`prompt` is the instruction text passed to the subagent. `options` is an object
map populating the `AgentOptions` entity: `label`, `phase`, `model`, `schema`,
`definition`, `isolation`, `stall_timeout_ms`. All fields are optional; an empty
`#{}` is valid. Field defaults are resolved by the runner (see
[05](./05-agent-runner.md)); `label` defaults to a trimmed prompt preview and
`phase` defaults to the current phase opened by `phase(title)`.

### The `definition` option

`options.definition` names a `SubagentDefinition` the call adopts. Naming a
definition makes the call inherit that subagent's model, tool allowlist, system
prompt, context mode (`Fresh` or `Fork`), and isolation. Resolution is by name
through the `SubagentRegistry`, whose format, discovery, precedence, and allowlist
computation are owned by [13 — Subagents](./13-subagents.md).

Per-call options override the adopted definition. `model`, `schema`, `isolation`,
and `stall_timeout_ms` set on the call take precedence over the corresponding
fields of the named definition; `label` and `phase` remain call-local and do not
come from a definition.

| `options.definition`     | Effect                                                                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| Set to a registered name | The call adopts that definition's model, tool allowlist, system prompt, context mode, and isolation, then applies per-call overrides. |
| Omitted                  | The built-in default workflow-subagent is used.                                                                                       |
| Set to an unknown name   | The runner raises a resolution error; see [05 — Agent Runner](./05-agent-runner.md).                                                  |

With no `definition` named, the call uses a built-in default workflow-subagent: a
fresh-context subagent with the default model and the default tool allowlist. The
runner computes the resolved tool set and the final per-call settings; this page
specifies only what naming a definition means to the script author.

A subagent spawned by a workflow never receives the orchestration tools. The
resolved allowlist excludes `RunWorkflow` and the Agent tool, so a workflow
subagent cannot recursively orchestrate. The allowlist-minus-orchestration rule is
specified in [13 — Subagents](./13-subagents.md), and the spawn that applies it is
specified in [05 — Agent Runner](./05-agent-runner.md).

### Return value

The return value depends on whether `options.schema` is set.

| Condition               | Return value                                     |
| ----------------------- | ------------------------------------------------ |
| No `schema` in options  | The subagent's final text as a string, verbatim. |
| `schema` set in options | A structured value validated against the schema. |
| The agent is skipped    | Unit.                                            |

Without a schema, the call returns the subagent's final text directly; the string
is the return value with no wrapping. With a schema, the subagent is required to
produce a structured value validated against that schema, and the validated value
is what the call returns. The script never sees the raw transcript or the
intermediate tool calls; it sees the single returned value.

A **skipped** agent yields unit. A skip is a deliberate no-spawn outcome (for
example, a guard determines the call must not launch); it is distinct from an
error. The script can test for unit to branch on a skip.

### Errors

An error inside the agent call propagates as a script error. A propagated error
unwinds the current closure or the top-level script unless it is caught by a
surrounding `parallel` or `pipeline` slot, which convert it to unit (see below).
A bare `agent()` call at the top level whose error is not inside a `parallel` or
`pipeline` slot aborts the run, and the Run Driver returns a `RunOutcome` carrying
the error and no result.

```
agent(prompt, options)
   |
   +-- no schema  -> subagent final text (string)
   +-- schema set -> schema-validated structured value
   +-- skipped    -> unit
   +-- error      -> script error (propagates, unless in a parallel/pipeline slot)
```

### Worked snippet

```rhai
// Plain text return: the subagent's final text becomes `summary`.
let summary = agent("Summarize the attached note in one line:\n" + args.note, #{
    label: "summary",
    phase: "summarize",
});

// Structured return: the validated value matching `schema` becomes `verdict`.
let verdict = agent("Classify the sentiment of:\n" + args.note, #{
    label: "classify",
    schema: args.sentiment_schema,   // a schema value carried in through args
});
// verdict is the structured value, not text.

// Adopt a named SubagentDefinition; the call inherits its model, tool allowlist,
// system prompt, context mode, and isolation. The per-call `model` overrides the
// definition's model for this one call.
let review = agent("Review this change:\n" + args.diff, #{
    label: "review",
    definition: "code-reviewer",
    model: args.fast_model,          // per-call override of the definition's model
});
```

## `parallel(thunks)`

`parallel` is a **barrier**. It runs an array of zero-argument closures
concurrently and waits for all of them to settle before returning. The result is
positional: slot `i` of the returned array holds the outcome of `thunks[i]`.

### Execution

Each thunk is submitted to the bounded worker pool. Workers evaluate thunks on
their own cloned engines and cloned scopes, and a permit pool caps how many run at
once; this is the mechanism specified in [03 — Execution Engine](./03-execution-engine.md).
`parallel` returns only after every thunk has settled, whether it produced a
value, errored, or was dropped on the budget. This is the barrier.

### Slot outcomes

| Thunk outcome         | Slot value | Recorded as                |
| --------------------- | ---------- | -------------------------- |
| Returns a value       | that value | (nothing; a normal result) |
| Raises an error       | unit       | a failure                  |
| Hits the budget limit | unit       | a dropped slot             |

An errored thunk yields unit in its slot and is recorded as a failure. It does
**not** abort the whole call; the other thunks still run and the barrier still
collects every slot. A thunk that hits the budget limit (its `agent()` call raised
`BudgetExceeded`, see [06](./06-budgets-and-limits.md)) yields unit and is counted
as a dropped slot, distinct from a failure. Both errored and dropped slots are
unit-valued in the returned array; the distinction is in what the run records
(`failures` and the dropped-slot count in the `RunOutcome`).

Because both error and over-budget collapse to unit, a caller distinguishes a real
result from a non-result by testing the slot for unit after the barrier.

### Edge cases

- **Empty input.** `parallel([])` returns an empty array immediately. The barrier
  over zero thunks is trivially satisfied; no worker is submitted.
- **Non-closure elements (type error).** Every element of the argument array must
  be a zero-argument closure. An element that is not a closure is a type error that
  raises a script error at the `parallel` call itself; this is an authoring mistake,
  not a per-slot failure, so it is not collapsed to unit. The whole call raises.
- **A thunk that takes arguments.** A thunk is invoked with zero arguments; a
  closure declaring parameters that cannot be satisfied with zero arguments raises
  a script error for that slot, which is recorded as a failure (unit in the slot).

### Worked snippet

```rhai
// Three independent checks run concurrently; the barrier waits for all three.
let checks = parallel([
    || agent("Check the spelling of:\n" + args.text, #{ label: "spelling" }),
    || agent("Check the grammar of:\n" + args.text,  #{ label: "grammar"  }),
    || agent("Check the tone of:\n"    + args.text,  #{ label: "tone"     }),
]);

// After the barrier, combine. Slots that errored or ran out of budget are unit.
let report = [];
for c in checks {
    if c != () {            // skip unit slots (failed or dropped)
        report.push(c);
    }
}
```

## `pipeline(items, stage1, stage2, ...)`

`pipeline` runs each item through every stage closure independently. There is **no
barrier between items**: one item may be in a late stage while another is still in
an early stage. The only barrier is the final collection of all per-item results.

### Item independence

Each item flows through ALL stages on its own. Items do not wait for one another
between stages. The scheduling of stage work across items is bounded by the same
worker pool and permit pool as `parallel` (see [03](./03-execution-engine.md)), but
the dependency structure is per-item, not per-stage: item B's stage 2 does not wait
for item A's stage 2.

```
items: [ a, b, c ]   stages: [ s1, s2, s3 ]

a:  s1 --> s2 --> s3 --\
b:  s1 --> s2 --> s3 ---+--> final collection (the only barrier) --> [ ra, rb, rc ]
c:  s1 --> s2 ---------/     (c short-circuited at s2: rc = unit)

(a, b, c advance independently; no row waits for another between stages)
```

### Stage signature

Each stage closure receives three arguments: `(previous_result, original_item,
index)`.

| Parameter         | Meaning                                                                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `previous_result` | The value returned by the previous stage for this item. For the first stage, this is the item itself.                                            |
| `original_item`   | The original element of `items`, unchanged across all stages for this item.                                                                      |
| `index`           | The 0-based position of the item in `items`. Stable across replay; the deterministic per-item distinguisher in place of a clock or random value. |

The first stage receives the original item as both `previous_result` and
`original_item`. Each later stage receives the prior stage's return value as
`previous_result` while `original_item` and `index` stay fixed for the item.

### Per-item outcomes

| Stage outcome for an item   | Effect on that item                                                                    |
| --------------------------- | -------------------------------------------------------------------------------------- |
| Stage returns a value       | That value flows to the next stage; if it was the last stage, it is the item's result. |
| Stage returns unit          | Short-circuit: later stages are skipped for this item; the item's result is unit.      |
| Stage raises an error       | The item yields unit; recorded as a failure; later stages skipped.                     |
| Stage hits the budget limit | The item yields unit; counted as a dropped slot; later stages skipped.                 |

A stage that returns unit **short-circuits** that item: the remaining stages are
not run for it, and its slot in the final array is unit. This is the deliberate
path for "this item has nothing further to do". A failing or over-budget stage also
yields unit for the item, with the same recording distinction as `parallel`
(failure versus dropped slot). One item short-circuiting or failing never affects
another item; independence is preserved.

### The final collection barrier

`pipeline` returns an array with one slot per input item, in input order. The
return happens only after every item has either completed all stages, short-circuited,
failed, or been dropped. This final collection is the only barrier in `pipeline`.

### Edge cases

- **Empty items.** `pipeline([], s1, s2)` returns an empty array immediately.
- **No stages.** `pipeline(items)` with no stage closures returns the items
  unchanged as the result array; with zero stages there is nothing to run, so each
  item's result is the item itself.
- **Non-closure stage (type error).** Every stage argument must be a three-argument
  closure. A stage argument that is not such a closure raises a script error at the
  `pipeline` call; it is an authoring mistake and is not collapsed to unit.

### Worked snippet

```rhai
// Each document flows through extract -> draft independently. A document with no
// extractable claims short-circuits and never reaches the draft stage.
let drafts = pipeline(
    args.documents,
    |prev, doc, i| {
        // Stage 1: prev == doc here. Index distinguishes items deterministically.
        let claims = agent("List the factual claims in:\n" + doc, #{
            label: "extract-" + i,
            phase: "extract",
        });
        if claims == "" { return (); }   // nothing to draft: short-circuit this item
        claims
    },
    |claims, doc, i| {
        // Stage 2: prev == the value stage 1 returned for this item.
        agent("Draft a fact-check note from these claims:\n" + claims, #{
            label: "draft-" + i,
            phase: "draft",
        })
    },
);

// `drafts` has one slot per document, in input order. Short-circuited or failed
// items are unit.
```

## `parallel` versus `pipeline`

| Property                     | `parallel`                                   | `pipeline`                                              |
| ---------------------------- | -------------------------------------------- | ------------------------------------------------------- |
| Unit of work                 | a thunk                                      | an item through all stages                              |
| Barrier                      | yes, over all thunks                         | only the final collection                               |
| Cross-unit waiting           | all thunks settle before return              | items advance independently                             |
| Short-circuit                | none (a thunk either yields a value or unit) | a stage returning unit skips later stages for that item |
| Closure arity                | zero arguments                               | three arguments `(previous, item, index)`               |
| Default for multi-stage work | no                                           | yes                                                     |

The default for multi-stage work is `pipeline`, because it lets items advance
without an artificial barrier between stages. Reach for `parallel` only when a true
barrier across all units is required, for example when every result must be present
before the next step can start.

## `phase(title)` and `log(message)`

Both are progress emitters. They produce `ProgressEvent`s consumed by the live UI;
the event model is owned by [10 — Observability](./10-observability.md).

`phase(title)` opens or selects a named progress group. After a `phase` call, every
`agent()` call that does not set an explicit `phase` option inherits `title` as its
phase. Calling `phase` again with a different title selects that group for
subsequent calls. `phase` returns unit. Opening a phase emits a `PhaseStarted`
event. A phase declared in the manifest (`PhaseSpec`, see
[02](./02-script-contract.md)) is only a declaration; `phase(title)` is what opens
it at runtime.

`log(message)` emits one progress log line (`LogLine`) and returns unit. Logs are
buffered up to `LOG_BUFFER_CAP` and previews truncate at `PREVIEW_CHARS`; both
constants are owned by [06 — Budgets and Limits](./06-budgets-and-limits.md). `log`
is the only way a script narrates its own progress; it has no other effect.

### Worked snippet

```rhai
phase("plan");                 // later agents without an explicit phase use "plan"
let plan = agent("Draft a plan for:\n" + args.goal, #{ label: "plan" });

phase("execute");              // switch the inherited phase
log("executing " + plan.len() + " characters of plan");
let result = agent("Execute this plan:\n" + plan, #{ label: "execute" });
```

## `workflow(reference, args)`

`workflow` runs another workflow inline as a child, ONE level deep. The child is a
saved or path-referenced workflow; `reference` is resolved by the host registry,
whose resolution precedence is owned by
[09 — Control Surface and Approval](./09-control-surface-and-approval.md). The
second argument is the `args` value passed verbatim to the child, exactly as the
top-level caller's `args` is passed to the parent. The call returns the child run's
single return value.

### Shared resources

A child does not get its own budget or its own counters. It shares the parent's:

| Shared resource     | Effect                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| Concurrency budget  | Child closures draw from the same permit pool; the child cannot exceed the parent's concurrency.             |
| Agent counter       | Child `agent()` calls advance the same run-wide index and count against `MAX_AGENT_CALLS`.                   |
| Cancellation signal | Cancelling the run cancels the child too.                                                                    |
| Token budget        | Child spend counts against the same `budget`; `budget.remaining()` reflects parent and child spend together. |

Because the budget, the agent-call cap, and the concurrency permit pool are shared,
a child cannot escape the parent's bounds. The run's totals (`agent_count`,
`total_tokens`) include the child's work.

### Single-level nesting

Nesting is one level deep. Inside a child, the `workflow` primitive is absent: the
name is not in the child's scope, so a child that references `workflow` fails to
resolve. This is what enforces single-level nesting structurally; there is no
runtime depth counter to defeat. A parent may call `workflow` any number of times,
but no descendant of a child may call it.

```
top-level run
   |
   +-- workflow("child-a", args)   <- allowed (one level deep)
   |        |
   |        +-- workflow(...)       <- FORBIDDEN: `workflow` absent in child scope
   |
   +-- workflow("child-b", args)   <- allowed
```

### Worked snippet

```rhai
// Run a saved sub-workflow inline. Its return value is used directly.
let extracted = workflow("extract-claims", #{ document: args.document });

// Combine the child's result with local work. The child's agent() calls already
// counted against this run's budget and agent cap.
agent("Write a summary from these claims:\n" + extracted, #{ label: "summarize" })
```

## `args` and `budget`

`args` is the caller-supplied input value, passed verbatim. It is the only channel
for external data into a run. A script that needs a time value, a seed, or any
other environment-derived input receives it through `args`; the engine provides no
clock or randomness (see [02](./02-script-contract.md) and [03](./03-execution-engine.md)).
`args` is a plain value; index into it with the language's normal map and array
access.

`budget` is a read-only handle with three members:

| Member               | Result                                                               |
| -------------------- | -------------------------------------------------------------------- |
| `budget.total`       | The turn's token target (a number), or unit when no target is set.   |
| `budget.spent()`     | Output tokens spent this turn across the whole harness.              |
| `budget.remaining()` | Unbounded when `total` is unit; otherwise `max(0, total - spent())`. |

The budget is turn-scoped and shared across the main loop and all workflows; it is
not per-workflow. Its full semantics, the two guards, and the cap and budget error
shapes are owned by [06 — Budgets and Limits](./06-budgets-and-limits.md). A script
reads `budget` to pace itself; it cannot raise the ceiling.

### Worked snippet

```rhai
// Pace fan-out by remaining budget. `remaining()` is unbounded when no total is
// set, so guard with `total` first to avoid an unbounded loop.
let work = args.tasks;
let done = [];
for t in work {
    if budget.total != () && budget.remaining() <= 0 { break; }
    done.push(agent("Handle task:\n" + t, #{ label: "task" }));
}
```

A loop of the form `while budget.remaining() > 0` with no `total` set never
terminates on the budget, because `remaining()` is unbounded when `total` is unit.
Such a loop instead trips the agent-call cap (`AgentCallCapExceeded`); see
[06](./06-budgets-and-limits.md). Guard on `budget.total != ()` before relying on
`remaining()` as a loop bound.

## State isolation and the accumulator escape hatch

This is the single most important rule for correct concurrent scripts.

### The isolation rule

Closures submitted to `parallel` and `pipeline` run on cloned scopes in the bounded
worker pool (see [03 — Execution Engine](./03-execution-engine.md)). Each worker
gets its own cloned engine and a cloned snapshot of the captured variables. As a
consequence:

- A mutation a closure makes to a captured variable is **not** visible to the
  parent scope.
- A mutation a closure makes is **not** visible to sibling closures running on other
  workers.

The mutation happens on the clone and is discarded when the closure settles; only
the closure's return value crosses the barrier back to the parent.

```
parent scope:  let acc = [];
       |
   parallel([ || { acc.push(x) }, || { acc.push(y) } ])
       |
   +---+-------------------+
   |                       |
worker A: clone of acc   worker B: clone of acc
   acc.push(x)             acc.push(y)
   (mutation on clone)     (mutation on clone)
   |                       |
   +-----------------------+
       |
   barrier: clones discarded; only RETURN VALUES collected
       |
parent scope:  acc is STILL []   <- the pushes were not visible here
```

### The canonical pattern: return then combine

Because mutation does not cross the barrier, the correct pattern is to **return**
values from closures and **combine** them in the parent scope AFTER the barrier.

```rhai
// WRONG: mutation inside concurrent closures is invisible to the parent.
let acc = [];
parallel([
    || { acc.push(agent("A", #{})); },   // pushes on a clone, discarded
    || { acc.push(agent("B", #{})); },
]);
// acc is still [] here.

// RIGHT: return from each closure, then combine the positional results.
let results = parallel([
    || agent("A", #{ label: "a" }),
    || agent("B", #{ label: "b" }),
]);
// `results` holds [value_a, value_b] (unit in any slot that failed or was dropped).
let combined = [];
for r in results { if r != () { combined.push(r); } }
```

The same rule applies to `pipeline`: a stage returns the value the next stage (or
the final collection) should see; it does not mutate shared parent state.

### The accumulator-handle escape hatch

For genuine shared accumulation across concurrent closures, the host may expose a
synchronized collector handle as an injected primitive. This handle is the
documented escape hatch, not the default. When present, it is the ONLY safe way for
concurrent closures to write to one shared structure, because the host
synchronizes its mutations across workers. A handle is a host-provided primitive
like the others; it is reached only through injection (see the Host Port boundary
in [05 — Agent Runner](./05-agent-runner.md) and the architecture in
[11 — Architecture](./11-architecture.md)). When no such handle is injected, the
return-then-combine pattern is the only correct approach.

An author reaches for the handle only when results must be merged as they arrive
into a single structure that the parent reads after the barrier; for everything
else, return-then-combine is simpler and equally correct.

## Error-to-unit and short-circuit reference

A single table summarizes how the slot-yielding primitives treat each outcome.

| Outcome                             | `parallel` slot                   | `pipeline` item                                                 |
| ----------------------------------- | --------------------------------- | --------------------------------------------------------------- |
| Closure/stage returns a value       | the value                         | flows to next stage; final value if last stage                  |
| Closure/stage returns unit          | unit (a normal unit value)        | short-circuits the item: later stages skipped, item result unit |
| Closure/stage raises an error       | unit; recorded as a failure       | unit; recorded as a failure; later stages skipped               |
| Closure/stage hits the budget limit | unit; counted as a dropped slot   | unit; counted as a dropped slot; later stages skipped           |
| Argument is not a valid closure     | type error: the whole call raises | type error: the whole call raises                               |

The unifying principle: inside a `parallel` thunk or a `pipeline` stage, a failure
or a budget drop is contained to that slot or item and surfaced as unit, so one
unit of work never aborts the batch. A type error on the arguments themselves is an
authoring mistake and raises the whole call. A bare `agent()` error outside any
slot propagates and aborts the run.

## Assumptions and open questions

**Assumptions**

- The argument to `parallel` is an array whose elements are zero-argument closures,
  and the trailing arguments to `pipeline` are three-argument closures; the engine
  raises a type error otherwise, as specified above.
- A schema value passed to `agent` is a value the runner can validate against; this
  page treats it as opaque and defers its representation to
  [05 — Agent Runner](./05-agent-runner.md).
- A `definition` named in `agent` options is a string that the `SubagentRegistry`
  resolves; this page treats the registry as opaque and defers its format,
  discovery, precedence, and allowlist computation to
  [13 — Subagents](./13-subagents.md).
- The synchronized accumulator handle, when offered, is injected by the host with
  the same no-hidden-I/O discipline as the other primitives; this page specifies
  when an author uses it, not its concrete member set.
- `budget.total` is comparable against unit with the language's equality operator,
  so a script can guard with `budget.total != ()` before treating `remaining()` as
  a bound.

**Decisions**

- _Error-to-unit is per-slot, not per-call._ **A thunk or stage that errors yields
  unit and is recorded, rather than aborting the batch.** This makes fan-out
  resilient: one bad unit of work does not discard the results of its siblings, and
  the caller distinguishes a real result from a non-result by testing for unit.
- _Over-budget is a distinct dropped slot, not a failure._ **A unit of work that
  hits the budget limit yields unit and is counted separately from an error.** The
  run records why a slot is empty so an author can tell a real failure from a budget
  ceiling.
- _Unit short-circuits a `pipeline` item._ **A stage returning unit skips the
  remaining stages for that item.** This gives an author an explicit "nothing
  further to do" signal without an exception, while a real error remains
  distinguishable as a recorded failure.
- _Single-level nesting by absence._ **`workflow` is not in a child's scope, so a
  child cannot nest a further workflow.** Enforcement is structural rather than a
  runtime depth counter, which cannot be defeated from inside a script.
- _Shared accumulation is opt-in._ **Concurrent closures isolate state by default
  and combine after the barrier; shared mutation requires the host accumulator
  handle.** Return-then-combine is correct without any synchronization, and the
  handle is the single documented path for true shared accumulation.
- _A named definition is adopted, with per-call overrides._ **`options.definition`
  resolves a `SubagentDefinition` whose model, tool allowlist, system prompt,
  context mode, and isolation the call inherits; `model`, `schema`, `isolation`, and
  `stall_timeout_ms` on the call override it.** This reuses a vetted subagent
  persona while keeping per-call tuning available; with no definition named, a
  built-in default workflow-subagent is used.
- _Workflow subagents cannot orchestrate._ **The resolved allowlist for a
  workflow-spawned subagent excludes `RunWorkflow` and the Agent tool.** A subagent
  launched by `agent()` cannot recursively orchestrate, which keeps workflow nesting
  to the single level enforced by the absence of `workflow` in a child's scope.

**Open questions**

- (None at this stage.)
