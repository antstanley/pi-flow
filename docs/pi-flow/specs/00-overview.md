# Pi Flow and Subagents — Design Overview

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

This extension to the Pi agent harness delivers two capabilities through one
package. The first is dynamic workflows: a model authors a small orchestration
program at runtime, hands it off, and the harness runs it unattended,
deterministically, and within hard resource bounds. The program fans out subagents
and combines their results into a single return value plus a stream of progress
events. The second is subagent development: defining, registering, and delegating
to named subagent personas directly, without writing a workflow. Both capabilities
share one subagent registry and one runner. This page is the entry point for the
specification. It states the problem, the goals and non-goals, the system shape,
and a map to the detail pages. Read the detail pages for the precise contracts.

The package ships as a TypeScript adapter shell over a Rust core, bridged by a
line-delimited JSON-RPC channel on stdio. Pi loads the shell as a TypeScript
extension; the shell forwards Host Port requests to the Rust core and back. Pi does
not provide subagents or permission gating as built-ins — this extension supplies
both. See [11-architecture.md](11-architecture.md) and
[14-pi-integration-and-packaging.md](14-pi-integration-and-packaging.md).

## Problem

Turn-by-turn orchestration asks the model to decide the next step after every
subagent result. That spends a model turn per step, scales poorly when work fans
out wide, and produces a different trace on every replay because the model is back
in the loop at each decision point. A static graph fixes the shape ahead of time,
which removes the per-step turn cost but cannot express orchestration whose shape
is unknown until the data arrives — for example, "read this directory listing,
then spawn one reviewer per file, then merge only the reviews that flagged a
problem." The branch count, the per-branch prompts, and the merge set all depend
on values produced mid-run. Neither approach gives both data-dependent fan-out and
zero-turn, repeatable execution.

A separate need is reusable delegation. The main Pi agent often wants to hand a
bounded task to a focused persona — a fresh context, a narrowed tool allowlist, a
specific model and system prompt — without authoring a workflow at all, and to do
so as a single call, a parallel fan-out, or an ordered chain. Pi has no native
subagent primitive, so each such delegation is otherwise hand-built and
inconsistent.

Pi Flow moves the orchestration itself into a program the model writes
once and the harness executes without further model turns. The program is written
in a sandboxed scripting language (Rhai, in the Rust core), expresses
data-dependent fan-out with ordinary control flow over the injected primitives, and
runs to completion on its own. Because the sandbox provides no clock and no
randomness, the same script with the same `args` produces the same sequence of
subagent calls every time, which is what makes a run journaled, resumable, and
replayable. The model's job shifts from driving each step to authoring the
step-generating logic once.

Subagent development gives that delegation a first-class form. A `SubagentDefinition`
is a reusable persona stored as a markdown file with YAML frontmatter; the registry
resolves it by name; a workflow's `agent()` call or the direct Agent tool both run
it through one runner. The same definition serves both surfaces. See
[13-subagents.md](13-subagents.md).

## Goals

- **Author-time-unknown orchestration.** A script expresses fan-out, fan-in, and
  multi-stage flow whose exact shape depends on runtime values. The orchestration
  primitives (`agent`, `parallel`, `pipeline`, `phase`, `log`, `workflow`,
  `budget`, `args`) are the only globals; see [02-script-contract.md](02-script-contract.md)
  and [04-orchestration-primitives.md](04-orchestration-primitives.md).
- **First-class subagent development.** A `SubagentDefinition` defines a reusable
  persona — name, description, tool allowlist, model, system prompt, context mode,
  and isolation. Definitions are discovered with built-in, user, and project
  precedence, resolved by name, and run through one runner. The Agent tool delegates
  to them directly in single, parallel, and chain modes and performs CRUD on them.
  See [13-subagents.md](13-subagents.md) and
  [09-control-surface-and-approval.md](09-control-surface-and-approval.md).
- **Bounded unattended execution.** Once handed off, a workflow runs in code,
  consuming zero model turns per step. Every loop, buffer, queue, recursion depth,
  string, and collection has an explicit limit, and a hard token budget plus an
  agent-call cap stop runaway fan-out. Direct subagent delegation is bounded too: a
  depth guard plus a background-concurrency cap and per-subagent turn governance.
  See [03-execution-engine.md](03-execution-engine.md),
  [06-budgets-and-limits.md](06-budgets-and-limits.md), and
  [13-subagents.md](13-subagents.md).
- **Deterministic replay.** Scripts cannot read the wall clock or generate
  randomness; the engine does not provide those facilities. Each run is journaled
  by a content-addressed, chained `StepKey`, so a resumed run replays its unchanged
  prefix instantly and runs the first changed call and everything after it live. The
  journal caches subagent results at the `agent()` boundary, so a replayed prefix
  returns cached results regardless of execution substrate. See
  [07-journal-and-resume.md](07-journal-and-resume.md).
- **Host-agnostic via ports.** The Rust core owns the language, engine, primitives,
  driver, budgets, journal, control surface, observability model, the subagent
  subsystem, and the gating logic. It reaches the host only through the Host Port
  traits, emitted over the JSON-RPC Bridge; the TypeScript shell implements the
  adapters against Pi's SDK. See [08-host-port.md](08-host-port.md) and
  [11-architecture.md](11-architecture.md).

## Non-goals

- **Owning the model loop or session state.** The core does not run the model and
  tool loop itself or hold session state. It calls the host `SubagentSpawner`,
  which the shell implements over Pi's in-process agent-session primitive, and reads
  session and run directory roots from the host `SessionStore`. See
  [08-host-port.md](08-host-port.md).
- **A static graph engine.** The shape of a workflow run is produced by executing a
  program, not by declaring nodes and edges ahead of time. There is no fixed DAG.
- **An automatic dispatcher.** A caller names the `SubagentDefinition` to run; there
  is no description-matching dispatcher that picks a subagent for the caller.
  Resolution is by name. See [13-subagents.md](13-subagents.md).
- **Script I/O.** The sandbox has no filesystem, network, clock, environment, or
  process access. The only effects available to a script are the injected
  primitives. See [03-execution-engine.md](03-execution-engine.md).
- **Multi-level workflow nesting.** A script runs another saved or path-referenced
  workflow inline with `workflow(reference, args)`, but only one level deep. Inside
  a child, the `workflow` primitive is absent. This is distinct from the subagent
  recursion bound. See [04-orchestration-primitives.md](04-orchestration-primitives.md)
  and [13-subagents.md](13-subagents.md).

## System shape

Pi loads the TypeScript adapter shell. The shell registers two tools — the
`RunWorkflow` tool and the Agent tool — plus a command, and implements the Host
Port adapters against Pi's SDK. Both tools enter the Rust core over the
line-delimited JSON-RPC Bridge. The core owns the Rhai workflow engine, the run
driver, the journal, the budget logic, the subagent subsystem, and the gating
logic; it never calls Pi directly, emitting Host Port requests over the Bridge that
the shell fulfils. Pi provides the agent-session loop, tree-structured sessions and
transcripts, layered settings, a model registry, and an event bus.

```
                         caller (model or user)
                                  |
            +---------------------+---------------------+
            v                                           v
  +-----------------------+                 +-----------------------+
  | RunWorkflow           |                 | Agent                 |
  | tool / command        |                 | tool / command        |   09
  | dynamic workflows     |                 | single / parallel /   |
  |                       |                 | chain  +  CRUD        |
  +-----------------------+                 +-----------------------+
            |                                           |
            +---------------------+---------------------+
                                  |
                 TypeScript adapter shell (the Pi extension)   11 / 14
                 registers tools + command; Host Port adapters
                                  |
              ===================================================
              =  line-delimited JSON-RPC Bridge (stdio)        =   08 / 11
              ===================================================
                                  |
                                  v
  +-------------------------------------------------------------+
  |  RUST CORE (pure, host-agnostic via Host Port traits)       |
  |                                                             |
  |  gating -> approval         (policy / enabled / resolution) |   09
  |     |                                                       |
  |     v                                                       |
  |  Run Driver -> Sandbox (Rhai engine + primitives) -> 03/04  |
  |     agent parallel pipeline phase log workflow budget args  |
  |        |                                                    |
  |        +----> SubagentRegistry + SubagentRunner ----+       |   05/13
  |  Agent tool -----------------------------------------+      |
  |        |                          |                         |
  |        v                          v                         |
  |  RunJournal + RunRecord     Host Port requests (out)        |   07/08
  +-------------------------------------------------------------+
                                  |  (over the Bridge)
                                  v
  +-------------------------------------------------------------+
  |  Pi (host)                                                  |
  |  agent-session loop  ·  sessions + transcripts  ·  settings |
  |  ·  model registry  ·  event bus                            |
  |  shell adapters: SubagentSpawner · SessionStore · Settings  |
  |  · TokenMeter · Telemetry · WorkspaceIsolator (git/jj)      |
  |  · Clock                                                    |
  +-------------------------------------------------------------+
```

For workflows, the run driver assembles the sandbox (engine plus injected
primitives plus budget plus cancellation), runs the orchestrator thread to
completion or cancellation, and returns a `RunOutcome`. The orchestrator owns one
engine instance and one scope; `parallel` and `pipeline` submit their closures to a
bounded worker pool, each worker evaluating a closure on its own cloned engine and a
cloned snapshot of the captured scope, so mutations inside a concurrent closure are
not visible to the parent or siblings. A permit pool of size `concurrency_limit`
caps how many closures run at once. `agent()` blocks its worker until the subagent
outcome is available; the core resolves the call's `definition` against the
`SubagentRegistry` and the shell bridges Pi's agent-session runner to that blocking
call. The Agent tool reaches the same `SubagentRunner` directly. See
[04-orchestration-primitives.md](04-orchestration-primitives.md),
[05-agent-runner.md](05-agent-runner.md), and [13-subagents.md](13-subagents.md).

## Detail pages

Per-app pages (this directory):

| Page                                                                     | Responsibility                                                                                                                                                                                                            |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [01-domain-model.md](01-domain-model.md)                                 | Entities, identifiers, relationships, lifecycles, including the subagent entities. Owns the entity vocabulary.                                                                                                            |
| [02-script-contract.md](02-script-contract.md)                           | Manifest header, the script-facing API surface, the Rhai language subset, authoring and determinism rules; `agent()` options now include `definition`.                                                                    |
| [03-execution-engine.md](03-execution-engine.md)                         | Engine config, sandbox hardening, determinism guards, resource limits, the bounded-worker-pool concurrency model, the run driver lifecycle and `RunOutcome`.                                                              |
| [04-orchestration-primitives.md](04-orchestration-primitives.md)         | Precise semantics of `agent`/`parallel`/`pipeline`/`phase`/`log`/`workflow`/`budget`/`args`, error-to-unit and short-circuit rules, state isolation; `agent()` resolves a `SubagentDefinition`.                           |
| [05-agent-runner.md](05-agent-runner.md)                                 | Subagent spawn lifecycle: resolve a definition, compute the allowlist, pick context and isolation, spawn via `SubagentSpawner`, structured return, stall/respawn/throttle, the concurrency limiter, git and jj isolation. |
| [06-budgets-and-limits.md](06-budgets-and-limits.md)                     | The `Budget` handle, the two guards, the workflow constants and their roles, cap and budget error semantics.                                                                                                              |
| [07-journal-and-resume.md](07-journal-and-resume.md)                     | Journal format, `StepKey` chaining and option canonicalization, the divergence/replay rule, `RunRecord`, on-disk layout, resume.                                                                                          |
| [08-host-port.md](08-host-port.md)                                       | The Host Port traits with Rust signatures and invariants, the Pi SDK adapter mapping, the `WorkspaceIsolator` git/jj backends, and the Bridge note.                                                                       |
| [09-control-surface-and-approval.md](09-control-surface-and-approval.md) | The `RunWorkflow` and Agent tool/command I/O contracts, resolution precedence, persistence, the shared gating order and error codes, approval flow, saved workflows registry.                                             |
| [10-observability.md](10-observability.md)                               | The `ProgressEvent` model and the `TelemetryEvent` model with payloads, including subagent lifecycle events.                                                                                                              |
| [11-architecture.md](11-architecture.md)                                 | Per-app architecture: the TypeScript shell over the Rust core, the JSON-RPC Bridge, the subagents module, git/jj isolation, the crate/module layout and topology.                                                         |
| [12-development.md](12-development.md)                                   | Per-app development: the concrete constant values table including the subagent constants, app-specific definition-of-done items including subagent, bridge, and jj/git tests.                                             |
| [13-subagents.md](13-subagents.md)                                       | Subagent definitions: format, fields, discovery and precedence, the registry, tool-allowlist resolution, context modes, isolation, the recursion bound, and the direct-delegation modes.                                  |
| [14-pi-integration-and-packaging.md](14-pi-integration-and-packaging.md) | The TypeScript adapter shell, the JSON-RPC Bridge, the Pi SDK bindings, extension registration, packaging and install, and the two registered tools plus the command.                                                     |
| [canonical-types.schema.json](canonical-types.schema.json)               | Per-app entity shapes including the subagent entities; `$ref`s the global schema for shared types.                                                                                                                        |

Global pages (repo-wide):

| Page                                                                               | Responsibility                                                                                                                                                   |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [../../specs/architecture-principles.md](../../specs/architecture-principles.md)   | Hexagonal core/ports/adapters, determinism and bounded-resource principles, dependency direction, error-as-values, concurrency principles.                       |
| [../../specs/development-guidelines.md](../../specs/development-guidelines.md)     | Tiger Style plus Rust: toolchain, style, assertions, bounded resources, no unsafe, error handling, testing, version control, definition of done, AI-agent rules. |
| [../../specs/canonical-types.schema.json](../../specs/canonical-types.schema.json) | Shared primitive types.                                                                                                                                          |

## Scope summary

| Concern                                              | In scope                            | Owner page                                                                         |
| ---------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------- |
| Manifest parse and validation                        | Yes                                 | [02](02-script-contract.md)                                                        |
| Script compile and AST cache                         | Yes                                 | [02](02-script-contract.md), [03](03-execution-engine.md)                          |
| Sandbox, determinism, limits, worker pool            | Yes                                 | [03](03-execution-engine.md)                                                       |
| Orchestration primitives                             | Yes                                 | [04](04-orchestration-primitives.md)                                               |
| Agent runner: spawn, structured return, stall/retry  | Yes                                 | [05](05-agent-runner.md)                                                           |
| Subagent definitions, registry, allowlist resolution | Yes (extension supplies subagents)  | [13](13-subagents.md)                                                              |
| Direct delegation: single / parallel / chain, CRUD   | Yes                                 | [09](09-control-surface-and-approval.md), [13](13-subagents.md)                    |
| Permission gating and approval                       | Yes (extension-owned)               | [09](09-control-surface-and-approval.md)                                           |
| Budgets, the two guards, constants                   | Yes                                 | [06](06-budgets-and-limits.md)                                                     |
| Journal, `StepKey`, resume, replay                   | Yes                                 | [07](07-journal-and-resume.md)                                                     |
| Control surface: two tools and the command           | Yes                                 | [09](09-control-surface-and-approval.md), [14](14-pi-integration-and-packaging.md) |
| Observability: progress and telemetry                | Yes                                 | [10](10-observability.md)                                                          |
| TypeScript shell, JSON-RPC Bridge, packaging         | Yes                                 | [11](11-architecture.md), [14](14-pi-integration-and-packaging.md)                 |
| Running the model + tool loop                        | No (host agent-session)             | [08](08-host-port.md)                                                              |
| Session and run directory roots, `RunId` minting     | No (host)                           | [08](08-host-port.md)                                                              |
| Token accounting                                     | No (host `TokenMeter`)              | [08](08-host-port.md)                                                              |
| Workspace isolation working copy (git/jj)            | No (host `WorkspaceIsolator`)       | [08](08-host-port.md)                                                              |
| Record timestamps                                    | No (host `Clock`, never in scripts) | [08](08-host-port.md)                                                              |

## Assumptions and open questions

**Assumptions**

- The host harness supplies every Host Port adapter the extension declares over the
  Bridge, and a caller always invokes the extension through the `RunWorkflow` or the
  Agent control surface rather than constructing a run or a subagent directly.
- Token accounting is turn-scoped and shared across the whole harness, so the main
  loop, all workflows, and all subagents draw from one pool. See
  [06-budgets-and-limits.md](06-budgets-and-limits.md).
- A session directory is present and writable, so the journal, record, persisted
  script, and transcripts can be written under it. See
  [07-journal-and-resume.md](07-journal-and-resume.md).

**Decisions**

- _Two surfaces, one runner._ **The workflow `agent()` call and the direct Agent
  tool share one `SubagentRegistry` and one `SubagentRunner`.** A single registry
  and runner keep definition resolution, the tool allowlist, context, and isolation
  identical across both surfaces. See [13-subagents.md](13-subagents.md).
- _Program over graph._ **Orchestration is an authored program, not a declared
  graph.** Data-dependent fan-out needs runtime control flow, which a fixed node
  set cannot express, and an authored program runs to completion in code with zero
  model turns per step.
- _Determinism by omission._ **The sandbox provides no clock and no randomness.**
  Removing the facilities, rather than policing their use, is what makes the
  chained `StepKey` sequence reproducible and replay sound. See
  [07-journal-and-resume.md](07-journal-and-resume.md).
- _Shell over core via the Bridge._ **The TypeScript shell is the only code that
  touches Pi; the Rust core stays host-agnostic and speaks Host Port over JSON-RPC.**
  Keeping Pi calls in the shell preserves the core's purity and lets determinism and
  replay hold regardless of execution substrate. See
  [11-architecture.md](11-architecture.md) and
  [14-pi-integration-and-packaging.md](14-pi-integration-and-packaging.md).
- _Naming, not auto-dispatch._ **A caller names the `SubagentDefinition`.** Explicit
  naming keeps resolution deterministic and avoids a hidden description-matching
  dispatcher. See [13-subagents.md](13-subagents.md).
- _Two concurrency budgets._ **Workflow fan-out and direct background delegation are
  bounded by separate caps.** The workflow `ConcurrencyLimiter` (`DEFAULT_CONCURRENCY`)
  and the direct Agent surface bound (`MAX_BACKGROUND_SUBAGENTS`) are independent, so a
  burst of direct delegations cannot starve a running workflow and the reverse holds.
  See [05-agent-runner.md](05-agent-runner.md) and [13-subagents.md](13-subagents.md).

**Open questions**

- The shared accumulator handle is described as the documented escape hatch for
  genuine cross-closure accumulation; whether the host always exposes it, or only
  on request, is settled on [04-orchestration-primitives.md](04-orchestration-primitives.md).
