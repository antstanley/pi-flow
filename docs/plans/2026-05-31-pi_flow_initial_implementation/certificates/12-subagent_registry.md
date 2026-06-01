# Done Certificate — Task 12: Subagent definitions, registry, allowlist, and recursion guards

**Task:** [12-subagent_registry.md](../12-subagent_registry.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 12. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 12) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** A `SubagentDefinition` parses; the registry resolves Project>User>Builtin case-insensitively; `resolved_tools` excludes the orchestration tools; the depth and ancestry-cycle guards hold.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** The prior surfaces this task extends must not regress: task 03's canonical types (`SubagentDefinition`, `SubagentRequest`, `SubagentScope`, `ContextMode`, `IsolationMode`/`IsolationBackend`, and their enums) continue to serde-round-trip and validate against `canonical-types.schema.json`; task 02's named constants (`DEFAULT_SUBAGENT_DEPTH`, `DEFAULT_MAX_TURNS`) remain the single source of every bound this task references; task 04's `SubagentSpawner`/`Settings` port shapes and the `SubagentRequest` fields (`resolved_tools`, `context_mode`, isolation) are populated rather than redefined. Task 12 introduces the new `core/src/subagents/` module; no prior task calls into it.

## Obligations

- **O1 — A file parses to a `SubagentDefinition` only when frontmatter carries both `name` and `description`; enum fields reject unknown variants; defaults apply.**
  - *Claim:* the markdown/YAML-frontmatter parser splits frontmatter from body and yields a `SubagentDefinition` iff the frontmatter carries both `name` and `description`; a file missing either field is rejected (not parsed to a definition); enum-typed fields (`thinking`, `prompt_mode`, `context`, `isolation`, `memory`) reject unknown variants with a typed error; omitted optional fields take the spec-page-13 defaults (`prompt_mode=replace`, `context=fresh`, `isolation=none`, `enabled=true`, `run_in_background=false`, `memory=none`, `max_turns=DEFAULT_MAX_TURNS`, `tools`=all built-in, `disallowed_tools`=empty).
  - *Evidence to collect:* read the `SubagentDefinition` struct and the frontmatter parser under `core/src/subagents/` and confirm the entity shape matches [13-subagents.md](../../../pi-flow/specs/13-subagents.md) §Field table and the `canonical-types.schema.json` `$def`. Run `cargo test` and confirm the named parser tests: (a) a fixture with both `name` and `description` parses; (b) a fixture missing `name`, and a fixture missing `description`, each fail to produce a definition; (c) a fixture with an out-of-set enum value (e.g. `context: sideways`) is rejected with a typed error; (d) a minimal fixture omitting all optional fields yields the documented defaults.
  - *Checks:* resolution — confirm the default for `max_turns` resolves to task 02's `DEFAULT_MAX_TURNS` by name (no inline literal) and that the body becomes the system prompt per `prompt_mode`.
  - *Status:* ☐ unverified

- **O2 — A name colliding across scopes resolves Project>User>Builtin, case-insensitively; disabled definitions are excluded; a file edit is seen on the next invocation.**
  - *Claim:* discovery scans built-in, user, and project dirs, skips-and-records invalid files, and excludes `enabled:false` definitions; the `SubagentRegistry` resolves a name case-insensitively, tags each entry with `SubagentScope` + `source_path`, and on a cross-scope `name` collision keeps the highest-precedence scope (Project > User > Builtin); enumeration exposes `name` + `description` for enabled entries only; the registry is rebuilt per invocation so a file edit takes effect on the next call (hot reload).
  - *Evidence to collect:* read the discovery and `SubagentRegistry` code under `core/src/subagents/`. Run `cargo test` and confirm the named tests over fixtures: (a) the same `name` present in builtin/user/project resolves to the Project entry, and a mixed-case query resolves the same entry; (b) an `enabled:false` fixture is absent from both `resolve` and `enumerate`; (c) an invalid (missing-field) fixture is skipped and recorded as a diagnostic rather than aborting the scan; (d) a hot-reload test that mutates a fixture between two `rebuild`/invocation cycles and observes the changed result on the second.
  - *Checks:* resolution — confirm `resolve` lower-cases (or otherwise case-folds) the lookup key and the stored `name` consistently, so the case-insensitive match is symmetric; confirm precedence ordering is Project>User>Builtin and not the scan order.
  - *Status:* ☐ unverified

- **O3 — `resolved_tools` equals `(tools-or-all) ∪ extension-tools − disallowed − {RunWorkflow, Agent}` in every case; delegation past `DEFAULT_SUBAGENT_DEPTH` and any ancestry cycle are refused with a typed error.**
  - *Claim:* tool-allowlist resolution computes `resolved_tools` once as `(tools named by the definition, or all built-in tools if omitted) ∪ selected extension tools − disallowed_tools − {RunWorkflow, Agent}`, with `disallowed_tools` applied after the union and the two orchestration tools always removed; the computed set is written onto the `SubagentRequest`; `context` maps to `ContextMode` (Fresh/Fork) and `isolation` to `IsolationMode` (none/worktree/jj_workspace) onto the request; the depth guard refuses delegation past `DEFAULT_SUBAGENT_DEPTH` and the ancestry-cycle check refuses a target already in the caller's ancestry chain, both with a typed error, and the cycle/depth checks engage only when the Agent tool is granted.
  - *Evidence to collect:* read the allowlist-resolution, context/isolation mapping, and recursion-guard code under `core/src/subagents/`. Run `cargo test` and confirm the named tests: (a) the spec page-13 annotated example (`tools:[Read,Grep,Bash]`, `disallowed_tools:[Bash]`) yields `{Read, Grep}`; (b) an omitted-`tools` case yields all built-in tools minus disallowed minus `{RunWorkflow, Agent}`; (c) a case where `tools` itself lists `RunWorkflow`/`Agent` still excludes them; (d) `context:fresh|fork` map to `ContextMode::Fresh|Fork` and `isolation:none|worktree|jj_workspace` map to `IsolationMode::None|Workspace(GitWorktree)|Workspace(JjWorkspace)` on the `SubagentRequest`; (e) a delegation at depth `DEFAULT_SUBAGENT_DEPTH+1` is refused with a typed error; (f) a delegation whose target appears in the ancestry chain is refused with a typed error; (g) the depth/cycle guards are inert when the Agent tool is not in `resolved_tools`.
  - *Checks:* resolution — confirm `RunWorkflow` and `Agent` are always subtracted last regardless of `tools`/`disallowed_tools`, and that the depth bound reads task 02's `DEFAULT_SUBAGENT_DEPTH` by name (no inline literal). Trace the annotated-example input through allowlist resolution and confirm the output set equals `{Read, Grep}`.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the task satisfies the repo baseline: clean stable-Rust build with zero warnings; `#![forbid(unsafe_code)]` holds; typed errors with no `unwrap`/`expect`/`panic` on library paths; every new bound is a named constant (the depth bound and turn default read task 02 constants by name, no inline literals); public functions assert pre/postconditions over positive and negative space.
  - *Evidence to collect:* run `cargo test` (all pass), `cargo fmt --check` (clean), and `cargo clippy --all-targets --all-features -D warnings` (no warnings). Confirm `#![forbid(unsafe_code)]` holds for the crate and that `core/src/subagents/` carries no `unwrap`/`expect`/`panic!` on non-test library paths. Confirm the depth/turn bounds reference task 02's `DEFAULT_SUBAGENT_DEPTH`/`DEFAULT_MAX_TURNS` by name with no competing inline literal.
  - *Status:* ☐ unverified

- **O5 — A reviewer runs the parse/precedence/hot-reload, allowlist set-formula, and depth/cycle tests over fixtures and sees each behaviour (Reviewable).**
  - *Claim:* a reviewer can run the parse, precedence, hot-reload, allowlist set-formula, and depth/cycle tests over the fixtures and observe each behaviour pass.
  - *Evidence to collect:* run `cargo test` for the subagents module test set and observe: the parse tests (valid/invalid frontmatter, default application, enum rejection), the precedence + case-insensitive + disabled-exclusion + hot-reload tests, the allowlist set-formula tests (including the page-13 `{Read, Grep}` example), and the depth-guard and ancestry-cycle refusal tests all pass.
  - *Status:* ☐ unverified

## Regression check

- **Task 03 (canonical domain types).** Trace: after the registry references and populates them, `SubagentDefinition`, `SubagentRequest` (`resolved_tools`, `context_mode`, isolation), `SubagentScope`, `ContextMode`, and `IsolationMode`/`IsolationBackend` still serde-round-trip and validate against `canonical-types.schema.json`, with unknown-field and bad-enum rejection unchanged. ☐ (PRESERVED / REGRESSION)
- **Task 02 (named constants).** Trace: the depth guard and `max_turns` default still resolve through task 02's `DEFAULT_SUBAGENT_DEPTH`/`DEFAULT_MAX_TURNS` by name; this task introduces no competing inline literal for either bound. ☐ (PRESERVED / REGRESSION)
- **Task 04 (host port + fakes).** Trace: the `SubagentRequest` fields this task writes (`resolved_tools`, `context_mode`, isolation) match the shapes the `SubagentSpawner` port consumes, and the `Settings` accessor used for any overridable field still falls back to its task 02 default; the port signatures are unchanged. ☐ (PRESERVED / REGRESSION)

## Residue

- Live subagent spawning, the watchdog (nudge/stall/throttle/respawn), the cached-prefix replay, and isolation realization are the runner's job (tasks 13/14) and the `WorkspaceIsolator` adapter's; this task maps `isolation`→`IsolationMode` onto the request but does not create or clean up working copies.
- The Agent tool surface (CRUD, doctor diagnostics output, background FIFO, single/parallel/chain) is task 21; this task supplies the registry and guards it consumes, not the tool contract.
- The spec's open questions for page 13 (a third skills/extensions exclusion mode; whether `memory:local` requires non-`None` isolation) are deferred and not exercised here.
- The 85% core-coverage floor is a task 25 gate, not asserted here.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
