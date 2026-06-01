# Plan: Pi Flow — initial implementation

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Source spec:** [`docs/pi-flow/specs/`](../../pi-flow/specs/00-overview.md) (+ repo-wide [`docs/specs/`](../../specs/architecture-principles.md))

This plan builds the Pi Flow extension from nothing into a Pi-loadable package: a pure, host-agnostic Rust core (one crate, the module roster fixed by the architecture pages) reached only through Host Port traits, plus a thin TypeScript adapter shell bridged to the core by a line-delimited JSON-RPC channel. The decomposition is **core-first against fake host ports, host shell last**: because the hexagon depends inward on traits, the entire core — sandbox, primitives, runner, journal, budgets, gating — is buildable and reviewable against deterministic fakes long before the shell or bridge exist. The spine therefore leads with the enablers every later task is reviewed through (the crate skeleton with its layering guard, the named-constants table, the canonical types, the Host Port traits with their fakes, and the StepKey derivation that makes replay sound), then walks outward in five milestones from a single hardened script run to a packaged, installable extension.

---

## Source and definition-of-done baseline

- **Spec.** The per-extension set under [`docs/pi-flow/specs/`](../../pi-flow/specs/00-overview.md) (pages 00–14 plus the `canonical-types.schema.json` sidecar), layered on the repo-wide globals [`architecture-principles.md`](../../specs/architecture-principles.md) and [`development-guidelines.md`](../../specs/development-guidelines.md). All 14 per-app pages and both global pages are in scope.
- **Already built.** Greenfield — nothing exists yet beyond the specification tree and the repository scaffolding (jj/git, README). No Rust crate, no TypeScript shell, no package. Established by a directory read of the repository on 2026-05-31: only `docs/` and `README.md` are present.
- **Definition of done.** Every task inherits the repo baseline from [`development-guidelines.md` §9 Definition of Done](../../specs/development-guidelines.md) and §3–§7 (assertions and positive/negative-space coverage, bounded resources with named constants, `#![forbid(unsafe_code)]`, typed errors with no `unwrap`/`expect`/`panic` on library paths, the testing pyramid incl. deterministic-replay and property tests). The concrete numbers, the app-specific test discipline, and the **85 % line-and-branch core-coverage floor** come from [12-development.md](../../pi-flow/specs/12-development.md). Task files add only task-specific acceptance on top of this baseline; the DoD line "Meets the repo definition of done" refers to it.

---

## Task graph

```mermaid
graph TD
  01["01 · crate skeleton"]
  02["02 · constants"]
  03["03 · domain types"]
  04["04 · host port + fakes"]
  05["05 · step key"]
  06["06 · manifest parser"]
  07["07 · execution engine"]
  08["08 · worker pool"]
  09["09 · observability"]
  10["10 · budget + guards"]
  11["11 · journal + resume"]
  12["12 · subagent registry"]
  13["13 · runner: resolution/replay"]
  14["14 · runner: live spawn"]
  15["15 · primitives: agent/phase/log"]
  16["16 · primitives: parallel/pipeline"]
  17["17 · run driver"]
  18["18 · workflow() primitive"]
  19["19 · control: gating spine"]
  20["20 · control: RunWorkflow"]
  21["21 · control: Agent tool"]
  22["22 · bridge (core side)"]
  23["23 · TypeScript shell"]
  24["24 · packaging + install"]
  25["25 · DoD gates + corpus"]

  01 --> 02
  01 --> 03
  02 --> 03
  01 --> 04
  03 --> 04
  03 --> 05
  02 --> 06
  03 --> 06
  02 --> 07
  06 --> 07
  02 --> 08
  07 --> 08
  02 --> 09
  03 --> 09
  04 --> 09
  02 --> 10
  04 --> 10
  09 --> 10
  02 --> 11
  04 --> 11
  05 --> 11
  09 --> 11
  02 --> 12
  03 --> 12
  04 --> 12
  05 --> 13
  08 --> 13
  10 --> 13
  11 --> 13
  12 --> 13
  04 --> 14
  09 --> 14
  11 --> 14
  13 --> 14
  06 --> 15
  09 --> 15
  10 --> 15
  14 --> 15
  08 --> 16
  10 --> 16
  15 --> 16
  07 --> 17
  08 --> 17
  11 --> 17
  16 --> 17
  04 --> 18
  17 --> 18
  04 --> 19
  06 --> 19
  11 --> 19
  09 --> 20
  17 --> 20
  18 --> 20
  19 --> 20
  09 --> 21
  12 --> 21
  14 --> 21
  19 --> 21
  04 --> 22
  17 --> 22
  19 --> 22
  20 --> 22
  21 --> 22
  12 --> 23
  22 --> 23
  02 --> 24
  12 --> 24
  23 --> 24
  17 --> 25
  18 --> 25
  22 --> 25
  23 --> 25
```

The dependency table is the **source of truth**; the Mermaid graph visualizes it. If the two disagree, the table wins.

| Task | Depends on | Edge kind | Produces (reviewable artifact) |
|---|---|---|---|
| [01 crate skeleton](01-crate_skeleton.md) | — | — | the core crate compiles; the 13-module roster, the layering guard, and the host/control-only public surface are enforced by tests |
| [02 named constants](02-named_constants.md) | 01 | build | every bound has one named value; the `DEFAULT_CONCURRENCY` clamp resolves into [2,16] |
| [03 domain types](03-domain_types.md) | 01, 02 | build | every canonical entity round-trips serde and validates against `canonical-types.schema.json` |
| [04 host port + fakes](04-host_port_traits.md) | 01, 03 | build, contract | the ten Host Port traits compile object-safe `Send+Sync`; a deterministic, fault-injecting fake exists for each |
| [05 step key](05-step_key.md) | 03 | build, data | `compute_step_key` chains deterministically; the canonicalization whitelist is property-proven |
| [06 manifest parser](06-manifest_parser.md) | 02, 03 | build | a script parses to `ParsedScript` or a typed `ManifestError`; the eight injected names register and nothing else |
| [07 execution engine](07-execution_engine.md) | 02, 06 | build | a body compiles to a cached AST under `MAX_SCRIPT_BYTES`; the engine surface equals the script surface; limit ceilings trip |
| [08 worker pool](08-worker_pool.md) | 02, 07 | build | a parallel barrier of pure closures runs on cloned scopes under the permit cap and cancels cooperatively |
| [09 observability](09-observability.md) | 02, 03, 04 | build, contract | `ProgressEvent`/`TelemetryEvent` validate against the schema; the bounded ring buffer evicts oldest-first; emission is fire-and-forget |
| [10 budget + guards](10-budget_guards.md) | 02, 04, 09 | build, contract | the read-only `budget` handle and the two guards (cap then budget) trip at the exact thresholds and block only new launches |
| [11 journal + resume](11-journal_resume.md) | 02, 04, 05, 09 | build, data | the append-only journal replays a cached prefix and diverges at the first changed call; `RunRecord` writes once; resume reopens the run |
| [12 subagent registry](12-subagent_registry.md) | 02, 03, 04 | build, data | a `SubagentDefinition` parses; the registry resolves Project>User>Builtin; the tool allowlist excludes orchestration tools; depth/cycle guards hold |
| [13 runner: resolution/replay](13-agent_runner_resolution.md) | 05, 08, 10, 11, 12 | build, review | the runner's deterministic front half: cancellation+guards+index+definition resolution+cached-prefix replay with no spawn on a hit |
| [14 runner: live spawn](14-agent_runner_spawn.md) | 04, 09, 11, 13 | build, review | a live `agent()` spawn against the fake spawner: structured-return nudge, stall/throttle/respawn, isolation dispatch, `AgentResult` + `Completed` journaling |
| [15 primitives: agent/phase/log](15-primitives_agent.md) | 06, 09, 10, 14 | build, contract | `agent` (definition adoption + per-call override + return contract), `phase`, `log`, `args`, and the `budget` handle are script-callable |
| [16 primitives: parallel/pipeline](16-primitives_parallel_pipeline.md) | 08, 10, 15 | build | `parallel`/`pipeline` with barrier, per-item independence, short-circuit, error-to-unit, state isolation, and the accumulator escape hatch |
| [17 run driver](17-run_driver.md) | 07, 08, 11, 16 | build, review | the driver assembles the sandbox, runs the orchestrator thread, and returns a `RunOutcome`; a full script runs end to end against fakes |
| [18 workflow() primitive](18-workflow_primitive.md) | 04, 17 | build, review | `workflow(reference, args)` runs a child inline one level deep, sharing pool, counter, budget, and cancellation; nesting is absent in the child |
| [19 control: gating spine](19-control_gating.md) | 04, 06, 11 | build, contract | reference resolution (path>name>inline), unconditional script persistence, the six-gate chain with stable codes, the shared approval flow |
| [20 control: RunWorkflow](20-control_runworkflow.md) | 09, 17, 18, 19 | build, review | the `RunWorkflow` surface: launch/resume/save, workflow approval (run-once/always/decline), pre-run edit re-gating, control telemetry |
| [21 control: Agent tool](21-control_agent_tool.md) | 09, 12, 14, 19 | build, review | the `Agent` surface: single/parallel/chain delegation, background FIFO, subagent approval (combined/per_name), CRUD + doctor |
| [22 bridge (core side)](22-bridge_core.md) | 04, 17, 19, 20, 21 | build, contract | the JSON-RPC envelope codec, transport, handshake, shutdown/crash-replay, fault table, and Bridge-backed proxies injected at `control` |
| [23 TypeScript shell](23-ts_shell.md) | 12, 22 | build, contract | the shell spawns the core, registers the two tools + command, and implements every Host Port adapter against a Pi SDK fake |
| [24 packaging + install](24-packaging.md) | 02, 12, 23 | build | the Pi package (manifest, `dist/extension.js`, per-target core binary, built-in `agents/`) installs and loads |
| [25 DoD gates + corpus](25-dod_gates.md) | 17, 18, 22, 23 | review | the deterministic-replay corpus, the Bridge contract + crash-replay tests, the 85 % coverage floor, and the rebase-and-fast-forward CI policy |

Each `Depends on` references a **lower** task number — the property of numbering in implementation order. Edge kinds: **build** (B's code needs A to exist), **data** (B reads/persists a shape A defines), **contract** (B calls a port/interface A defines), **review** (B cannot be exercised end to end until A works).

---

## Implementation order and milestones

**Order:** `01 … 25`, as numbered. Two universal preconditions thread through every later task and are listed explicitly only where the dependency is load-bearing: **01 (crate skeleton)** is the compilation and layering substrate for all Rust work, and **02 (named constants)** is the single source of every bound. The spine departs from a naive dependency-only sort in three places, all for reviewability: **04 (Host Port + fakes)** leads even though little code calls it yet, because every deterministic-replay and fault-injection test downstream is written *through* its fakes; **05 (step key)** is promoted ahead of the journal that consumes it because it is the replay keystone reviewed-through by both the runner and the journal; and the whole **core is finished against fakes (01–21) before the bridge and shell (22–24)**, so the host boundary is the last thing built rather than the first, and every core behaviour is reviewable without Pi.

**Milestones:**

| Milestone | Tasks | Demonstrable when complete | Review gate |
|---|---|---|---|
| M1 — foundations | 01–05 | the crate compiles with its layering and public-surface guards green; every canonical entity round-trips and validates against the schema; the ten Host Port traits and their fakes exist; `compute_step_key` chaining and whitelist are property-proven | layering test, schema-conformance suite, and step-key property suite pass; the fake set wires up against the core |
| M2 — script and sandbox | 06–08 | a manifest parses to `ParsedScript`/`ManifestError`; a body compiles to a cached AST under `MAX_SCRIPT_BYTES`; the engine exposes exactly the script-facing surface (no clock/RNG/fs/net) and every limit ceiling trips; a parallel barrier of pure closures runs on cloned scopes under the permit cap and cancels cooperatively | sandbox-surface-exactness test and the limit-trip suite pass; state-isolation property test passes |
| M3 — budget, journal, subagents, one `agent()` | 09–14 | a single `agent()` call resolves a definition, computes the chained StepKey, spawns via the fake spawner with nudge/stall/throttle/respawn and isolation, settles an `AgentResult`, journals `Started`/`Completed`, and replays a cached prefix with zero new spawns; the cap and budget guards stop new launches while preserving in-flight work | deterministic-replay test for one call; guard-order and block-new-preserve-in-flight tests; fault-injection runner tests pass |
| M4 — orchestration and driver | 15–18 | a full workflow script (`phase`/`log`/`agent`/`parallel`/`pipeline`) runs on the orchestrator thread to a `RunOutcome` against fakes, with a progress stream and a journal; a child `workflow()` runs inline one level deep sharing budget and counters | the deterministic-replay corpus (chain, parallel, pipeline, one-level nesting) replays byte-identically; error-to-unit and single-level-nesting tests pass |
| M5 — control surface, bridge, shell, packaging | 19–25 | `RunWorkflow` and `Agent` invoke through the gating and approval chain; the core runs as a child process behind the JSON-RPC Bridge; the shell loads in Pi, registers the two tools + command, and a kill-and-respawn replays from the journal; the package installs with built-in definitions; CI enforces the 85 % floor and the replay/bridge corpus | the ordered-gate suite, the Bridge contract + crash-replay tests, and the CI coverage/branch-policy gates pass |

---

## Assumptions and open questions

**Assumptions**

- The specification set is settled enough to build against; where a page lists its own open questions (budget per-run subtotal, a third skills/extensions mode, capability-handshake richness), those are deferred to the spec and do not block the build order.
- A Rhai-class embedded scripting engine that supports configurable max operations, call/expression nesting depth, max string size, max array/map size, and a periodic progress callback is available, as [03-execution-engine.md](../../pi-flow/specs/03-execution-engine.md) and the global guidelines assume.
- The host harness (Pi) supplies a faithful adapter for every Host Port trait over the Bridge; the core's determinism and replay guarantees hold only when `SubagentSpawner` honours cancellation and `TokenMeter` reports turn-scoped output tokens accurately.
- The team reviews per-milestone, signing off at each gate above before the next milestone starts; tasks within a milestone may be built in parallel where their dependencies are already merged.

**Decisions**

- *Core-first against fakes.* **The entire pure core (01–21) is built and reviewed against fake Host Port adapters before the Bridge (22) and the TypeScript shell (23) exist.** The hexagonal boundary makes this possible and makes every core behaviour reviewable without Pi; building the host edge first would gate all core review on a live harness.
- *Host Port + fakes lead the plan.* **Task 04 ships the ten traits and a fault-injecting fake for each in M1, before most callers exist.** The fakes are the substrate of every deterministic-replay and fault-injection test downstream, so they are an enabler reviewed-through by the rest of the plan rather than a late test-support chore.
- *StepKey is its own early task.* **`compute_step_key` and the canonicalization whitelist (05) are separated from the journal (11) and promoted ahead of it.** Replay soundness rests on the key; isolating it lets its five properties be proven before any consumer depends on them.
- *The runner is split in two.* **Resolution/replay (13) is separated from live spawn + watchdog (14).** The deterministic front half (guards, resolution, cached-prefix replay) and the live half (spawn, structured-return nudge, stall/throttle/respawn, isolation) have distinct test disciplines and either alone is a full review sitting.
- *The control surface is split in three.* **A shared gating spine (19) underpins the `RunWorkflow` surface (20) and the `Agent` surface (21).** Page 09 is the largest contract; one task per surface plus the shared chain keeps each reviewable, and the spine's stable error codes are verified once.
- *One core crate, not a workspace.* **The Rust core is a single crate with the fixed 13-module roster from [11-architecture.md](../../pi-flow/specs/11-architecture.md), `host` and `control` the only public surfaces.** A layering guard (01) enforces the inward-dependency rule at the crate graph rather than by review.
- *Certificates required.* **A done certificate is authored per task** into [`certificates/`](certificates/), its obligations one-to-one with the task's Definition of done; a separate validating agent discharges each as its task is built (the author does not discharge them).

**Open questions**

- *Replay corpus placement.* The consolidated deterministic-replay corpus is gated in task 25, but each of tasks 13, 17, and 18 also carries its own replay test. If the corpus proves redundant with the per-task tests, it collapses into task 25's CI wiring; this affects only where the corpus lives, not the build order.
- *Spec-level deferrals.* The spec's own open questions — whether `budget` should expose a per-run subtotal alongside the harness-wide `spent()` ([06](../../pi-flow/specs/06-budgets-and-limits.md)), whether a third skills/extensions exclusion mode is needed and whether `memory:local` requires non-`None` isolation ([13](../../pi-flow/specs/13-subagents.md)), and how rich the Bridge capability handshake should be ([14](../../pi-flow/specs/14-pi-integration-and-packaging.md)) — are unresolved in the spec. None blocks sequencing; each is flagged in the owning task's Open questions so it is decided when that task is built, not before.
