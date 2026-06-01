# Task 12 — Subagent definitions, registry, allowlist, and recursion guards

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/12-subagent_registry.md](certificates/12-subagent_registry.md)

**Implements:** [13-subagents.md](../../pi-flow/specs/13-subagents.md) (definition format, discovery and precedence, registry, allowlist resolution, context/isolation mapping, recursion bound)
**Depends on:** 02, 03, 04
**Produces:** a `SubagentDefinition` parses; the registry resolves Project>User>Builtin case-insensitively; `resolved_tools` excludes orchestration tools; depth and ancestry-cycle guards hold.
**Pointers:** `core/src/subagents/`.

## Steps

- [ ] Define the `SubagentDefinition` struct and a markdown/YAML-frontmatter parser splitting frontmatter from the body, applying defaults, and requiring both `name` and `description`.
- [ ] Implement discovery across built-in/user/project dirs, skipping-and-recording invalid files, excluding disabled definitions, re-scanning per invocation (hot reload).
- [ ] Build the `SubagentRegistry` (resolve case-insensitive, enumerate name+description for enabled entries, rebuild per invocation), tagging `SubagentScope` + `source_path` with Project>User>Builtin precedence.
- [ ] Implement tool-allowlist resolution: `(tools or all built-in) ∪ extension tools − disallowed_tools − {RunWorkflow, Agent}`, computed once.
- [ ] Map `context` → `ContextMode` (Fresh/Fork) and `isolation` → `IsolationMode` (none/worktree/jj_workspace) onto the `SubagentRequest` fields.
- [ ] Implement the depth guard (`DEFAULT_SUBAGENT_DEPTH`) and the ancestry-cycle check (only when the Agent tool is granted).

## Definition of done

- [ ] A file parses to a `SubagentDefinition` only when frontmatter carries both `name` and `description`; enum fields reject unknown variants; defaults apply.
- [ ] A name colliding across scopes resolves Project>User>Builtin, case-insensitively; disabled definitions are excluded; a file edit is seen on the next invocation.
- [ ] `resolved_tools` equals `(tools-or-all) ∪ extension-tools − disallowed − {RunWorkflow, Agent}` in every case; delegation past `DEFAULT_SUBAGENT_DEPTH` and any ancestry cycle are refused with a typed error.
- [ ] Meets the repo definition of done — clean stable-Rust build with zero warnings, `cargo fmt --check` and `cargo clippy --all-targets --all-features -D warnings` pass, `#![forbid(unsafe_code)]` holds, typed errors with no `unwrap`/`expect`/`panic` on library paths, every new bound is a named constant, and public functions assert pre/postconditions over positive and negative space (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer runs the parse/precedence/hot-reload, allowlist set-formula, and depth/cycle tests over fixtures and sees each behaviour.
