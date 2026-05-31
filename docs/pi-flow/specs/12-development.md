# 12 — Development (extension-specific)

**Status:** Draft · **Date:** 2026-05-31 · **Owner:** Pi Harness Team · **Scope:** ext/pi-flow

Read first: [../../specs/development-guidelines.md](../../specs/development-guidelines.md).
That global page owns the toolchain, code style, assertion and defensive-coding
rules, the bounded-resource discipline, the no-`unsafe` rule, error handling,
testing strategy, version-control hygiene, the base Definition of Done, and the
AI-agent rules. This page covers only the deltas specific to the Dynamic
Workflows extension: the concrete constant values, the app-specific Definition of
Done items, and commentary on where the limits come from and how they are
enforced.

This page states numbers and app-specific gates. It does not restate the rules
that produce them. Where a rule below extends a global rule, it names the global
section it builds on.

---

## 1. Concrete constant values

The global guidelines forbid magic numbers: every loop, buffer, queue, recursion,
string, and collection has a named bound, and code reads that bound through a
named constant or through `Settings`, never through an inline literal. The
catalogue of constants and what each one bounds is owned by [06 — Budgets and
Limits](06-budgets-and-limits.md). This section is the single place that records
the concrete default value and unit for each constant named in that catalogue. A
constant has exactly one default here; other pages reference the logical name, not
the number.

Values marked overridable are read through the host `Settings` port (see [08 —
Host Port](08-host-port.md)); the default below applies when `Settings` supplies
no override. Values marked fixed are compiled in and are not overridable.

| Constant                       | Default value                                 | Unit            | Bounds                                                                                                                                                        | Override   |
| ------------------------------ | --------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| `MAX_SCRIPT_BYTES`             | 512 KiB (524288 bytes)                        | bytes           | Maximum size of a workflow script source accepted by the parser.                                                                                              | `Settings` |
| `MAX_AGENT_CALLS`              | 1000                                          | count           | Agent-call cap per run; the agent-call guard raises `AgentCallCapExceeded` on the launch that would exceed it.                                                | `Settings` |
| `DEFAULT_CONCURRENCY`          | `min(16, available_parallelism − 2)`, floor 2 | permits         | Size of the bounded worker pool and the permit pool for one run when no override is set.                                                                      | `Settings` |
| `DEFAULT_STALL_TIMEOUT`        | 180                                           | seconds         | Watchdog window for one subagent attempt before it is treated as stalled.                                                                                     | `Settings` |
| `MAX_STALL_RESPAWNS`           | 5                                             | count           | Maximum times a stalled attempt is respawned before the `agent()` call errors.                                                                                | `Settings` |
| `THROTTLE_BACKOFF`             | 45                                            | seconds         | Single wait applied by the throttle heuristic before its one retry.                                                                                           | `Settings` |
| `THROTTLE_OUTPUT_TOKEN_FLOOR`  | 50                                            | output tokens   | Output-token threshold below which, with no stop reason and over half the stall window elapsed, the throttle heuristic fires.                                 | `Settings` |
| `MAX_STRUCTURED_RETURN_NUDGES` | 2                                             | count           | Maximum stop-hook nudges to make a schema-required subagent call the structured-return tool before the call errors.                                           | `Settings` |
| `DEFAULT_SUBAGENT_DEPTH`       | 2                                             | count           | Maximum direct subagent delegation depth through the Agent tool; the depth guard raises past this bound, distinct from the single-level `workflow()` nesting. | `Settings` |
| `MAX_BACKGROUND_SUBAGENTS`     | 4                                             | count           | Maximum direct background subagents in flight; the FIFO queue holds the rest and drains on completion, while foreground subagents bypass the queue.           | `Settings` |
| `GRACE_TURNS`                  | 5                                             | turns           | Turns allowed past `max_turns` after the soft steer before a hard abort.                                                                                      | `Settings` |
| `DEFAULT_MAX_TURNS`            | 32                                            | turns           | Default per-subagent turn cap when a `SubagentDefinition` sets no `max_turns`; a soft steer fires at the cap, then `GRACE_TURNS`, then a hard abort.          | `Settings` |
| `LOG_BUFFER_CAP`               | 1000                                          | log lines       | Capacity of the per-run progress log buffer; older lines are dropped past the cap.                                                                            | `Settings` |
| `PREVIEW_CHARS`                | 400                                           | characters      | Truncation length for prompt previews and log-line previews.                                                                                                  | fixed      |
| `STEP_KEY_VERSION`             | 1                                             | tag             | Version tag prefixed onto every `StepKey`; bumping it invalidates prior journals for replay.                                                                  | fixed      |
| `RUN_DIR_MODE`                 | `0o700`                                       | permission bits | Mode for created run directories under the session directory.                                                                                                 | fixed      |
| `RUN_FILE_MODE`                | `0o600`                                       | permission bits | Mode for created run files (journal, record, persisted script, transcripts).                                                                                  | fixed      |

Notes on specific values:

- `DEFAULT_CONCURRENCY` is computed at run assembly from the host's reported
  available parallelism. `available_parallelism − 2` reserves capacity for the
  orchestrator thread and the host's own work; the `min(16, …)` cap keeps a
  large host from over-subscribing the subagent runner; the floor of 2 guarantees
  at least one barrier can make progress on a small host. The result is clamped
  into `[2, 16]`. The concurrency value chosen for a run is the same value the
  permit pool uses, so effective concurrency is `min(pool size, in-flight
agents)` as described in [03 — Execution Engine](03-execution-engine.md).
- `MAX_SCRIPT_BYTES` is measured on the raw source before the manifest is split
  from the body. A source over the limit is rejected at the resolution stage with
  a stable error code before any compilation; see [09 — Control Surface and
  Approval](09-control-surface-and-approval.md).
- `STEP_KEY_VERSION` is folded into every key as a prefix. A change to the key
  derivation, the option canonicalization, or the hash input order is a breaking
  change and requires bumping this tag; the rule that governs that is in
  [07 — Journal and Resume](07-journal-and-resume.md).
- Time-valued constants are in seconds at the spec level. The implementation
  stores them as whole-second durations and converts once at the boundary; no
  code embeds a millisecond literal for these.
- The subagent constants bound the direct-delegation surface described in
  [13 — Subagents](13-subagents.md). `DEFAULT_SUBAGENT_DEPTH` and the ancestry-cycle
  check bound recursion; `MAX_BACKGROUND_SUBAGENTS` bounds direct background
  concurrency through the FIFO queue; `DEFAULT_MAX_TURNS` and `GRACE_TURNS` bound a
  single subagent's turn budget. These are distinct from the workflow concurrency
  and stall constants, which bound the `RunWorkflow` surface and are owned by
  [06 — Budgets and Limits](06-budgets-and-limits.md). The turn-governance sequence
  (soft steer at `max_turns`, then `GRACE_TURNS`, then hard abort) and the
  isolation backends are owned by [05 — Agent Runner](05-agent-runner.md).

Engine resource limits (max operations, call/expression nesting depth, max string
size, max array/map size, and the progress-callback period) are part of the
sandbox configuration and are owned by [03 — Execution Engine](03-execution-engine.md).
They follow the same rule: each is a named constant read through `Settings` with a
fixed default, and each is recorded in that page's configuration table rather than
duplicated here.

## 2. App-specific Definition of Done

These items extend the base Definition of Done in section 9 of the global
guidelines. A change to this extension is Done only when the base checklist holds
AND every applicable item below holds. Each item names the artifact that proves
it.

- [ ] **Deterministic replay passes for representative scripts.** A fixed corpus
      of representative workflow scripts (at minimum: a single `agent()` chain, a
      `parallel` barrier, a `pipeline` over several items, and a one-level
      `workflow` nesting) runs twice from the same args; the second run, resumed
      against the first run's journal, replays the entire completed prefix from
      cache and produces a byte-identical `StepKey` sequence and an equal
      `RunOutcome.result`. The replay test asserts zero new spawns on a pure
      replay. The corpus and the divergence rule it exercises are described in
      [07 — Journal and Resume](07-journal-and-resume.md).
- [ ] **Step-key property tests pass.** Property tests cover `compute_step_key`:
      (a) the same prefix of `(prompt, canonicalized options)` always yields the
      same key; (b) changing any outcome-affecting option (`schema`, `model`,
      `isolation`, `definition`, `context`) changes the key; (c) changing only a
      non-affecting field (`label`, `phase`, `stall_timeout_ms`) leaves the key
      unchanged; (d) changing an earlier call in the chain changes every later
      key (the prefix is fully encoded); (e) option-map key order does not affect
      the key (canonicalization sorts keys). The canonicalization whitelist
      (`schema`, `model`, `isolation`, `definition`, `context`) and contract are
      owned by [07 — Journal and Resume](07-journal-and-resume.md).
- [ ] **Budget and cap guard tests pass.** Tests assert that the agent-call guard
      raises `AgentCallCapExceeded` on the launch that would exceed
      `MAX_AGENT_CALLS`, that the budget guard raises `BudgetExceeded` once
      `spent()` reaches `total`, that the agent-call guard is checked before the
      budget guard on every spawn, that a trip blocks only new launches while
      in-flight agents finish and their results are preserved, and that cached
      replay hits do not advance the agent-call tally. The guard order and
      semantics are owned by [06 — Budgets and Limits](06-budgets-and-limits.md).
- [ ] **Fault injection on each Host Port passes.** Every Host Port trait
      (`SubagentSpawner`, `Settings`, `PermissionGate`, `SessionStore`,
      `TokenMeter`, `Telemetry`, `WorkspaceIsolator`, `WorkflowRegistry`,
      `Clock`) has a fault-injecting fake. Tests drive each fault and assert the
      extension surfaces a typed error or a recorded failure rather than
      panicking: a `SubagentSpawner` that returns an error, that stalls past the
      stall timeout, and that omits the required structured return; a `Settings`
      that withholds an override; a `PermissionGate` that returns `Deny` and one
      that returns `Ask`; a `SessionStore` whose directory creation fails; a
      `TokenMeter` reporting `spent()` already at or past `total`; a `Telemetry`
      sink that errors; a `WorkspaceIsolator` whose create or cleanup fails; a
      `WorkflowRegistry` that cannot resolve a name; a `Clock` is read only
      host-side and is asserted unreachable from the sandbox (next item). The
      trait signatures and invariants are owned by [08 — Host Port](08-host-port.md).
- [ ] **No clock or randomness is reachable from the sandbox, asserted by a
      test.** A test compiles and runs scripts that attempt to read wall-clock
      time or generate randomness and asserts each fails to resolve (the symbol is
      not registered) rather than returning a value. A complementary test
      enumerates the engine's registered globals and asserts the set equals
      exactly the script-facing surface in [02 — Script Contract](02-script-contract.md)
      (the orchestration primitives plus pure value operations) — no clock, no
      RNG, no filesystem, no network, no environment, no process access. This is
      the test backing the gating step that rejects a non-deterministic script in
      [09 — Control Surface and Approval](09-control-surface-and-approval.md).
- [ ] **Cancellation is exercised.** A test cancels a run with agents in flight
      and asserts the driver returns a `Cancelled` `RunOutcome`, that in-flight
      agents already returned are preserved, and that no further `agent()` call
      completes after the cancellation signal trips the progress callback. The
      cancellation contract is owned by [03 — Execution Engine](03-execution-engine.md).
- [ ] **Worker-pool state isolation is asserted.** A test runs a `parallel`
      barrier whose closures mutate captured variables and asserts those mutations
      are not visible to the parent scope or to sibling closures (closures run on
      cloned scopes), confirming the combine-after-the-barrier pattern in
      [04 — Orchestration Primitives](04-orchestration-primitives.md).
- [ ] **On-disk artifacts use the recorded modes.** A test asserts created run
      directories are mode `RUN_DIR_MODE` and created files (journal, record,
      persisted script, transcripts) are mode `RUN_FILE_MODE`, and that the
      journal is append-only JSONL with one `JournalEntry` per line at the path
      layout in [07 — Journal and Resume](07-journal-and-resume.md).
- [ ] **Subagent definition parse and precedence tests pass.** Tests assert that a
      markdown file with YAML frontmatter parses into a `SubagentDefinition` only
      when the frontmatter carries both `name` and `description`, and rejects a
      file missing either field. A discovery test scans built-in, user, and
      project sources and asserts that on a name collision the resolved
      `SubagentRegistry` entry follows `Project > User > Builtin`, that each
      `SubagentRegistryEntry` records the correct `scope` and `source_path`, and
      that name resolution is case-insensitive. A hot-reload test mutates a
      project definition between two invocations and asserts the second invocation
      sees the change. The format, fields, and precedence are owned by
      [13 — Subagents](13-subagents.md).
- [ ] **Tool-allowlist resolution tests pass.** Tests assert the resolved allowlist
      equals `(built-in tools named by 'tools', or all if omitted) UNION (selected
  extension tools) MINUS disallowed_tools MINUS the orchestration tools`, that
      `RunWorkflow` and the Agent tool are excluded in every case so a subagent
      cannot recursively orchestrate by default, that `disallowed_tools` removes a
      tool the `tools` allowlist would otherwise grant, and that an omitted `tools`
      field admits all built-in tools before the orchestration-tool subtraction.
      The resolution rule is owned by [13 — Subagents](13-subagents.md).
- [ ] **Recursion depth-guard tests pass.** Tests assert that direct subagent
      delegation through the Agent tool is bounded by `DEFAULT_SUBAGENT_DEPTH`,
      that a delegation past the bound raises a typed depth error rather than
      recursing, that an ancestry cycle (a definition delegating to an ancestor in
      its own delegation chain) is detected and refused, and that a subagent
      without the orchestration tools in its allowlist cannot delegate at all. The
      recursion bound and ancestry-cycle check are owned by
      [13 — Subagents](13-subagents.md).
- [ ] **Isolation tests pass for both backends.** Tests exercise the
      `WorkspaceIsolator` for `IsolationMode::Workspace(GitWorktree)` and
      `IsolationMode::Workspace(JjWorkspace)`: the isolator creates a sibling
      working copy of the matching backend (auto-detected by `IsolationBackend`
      from the repository type), points the subagent's working directory at it,
      preserves changes on success, and cleans up an untouched working copy. A
      backend-selection test asserts a git repository resolves to `GitWorktree`
      and a jj repository resolves to `JjWorkspace`. The isolation contract is
      owned by [05 — Agent Runner](05-agent-runner.md) and [08 — Host Port](08-host-port.md).
- [ ] **Bridge contract test passes.** A test drives the line-delimited JSON-RPC
      `Bridge` between the Rust core and the TypeScript adapter shell end to end:
      it asserts a Host Port request emitted by the core serializes to one
      newline-terminated JSON object, that the shell's response round-trips back to
      the matching pending call, and that a malformed line, a truncated transport,
      and a shell-returned error each surface a typed `BridgeTransport` failure
      rather than panicking or hanging. The Bridge and its transport are owned by
      [11 — Architecture](11-architecture.md) and
      [14 — Pi Integration and Packaging](14-pi-integration-and-packaging.md);
      the Host Port contract it carries is owned by [08 — Host Port](08-host-port.md).
- [ ] **The constant values table is the only source of numbers.** If the change
      touches any constant, this page's table is updated in the same change set,
      and no other page or inline literal introduces a competing value.

## 3. Coverage threshold

The global Definition of Done leaves the concrete coverage threshold to this page.
The extension enforces a line-and-branch coverage floor of 85 percent on the pure
core modules (`manifest`, `script`, `sandbox`, `primitives`, `runner`, `driver`,
`journal`, `budget`, `control`, `observe`, `subagents`, `bridge`) measured by the
repository's coverage tool in CI. The `host` module holds only trait definitions
and the fault-injecting fakes used by tests, so it is excluded from the floor; the
TypeScript adapter shell is covered by the shell's own tests and the Bridge
contract test, not by this core floor. Coverage is a floor, not a target: the
deterministic-replay, step-key, guard, fault-injection, subagent, isolation,
bridge, and sandbox-isolation tests above are required regardless of the reported
percentage.

## 4. Branch policy

The global Definition of Done leaves the default-branch integration policy to this
page. The extension integrates through rebase-and-fast-forward onto the default
branch: no merge commits on the default branch, and each change is a small,
linear, reviewable set as required by the global AI-agent rules. A change that
touches the step-key chain, the journal format, replay, a Host Port trait
signature, the `Bridge` JSON-RPC contract, or the `SubagentDefinition` parse and
precedence rules carries the matching test updates in the same change so the
default branch never holds a state where the spec and the code disagree.

## 5. Limits commentary

The constants above exist because Pi Flow runs unattended: once the
orchestrator program is handed off, it fans out subagents in code and nothing
pauses to ask a human whether to continue. Every value here is a stop point that
lets a malformed or runaway program halt on its own.

- **Two classes of limit.** Agent-facing limits (`MAX_AGENT_CALLS` and the token
  budget) are visible to the script through the `budget` handle and the
  agent-call cap, so an author can self-throttle. The rest are runtime ceilings
  the script cannot observe or raise. Both classes are enforced by the runtime,
  not by author discipline.
- **Defaults are conservative; overrides are policy.** The `Settings`-overridable
  defaults are sized for a typical host. A deployment raises or lowers them
  through the `Settings` port, never by editing a literal. The fixed values
  (`PREVIEW_CHARS`, `STEP_KEY_VERSION`, `RUN_DIR_MODE`, `RUN_FILE_MODE`) are not
  overridable because changing them alters on-disk layout, replay validity, or
  file permissions, which are correctness and safety properties rather than
  tuning.
- **The agent-call cap is the backstop when no budget is set.** When the turn has
  no token target, `budget.remaining()` is unbounded, so a `while remaining`
  loop never terminates on budget alone. `MAX_AGENT_CALLS` is the only bound that
  holds in that case, which is why the agent-call guard runs first and
  unconditionally and why its error message points at an unbounded loop with no
  budget set. The guard order is owned by [06 — Budgets and Limits](06-budgets-and-limits.md).
- **Stall and throttle values trade latency for liveness.** `DEFAULT_STALL_TIMEOUT`
  bounds how long a quiet attempt waits before the watchdog acts;
  `MAX_STALL_RESPAWNS` bounds total respawn cost; `THROTTLE_BACKOFF` and
  `THROTTLE_OUTPUT_TOKEN_FLOOR` bound a single backoff-and-retry for an attempt
  that looks throttled rather than dead. The lifecycle that consumes these is
  owned by [05 — Agent Runner](05-agent-runner.md).
- **Buffer and preview caps bound memory and output.** `LOG_BUFFER_CAP` bounds
  retained progress lines; `PREVIEW_CHARS` bounds the length of any preview the
  run emits. Neither grows with run length.

## Assumptions and open questions

**Assumptions**

- The host `Settings` port supplies override values within a sane range; the
  extension clamps `DEFAULT_CONCURRENCY` into `[2, 16]` but otherwise trusts the
  overridden values it is given.
- `available_parallelism` is reported by the host at run assembly and is at least
  1; the floor of 2 holds even when the host reports 1 or 2.
- The repository's coverage tool reports line and branch coverage per module, so
  the per-module floor in section 3 is measurable.
- The fault-injecting fakes for the Host Port traits live beside the trait
  definitions in the `host` module and are shared by the tests on every other
  module.

**Decisions**

- _One source for every number._ **This page's table is the sole place a constant
  has a concrete value; other pages reference the logical name.** A single source
  prevents two pages from drifting to different numbers for the same bound.
- _Fixed versus overridable split._ **Layout, replay, and permission constants
  are fixed; tuning constants are `Settings`-overridable.** Values that affect
  correctness or on-disk safety are not exposed to per-deployment tuning, so a
  configuration change cannot invalidate journals or loosen file permissions.
- _Coverage floor on the core, not the host module._ **85 percent line-and-branch
  on the pure core; the `host` module is excluded.** The core carries the logic
  that determinism and bounds depend on; the `host` module is trait definitions
  and fakes, where a percentage is not meaningful.
- _Rebase-and-fast-forward on the default branch._ **No merge commits; each
  change is linear and small.** A linear history keeps replay-affecting changes
  bisectable and matches the global small-change rule.
- _Sandbox-surface test is exact, not a denylist._ **The test asserts the
  registered global set equals the script-facing surface exactly.** An
  equality check catches an accidentally registered clock, RNG, or I/O symbol
  that a denylist would miss.
- _Subagent constants share the one-source table._ **`DEFAULT_SUBAGENT_DEPTH`,
  `MAX_BACKGROUND_SUBAGENTS`, `GRACE_TURNS`, and `DEFAULT_MAX_TURNS` are
  `Settings`-overridable and live only in this page's table.** The recursion,
  background-concurrency, and turn bounds are tuning, not correctness-on-disk, so
  they follow the same override and single-source rule as the workflow constants.

**Open questions**

- Whether the coverage floor should rise above 85 percent once the test corpus
  stabilizes, or stay fixed so it does not become the goal in place of the
  required determinism and guard tests.
- Whether `DEFAULT_MAX_TURNS` of 32 is the right default per subagent, or whether
  the cap should differ by `SubagentScope` so a built-in persona and a project
  persona can carry distinct turn budgets.
- Whether the Bridge contract test should run the real TypeScript adapter shell
  over a child process, or a Rust-side fake shell, when measuring the JSON-RPC
  round-trip and fault injection.
- Whether `Settings` overrides for the time-valued constants should accept
  sub-second precision, or remain whole seconds to match the spec-level unit.
- Whether the representative-script corpus for the deterministic-replay test
  should be versioned alongside `STEP_KEY_VERSION`, so a key-version bump forces a
  corpus review.
