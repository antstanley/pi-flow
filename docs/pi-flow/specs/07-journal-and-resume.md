# 07 — Journal and Resume

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page owns the deterministic-replay machinery: the on-disk journal, the
content-addressed `StepKey` and how it chains, the divergence rule that decides
which prefix replays and where live execution resumes, the `RunRecord` snapshot,
the run directory layout, and the resume trigger.

It depends on names defined in the [domain model](./01-domain-model.md) and on
behaviour described elsewhere:

- The `agent()` lookup that consults the journal is specified in the
  [agent runner](./05-agent-runner.md).
- Resume is initiated from the control surface; the I/O contract and the
  "cannot resume an in-flight run" gate live in
  [control surface and approval](./09-control-surface-and-approval.md).
- The session and run directory roots, `RunId` minting, persisted-script and
  transcript locations are provided by `SessionStore` in the
  [Host Port](./08-host-port.md).

Determinism is the precondition for everything here. Scripts cannot read the
wall clock or generate randomness (see the
[script contract](./02-script-contract.md) and
[execution engine](./03-execution-engine.md)), so the same script with the same
`args` produces the same sequence of `agent()` calls and therefore the same
sequence of `StepKey` values on every run. Replay is sound only because that
sequence is reproducible.

## What replay is for

A `WorkflowRun` can fail, be cancelled, or be edited and re-run. Re-executing
every subagent from scratch wastes tokens and time. Replay lets an unchanged
prefix of the run reuse cached subagent results recorded in the journal, then
hand off to live execution at the first call that differs. A re-run that changes
only a late stage replays everything before it instantly and spawns only the
changed call and what follows.

Two artifacts make this work:

- The `RunJournal`: an append-only record of every agent attempt that was
  started and every one that completed, keyed by `StepKey`.
- Determinism: the guarantee that recomputing keys on a re-run yields the same
  keys for any unchanged prefix.

## The journal format

A `RunJournal` is an append-only JSONL file. Each line is one `JournalEntry`,
serialized as a single JSON object. The file is never rewritten in place; the
runner only appends.

`JournalEntry` is one of two variants, discriminated by a `RunJournalEntryKind`
(`Started` or `Completed`):

| Variant     | Fields                               | Written when                                                 |
| ----------- | ------------------------------------ | ------------------------------------------------------------ |
| `Started`   | `key: StepKey`, `agent_id`           | Immediately before an `agent()` call spawns a live subagent. |
| `Completed` | `key: StepKey`, `agent_id`, `result` | When that subagent attempt yields an `AgentResult`.          |

`agent_id` is the identifier the host assigns to the spawned subagent; it links
the journal line to the subagent transcript under the run directory. `result`
holds the `AgentResult` for the completed attempt (see its shape in the
[domain model](./01-domain-model.md)).

Properties the format guarantees:

- **Append-only.** A crash mid-run leaves a prefix of valid lines plus, at most,
  one partially written trailing line. Loading tolerates a truncated final line
  by discarding it.
- **One `Started` then one `Completed` per realized step.** A `Started` with no
  matching `Completed` marks an attempt that began but did not finish (the run
  stopped, was cancelled, or crashed). These are kept as a record of prior
  started attempts and do not count as cached results.
- **Stable across reads.** The file is the single source of completed results on
  resume; nothing else needs to be parsed to rebuild replay state.

A line is illustrative, not a wire schema (the machine-readable shape lives in
the [sidecar](./canonical-types.schema.json)):

```
{"kind":"Started","key":"v1:9f2c...","agent_id":"a-3"}
{"kind":"Completed","key":"v1:9f2c...","agent_id":"a-3","result":{...}}
```

Here `kind` is the `RunJournalEntryKind` discriminant and `key` is a `StepKey` in
its serialized `v<version>:<digest>` form (see below).

## compute_step_key: the chained content key

A `StepKey` is a content-addressed key for one `agent()` call. It is derived,
never assigned. `compute_step_key` produces it from a SHA-256 hash over three
inputs, hashed in this exact order:

1. the **previous** `StepKey` (the key of the immediately preceding `agent()`
   call in the run, or an empty seed for the first call),
2. the call's `prompt`,
3. a **canonicalized** form of the call's options.

A `StepKey` is the pair `{ version, digest }`: `version` is `STEP_KEY_VERSION` and
`digest` is the lowercase-hex SHA-256 of the three inputs. A change to the
derivation rule bumps `version`, so keys never collide across rules. The journal
serializes a `StepKey` as the string `v<version>:<digest>`; the structured pair is
the canonical form (see the [sidecar](./canonical-types.schema.json)).

```
previous_key ─┐
prompt ───────┼─► SHA-256 ─► digest ;  StepKey = { version: STEP_KEY_VERSION, digest }
canon(options)┘
```

### Why the previous key is folded in (chaining)

Because input (1) is the previous key, each `StepKey` encodes the entire prefix
of prior `agent()` calls, not only the current call. Two runs share a key at
position _n_ only if they agreed on every call from position 1 through _n_. The
runner threads a single running "previous key" value: it starts at the empty
seed, and after each `agent()` call it is set to that call's computed key. The
first call hashes the empty seed; the second hashes the first call's key; and so
on.

This chaining is what makes the divergence rule below well defined: a change at
any position perturbs that position's key and, through the chain, every key
after it.

### Option canonicalization (the whitelist)

`compute_step_key` does not hash the options object verbatim. It first reduces
options to a canonical form that keeps **only** the fields that affect the
subagent outcome:

| Option field       | In the key? | Reason                                                                                         |
| ------------------ | ----------- | ---------------------------------------------------------------------------------------------- |
| `schema`           | yes         | Changes the required structured return; changes the outcome.                                   |
| `model`            | yes         | A different model can produce a different result.                                              |
| `isolation`        | yes         | `IsolationMode` changes the working context of the subagent.                                   |
| `definition`       | yes         | Names a `SubagentDefinition`; selects its model, tool allowlist, system prompt, and isolation. |
| `context`          | yes         | `ContextMode` (fresh or fork) changes what conversation the subagent sees.                     |
| `label`            | no          | Cosmetic; affects progress display only.                                                       |
| `phase`            | no          | Grouping for progress; does not change the subagent outcome.                                   |
| `stall_timeout_ms` | no          | A reliability knob; does not change the intended result.                                       |

`definition` is the option a caller passes; `context` is the resolved `ContextMode`
of the named `SubagentDefinition` (there is no `context` field on `AgentOptions`),
so a change to the definition's context is captured in the key even though only the
definition name is supplied per call.

Canonicalization rules, applied to the whitelisted fields:

- Drop every field not on the whitelist.
- Sort the remaining keys (stable, deterministic order).
- Serialize the result deterministically (no map-iteration-order dependence, no
  incidental whitespace differences).

Because `label`, `phase`, and `stall_timeout_ms` are excluded, renaming a label,
moving a call into a different phase, or tuning a stall timeout does **not**
change a key and therefore does **not** force a re-spawn. Changing the prompt,
the schema, the model, the isolation, the named `definition`, or the context mode
**does** change the key.

## The divergence rule

On resume the journal is loaded into:

- a **completed map**: `StepKey -> AgentResult`, built from `Completed` entries,
- a record of prior **started** attempts (the `Started` entries), used for
  observability and to detect attempts that never finished.

The script then re-runs from the top. The runner maintains one boolean flag for
the run: `diverged`, initially false. For each `agent()` call, in order:

1. Compute the chained `StepKey` for the call (using the threaded previous key).
2. If `diverged` is already true, run the call **live** (spawn). Do not consult
   the completed map.
3. Otherwise look the key up in the completed map.
   - **Hit:** return the cached `AgentResult` immediately. No subagent is
     spawned. A cached progress event is emitted (state `Cached`; see
     [observability](./10-observability.md)). The threaded previous key advances
     to this key.
   - **Miss:** set `diverged = true`. Run this call **live**, and every
     subsequent call in the run also runs live.

The rule in one sentence: the **longest contiguous prefix** of calls whose keys
are all found in the completed map replays from cache; the **first miss** marks
divergence; from that point on every call runs live, including a call whose key
would have matched.

### Why "everything after the first miss runs live" — even later hits

Once one call diverges, the prefix that feeds the chain has changed, so later
keys are computed against a new history and can no longer be trusted to denote
the same intended step as the cached entry of the same key. Treating the run as
diverged from the first miss onward keeps replay sound: a cached result is only
ever reused when the entire preceding history matched. A stray later key that
coincidentally collides with a cached key is not honoured.

### ASCII timeline of replay

A run with five `agent()` calls. The first re-run completed calls 1–3 then
stopped; the script body is then edited so that call 3 changes. On resume:

```
call:        1        2        3        4        5
journal:  Completed Completed Completed   —        —
key now:    k1       k2      k3'(new)    k4'      k5'
                                │
                                ▼
lookup:    HIT      HIT      MISS ──────────────────────►  (diverged = true)
action:   cached   cached    LIVE      LIVE      LIVE
                              │
                    divergence point: k3 changed, so k4/k5
                    are recomputed against k3' and run live
                    even though calls 4 and 5 were never cached.

elapsed prefix (calls 1–2): replayed instantly, zero spawns.
live tail (calls 3–5):      spawned, journaled afresh, appended.
```

If instead nothing changed, all five keys hit, the run replays end to end with
no spawns, and the run is already complete. If the edit had touched only call 5,
calls 1–4 would replay from cache and only call 5 would run live.

## The RunRecord snapshot

When a run finishes (reaches `Completed`, `Failed`, or `Cancelled`), the driver
writes a `RunRecord` snapshot to `record.json` in the run directory. It captures
the whole run for later inspection and for the control surface to summarize.

| Field               | Meaning                                               |
| ------------------- | ----------------------------------------------------- |
| `run_id`            | The `RunId` for this run (also the resume token).     |
| `created_at`        | Host-stamped creation time (see note below).          |
| `status`            | One of `Running`, `Completed`, `Failed`, `Cancelled`. |
| `manifest_name`     | The manifest `name`.                                  |
| `title`             | Optional manifest title.                              |
| `description`       | The manifest description.                             |
| `source`            | The script source that was run.                       |
| `args`              | The caller-supplied input, verbatim.                  |
| `result`            | The run's return value, when present.                 |
| `error`             | The run's error, when present.                        |
| `agent_count`       | Number of `agent()` calls realized in the run.        |
| `total_tokens`      | Output tokens attributed to the run.                  |
| `total_tool_calls`  | Total subagent tool calls.                            |
| `duration_ms`       | Wall-clock duration of the run.                       |
| `logs`              | Buffered `log()` lines (bounded by `LOG_BUFFER_CAP`). |
| `phases`            | The resolved phase list.                              |
| `progress_snapshot` | The final progress state used to redraw the live UI.  |

`created_at` is stamped by the host `Clock` (see the [Host Port](./08-host-port.md)),
outside the sandbox. Scripts never observe it; it lives only in the record.
A `RunRecord` is a snapshot, not an append-only log: the journal is the
authoritative replay input, and the record is the human- and tool-facing summary
written once at the end.

## On-disk layout

Each run owns a directory under a host-provided session directory (its root
comes from `SessionStore`). The layout, relative to `<session>`:

```
<session>/
  workflows/
    runs/
      <run_id>/
        journal.jsonl          append-only RunJournal (one JournalEntry per line)
        record.json            RunRecord snapshot, written when the run finishes
        <subagent transcripts> per-agent transcripts, linked by agent_id
    scripts/
      <slug>-<run_id>.rhai     the resolved script, persisted on every invocation
```

Rules:

- The `RunJournal` is at `<session>/workflows/runs/<run_id>/journal.jsonl`.
- The `RunRecord` is at `<session>/workflows/runs/<run_id>/record.json`.
- The resolved script is persisted at
  `<session>/workflows/scripts/<slug>-<run_id>.rhai` on **every** invocation, and
  its path is returned to the caller so the script can be edited and re-run. The
  control surface returns this as `script_path` (see
  [control surface and approval](./09-control-surface-and-approval.md)).
- Subagent transcripts live under the run directory and are linked to journal
  lines by `agent_id`.
- Directories are created with mode `RUN_DIR_MODE`; files are written with mode
  `RUN_FILE_MODE`. Concrete values are in the
  [development page](./12-development.md).

Because resume reuses the same `RunId`, it reopens the same `<run_id>` directory
and appends to the same `journal.jsonl`. The completed prefix is already on disk;
the live tail is appended after it.

## Resume

Resume re-executes a prior run, replaying its unchanged prefix from the journal
and running the rest live.

- **Trigger.** A caller resumes by re-invoking the control surface with the prior
  `RunId` as `resume_run_id`. The `RunId` is the only token needed; it _is_ the
  resume token. See the I/O contract in
  [control surface and approval](./09-control-surface-and-approval.md).
- **RunId reuse.** Resume reuses the supplied `RunId` rather than minting a new
  one, so the same run directory is reopened and the same journal is extended.
- **Same-session only.** Resume is valid only within the session that owns the
  run directory. A `RunId` from another session is not resumable; its directory
  is not reachable through this session's `SessionStore` root.
- **No resuming an in-flight run.** A run still in status `Running` cannot be
  resumed. It must be stopped first. Attempting to resume an in-flight run is a
  distinct gating failure on the control surface.
- **Determinism is the contract.** Resume assumes the same script and the same
  `args` reproduce the same key sequence. Editing the script or changing `args`
  is allowed and expected; the divergence rule then decides which prefix still
  replays. Nothing about resume depends on a clock or randomness, because the
  sandbox provides neither.

### Resume sequence

```
caller ──RunWorkflow{ resume_run_id }──► control surface
                                            │ gate: run must not be Running
                                            ▼
                                    reopen <run_id> dir (SessionStore)
                                            │
                                            ▼
                                    load journal.jsonl
                                       ├─ completed map: StepKey -> AgentResult
                                       └─ prior Started entries
                                            │
                                            ▼
                                    re-run script from top
                                       per agent(): chained StepKey
                                         hit while not diverged -> cached
                                         first miss             -> diverged = true
                                         already diverged       -> live spawn (append)
                                            │
                                            ▼
                                    finish -> rewrite RunRecord snapshot
```

## Assumptions and open questions

**Assumptions**

- The host-provided `<session>` root is stable for the life of a session, so the
  same `RunId` resolves to the same run directory across a stop-and-resume.
- The filesystem honours the requested `RUN_DIR_MODE` and `RUN_FILE_MODE`; the
  extension requests these modes and does not verify them post-hoc.
- A completed subagent attempt has exactly one `Completed` journal line, so the
  completed map has at most one `AgentResult` per `StepKey`.
- SHA-256 over the three ordered inputs is collision-free for practical purposes,
  so distinct call histories produce distinct keys.
- The slug used in the persisted-script filename is derived from the manifest
  name and is filesystem-safe; collisions are disambiguated by the appended
  `RunId`.

**Decisions**

- _Chained keys, not per-call keys._ **Each `StepKey` folds in the previous key.**
  A key denotes a call together with its entire preceding history, which is what
  lets the divergence rule reuse a cached result only when the whole prefix
  matched.
- _Whitelist canonicalization._ **Only `schema`, `model`, `isolation`,
  `definition`, and `context` enter the key.** `label`, `phase`, and
  `stall_timeout_ms` are excluded so cosmetic and reliability edits do not
  invalidate the cache, while any change that can alter the subagent outcome does.
- _Stop at the first miss._ **The run is diverged from the first uncached key
  onward.** A later coincidental key match is not honoured, which keeps a cached
  result reusable only behind a fully matching prefix.
- _Append-only journal, snapshot record._ **The journal is the authoritative
  replay input; the `RunRecord` is a write-once summary.** Replay never parses the
  record, and the record never has to be append-safe.
- _RunId is the resume token._ **Resume reuses the supplied `RunId` and its
  directory.** No separate token is minted, so a caller needs to hold only one
  identifier to resume.

**Open questions**

- (None at this stage.)
