# 13 — Subagents (Definitions, Registry, Delegation)

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This page specifies the subagent-development capability: how a `SubagentDefinition` is
authored, discovered, resolved into the `SubagentRegistry`, turned into a tool
allowlist, run with a context mode and an isolation mode, bounded against runaway
recursion, and delegated to directly through the Agent tool.

The Pi agent harness does not provide subagents as a built-in primitive. This
extension supplies them. The subagent subsystem lives in the Rust core (definition
parsing, the registry, name resolution, tool-allowlist computation); the TypeScript
adapter shell runs each subagent through Pi's in-process agent-session primitive over
the JSON-RPC Bridge. See [11 — Architecture](11-architecture.md) for the core/shell
split and [14 — Pi Integration and Packaging](14-pi-integration-and-packaging.md) for
the shell bindings.

One registry serves two surfaces. A workflow `agent()` call (see
[04 — Orchestration Primitives](04-orchestration-primitives.md)) and a direct Agent
tool delegation (see [09 — Control Surface and Approval](09-control-surface-and-approval.md))
both resolve a definition through this same registry and run it through the same
`SubagentRunner` (see [05 — Agent Runner](05-agent-runner.md)).

## Definition format

A `SubagentDefinition` is a reusable persona stored as a single markdown file. The
file has two parts:

- A YAML frontmatter header that carries the typed fields.
- A markdown body that is the subagent system prompt.

A markdown file is a valid definition only if its frontmatter carries both `name` and
`description`. A file missing either field is skipped during discovery and reported by
the doctor action (see [09 — Control Surface and Approval](09-control-surface-and-approval.md)).

```
+-------------------------------------+
| ---                                 |  <- YAML frontmatter (typed fields)
| name: code-reviewer                 |
| description: Reviews a diff ...      |
| tools: [Read, Grep, Bash]           |
| context: fresh                       |
| ...                                 |
| ---                                 |
+-------------------------------------+
| You are a careful code reviewer.    |  <- markdown body = system prompt
| Inspect the supplied diff and ...   |
+-------------------------------------+
```

### Field table

| Field               | Required | Type                                                         | Default             | Meaning                                                                                                                       |
| ------------------- | -------- | ------------------------------------------------------------ | ------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `name`              | yes      | string                                                       | —                   | Resolution key. Case-insensitive on lookup. Must be unique within a scope; cross-scope collisions resolve by precedence.      |
| `description`       | yes      | string                                                       | —                   | Shown to the caller for selection. Enumerated by the registry. Not used for automatic dispatch.                               |
| `tools`             | no       | string[]                                                     | all built-in tools  | Allowlist of built-in tools, and optionally selected extension-provided tools. Omitted means all built-in tools.              |
| `disallowed_tools`  | no       | string[]                                                     | empty               | Tools subtracted from the allowlist after the `tools` union.                                                                  |
| `model`             | no       | string                                                       | host default        | Model the subagent session runs on. Overridable per call.                                                                     |
| `fallback_models`   | no       | string[]                                                     | empty               | Ordered fallbacks the runner tries when the primary model is unavailable.                                                     |
| `thinking`          | no       | `off` \| `minimal` \| `low` \| `medium` \| `high` \| `xhigh` | host default        | Thinking effort level passed to the session.                                                                                  |
| `prompt_mode`       | no       | `replace` \| `append`                                        | `replace`           | `replace` uses the body as the whole system prompt. `append` adds the body after the host base prompt.                        |
| `context`           | no       | `fresh` \| `fork`                                            | `fresh`             | `fresh` starts an empty session. `fork` branches a snapshot of the parent conversation into the child. Maps to `ContextMode`. |
| `skills`            | no       | inherit toggle \| string[]                                   | inherit             | Skills available to the subagent: inherit the parent set, or an explicit list.                                                |
| `extensions`        | no       | inherit toggle \| string[]                                   | inherit             | Extensions available to the subagent: inherit the parent set, or an explicit list.                                            |
| `max_turns`         | no       | integer                                                      | `DEFAULT_MAX_TURNS` | Per-subagent turn cap before turn governance applies.                                                                         |
| `isolation`         | no       | `none` \| `worktree` \| `jj_workspace`                       | `none`              | Working-copy isolation. Maps to `IsolationMode`. See [Isolation](#isolation).                                                 |
| `run_in_background` | no       | bool                                                         | `false`             | Whether direct delegation runs the subagent in the background FIFO queue.                                                     |
| `enabled`           | no       | bool                                                         | `true`              | A disabled definition is parsed but excluded from resolution and enumeration.                                                 |
| `display_name`      | no       | string                                                       | `name`              | Human-facing label for progress and telemetry.                                                                                |
| `memory`            | no       | `none` \| `user` \| `project` \| `local`                     | `none`              | Memory scope the subagent may read and write.                                                                                 |

Field names and the entity shape are canonical; see
[01 — Domain Model](01-domain-model.md) and `canonical-types.schema.json`. The
`SubagentDefinition` carries:
`{ name, description, tools?, disallowed_tools?, model?, fallback_models?, thinking?,
prompt_mode, context, skills?, extensions?, max_turns?, isolation, run_in_background,
enabled, display_name?, memory }`.

### Annotated example

```markdown
---
name: code-reviewer
description: Reviews a unit diff for correctness and naming, returns findings.
tools: [Read, Grep, Bash] # built-in allowlist; all others excluded
disallowed_tools: [Bash] # subtracted after the union -> Read, Grep remain
model: reasoning-primary
fallback_models: [reasoning-secondary]
thinking: medium
prompt_mode: replace # body is the whole system prompt
context: fork # branch a snapshot of the parent conversation
skills: inherit # use the parent's skill set
extensions: [lint-tools] # only this extension is visible
max_turns: 12 # turn cap before governance
isolation: worktree # run in a git worktree sibling working copy
run_in_background: false # foreground delegation
enabled: true
display_name: Code Reviewer
memory: project # may read and write project memory
---

You are a careful code reviewer. Inspect the supplied diff. Report correctness
defects first, then naming and clarity. Do not modify files. Return a structured
list of findings, each with a file path, a line span, and a severity.
```

The resolved allowlist for this example is `{ Read, Grep }`: the `tools` union is
`{ Read, Grep, Bash }`, `disallowed_tools` removes `Bash`, the orchestration tools
are never present, and `lint-tools` contributes any selected extension tools.

## Discovery and precedence

Definitions are gathered from three sources, in increasing precedence:

1. **Built-in** — definitions shipped with the extension (`SubagentScope::Builtin`).
2. **User** — markdown files under the user's Pi agents directory (`SubagentScope::User`).
3. **Project** — markdown files under the project's Pi agents directory (`SubagentScope::Project`).

On a `name` collision the highest-precedence scope wins:

```
PROJECT  >  USER  >  BUILT-IN
```

The full set is re-scanned on each invocation, so edits to a definition file take
effect on the next call without a host restart (hot reload). A file that fails the
`name` + `description` validity check is skipped and surfaces in the doctor action.

```
scan builtin dir ---+
scan user dir    ---+--> parse each .md --> validate (name & description?)
scan project dir ---+         |                     |
                              | invalid -> skip + record diagnostic
                              v
                    collect valid definitions
                              |
                              v
          resolve by name (case-insensitive), keep highest precedence
                              |
                              v
                       SubagentRegistry
```

## The SubagentRegistry

The `SubagentRegistry` is the resolved map from name to `SubagentRegistryEntry`.

- An entry is `{ definition: SubagentDefinition, scope: SubagentScope, source_path }`.
- Lookup is by `name`, case-insensitive. The caller names the definition; there is no
  automatic description-matching dispatcher. `description` exists for human selection
  only.
- Enumeration exposes `name` + `description` per resolved entry, so a caller (or the
  list action of the Agent tool) can present the available subagents.
- Disabled definitions (`enabled: false`) are excluded from both resolution and
  enumeration.

| Operation | Input                         | Output                                              |
| --------- | ----------------------------- | --------------------------------------------------- |
| resolve   | `name` (case-insensitive)     | `SubagentRegistryEntry` or not-found                |
| enumerate | —                             | list of `{ name, description }` for enabled entries |
| rebuild   | scan of the three source dirs | fresh registry (per invocation)                     |

Both surfaces resolve through this one registry. A workflow `agent(prompt, options)`
resolves `options.definition`; an Agent tool call resolves the `definition` named in
its single/parallel/chain payload. With no definition named, the workflow surface uses
a built-in default workflow-subagent (see
[04 — Orchestration Primitives](04-orchestration-primitives.md)).

## Tool-allowlist resolution

The allowlist is computed once, when the registry entry is resolved, and passed to the
session at construction. It is not recomputed mid-run.

```
allowed = (built-in tools named by `tools`, or ALL built-in tools if `tools` omitted)
          UNION  (selected extension-provided tools)
          MINUS  disallowed_tools
          MINUS  the orchestration tools (RunWorkflow and the Agent tool)
```

Consequences:

- A subagent never receives the orchestration tools by default, so it cannot
  recursively orchestrate workflows or spawn further subagents unless explicitly
  permitted (see [Recursion bound](#recursion-bound)).
- `disallowed_tools` always wins over `tools`: subtraction is applied after the union.
- The resolved set travels with the request as `resolved_tools` on the
  `SubagentRequest` (see [01 — Domain Model](01-domain-model.md) and
  [05 — Agent Runner](05-agent-runner.md)), alongside `context_mode`.

## Context modes

`ContextMode` controls what conversation history the child session starts with.

| `context`         | `ContextMode` | Behavior                                                                                                                                                  |
| ----------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fresh` (default) | `Fresh`       | The child starts with an empty in-memory session. Only the task prompt and the system directive are present.                                              |
| `fork`            | `Fork`        | A snapshot of the parent conversation is branched into the child. The child reads the parent's prior turns; its own turns do not flow back to the parent. |

`Fresh` is the default and the strongest isolation: the subagent sees only what the
caller passes it. `Fork` suits a subagent that must continue reasoning from the
parent's accumulated context. The selected mode is carried on the `SubagentRequest` as
`context_mode`.

## Isolation

`IsolationMode` controls the subagent working copy. The shell's `WorkspaceIsolator`
adapter (see [08 — Host Port](08-host-port.md)) realizes it.

| `isolation`      | `IsolationMode`          | Working copy                                             |
| ---------------- | ------------------------ | -------------------------------------------------------- |
| `none` (default) | `None`                   | The subagent runs in the parent working directory.       |
| `worktree`       | `Workspace(GitWorktree)` | A git worktree created as a sibling directory.           |
| `jj_workspace`   | `Workspace(JjWorkspace)` | A jj (Jujutsu) workspace created as a sibling directory. |

When a definition requests a workspace, the `WorkspaceIsolator` creates an isolated
working copy as a sibling directory and points the subagent's working directory there.
The `IsolationBackend` (`GitWorktree` | `JjWorkspace`) is auto-detected from the
repository type. Changes are preserved on success; an untouched working copy is cleaned
up.

```
parent repo  --detect backend-->  IsolationBackend
                                       |
              none                     | worktree / jj_workspace
               |                       v
   run in parent dir        create sibling working copy
                                       |
                              run subagent there
                                       |
                    +------------------+------------------+
                    | touched -> preserve                 |
                    | untouched -> clean up               |
                    +-------------------------------------+
```

## Recursion bound

A subagent does not receive the orchestration tools by default, so the common case
cannot recurse at all. A subagent may itself delegate only if explicitly permitted to
hold the Agent tool. When delegation is permitted, two guards bound nesting:

- A depth guard, `DEFAULT_SUBAGENT_DEPTH` (default 2; values on
  [12 — Development](12-development.md)), caps direct subagent delegation depth.
- An ancestry-cycle check rejects a delegation whose target already appears in the
  caller's ancestry chain, so a definition cannot invoke itself transitively.

This recursion bound is distinct from the workflow's single-level `workflow()` nesting
(see [04 — Orchestration Primitives](04-orchestration-primitives.md)); the two limits
are independent.

## Direct delegation (the Agent tool)

The Agent tool lets the main Pi agent delegate to a named subagent directly. The full
tool contract, the gating, and the approval flow live in
[09 — Control Surface and Approval](09-control-surface-and-approval.md); the runner
that executes each delegation lives in [05 — Agent Runner](05-agent-runner.md). The
modes are:

| Mode     | Payload                                                                 | Behavior                                                                                                                    |
| -------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| single   | `{ definition, task }`                                                  | Resolve the definition, run one subagent on the task.                                                                       |
| parallel | `{ tasks: [ { definition, task, count? } ], concurrency?, isolation? }` | Run several subagents at once. `count` fans a task out; `concurrency` caps active subagents; `isolation` overrides per run. |
| chain    | ordered list of steps                                                   | Run steps in order; each step's output feeds the next.                                                                      |

Direct background subagents (`run_in_background: true`) are bounded by
`MAX_BACKGROUND_SUBAGENTS` via a FIFO queue with drain-on-complete; foreground
subagents bypass the queue. The workflow surface instead uses the workflow
`ConcurrencyLimiter` (see [05 — Agent Runner](05-agent-runner.md)).

### CRUD and diagnostics

The Agent tool also manages definitions:

| Action | Scope               | Effect                                                                                                                                          |
| ------ | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| create | `user` \| `project` | Write a new definition file into the chosen scope directory.                                                                                    |
| update | `user` \| `project` | Replace fields or body of an existing definition.                                                                                               |
| delete | `user` \| `project` | Remove a definition file. Silent by default; with `warn_dangling`, reports saved workflows that reference the name without blocking the delete. |
| get    | resolved            | Return one resolved entry (`name` + `description` + fields).                                                                                    |
| list   | resolved            | Enumerate resolved entries (`name` + `description`).                                                                                            |
| doctor | read-only           | Report invalid files, name collisions, and unresolved references.                                                                               |

CRUD targets the user or project scope directory; built-in definitions are read-only.
After any create, update, or delete, the next invocation re-scans and picks up the
change.

## Relationships

Both delegation surfaces flow through one registry and one runner:

```
workflow agent(prompt, options)            Agent tool (single/parallel/chain)
        |  resolve options.definition              |  resolve payload.definition
        +------------------+-----------------------+
                           v
                    SubagentRegistry  (name -> SubagentRegistryEntry)
                           v
                    resolve tool allowlist + context_mode + isolation
                           v
                    SubagentRunner -> SubagentSpawner (shell -> in-process session)
```

The shared path keeps allowlist, context, and isolation semantics identical no matter
which surface initiated the call. See [05 — Agent Runner](05-agent-runner.md) for the
runner and the spawner port, and
[10 — Observability](10-observability.md) for the subagent lifecycle events emitted
along the way.

## Assumptions and open questions

**Assumptions**

- Every author writes definitions as markdown files with YAML frontmatter; no
  alternative definition encoding exists.
- The user and project Pi agents directories are readable on each invocation, so a
  per-call re-scan is affordable.
- The `IsolationBackend` is reliably auto-detected from the repository type, and a
  repository that is neither git nor jj uses `IsolationMode::None`.

**Decisions**

- _Resolution by name._ **Lookup is by case-insensitive name, never by description.**
  A named lookup is deterministic and replay-safe; a description-matching dispatcher
  would couple resolution to model behavior and break journal determinism.
- _Allowlist excludes orchestration tools._ **Subagents do not receive RunWorkflow or
  the Agent tool by default.** This prevents accidental recursive orchestration and
  makes the recursion bound the single explicit opt-in path.
- _Precedence project over user over built-in._ **The nearest scope wins on a name
  collision.** Project intent overrides user defaults, which override shipped
  defaults, matching the layered-settings model of the host.
- _Allowlist computed once._ **The allowlist is resolved at session construction and
  not recomputed mid-run.** A fixed allowlist keeps the step key stable and the run
  reproducible.
- _Two concurrency budgets._ **Direct background delegation (`MAX_BACKGROUND_SUBAGENTS`)
  and workflow fan-out (the `ConcurrencyLimiter`, `DEFAULT_CONCURRENCY`) are bounded
  independently, never from one shared pool.** Heavy direct delegation cannot stall a
  workflow run, and a workflow's fan-out cannot consume the direct-delegation budget.
  See [05 — Agent Runner](05-agent-runner.md).
- _Dangling references cleaned silently._ **Deleting a definition does not check for
  references by default; `warn_dangling` reports saved workflows whose `definition`
  field names it but still completes the delete.** A delete is never blocked by a
  reference. See [09 — Control Surface and Approval](09-control-surface-and-approval.md).

**Open questions**

- Whether `skills` and `extensions` inherit toggles need a third mode (explicit
  exclusion) beyond inherit and explicit list.
- Whether the doctor action should fail a workflow run on an unresolved `definition`
  reference, or only warn and fall back to the built-in default workflow-subagent.
- Whether `memory: local` requires an isolation mode other than `None` to avoid two
  concurrent subagents writing the same local memory.
