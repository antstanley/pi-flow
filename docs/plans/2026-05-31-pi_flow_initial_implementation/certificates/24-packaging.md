# Done Certificate — Task 24: Packaging, built-in definitions, and install

**Task:** [24-packaging.md](../24-packaging.md) · **Plan:** [plan.md](../plan.md)
**State:** Authored 2026-06-01 — unverified

> This certificate is a verification protocol for Task 24. A validating agent discharges it:
> for each obligation, collect the named evidence, run the named checks, set the Status, then
> derive the Conclusion by the rubric below. Do not mark an obligation SATISFIED without its
> evidence; do not record DONE with any non-SATISFIED obligation.

## Definition

DONE(Task 24) ≡ every obligation O1…O5 below holds, each backed by the evidence the obligation
names (a file location, a test result, or an execution trace) — not by assertion.

## Premises

- **P1 — Goal.** The Pi package (manifest, `dist/extension.js`, per-target core binary, built-in `agents/`) installs and loads with no install-time build, and constant overrides resolve through layered settings.
- **P2 — Obligations.** Done iff O1…O5 all hold. One Oi per Definition-of-done item, in DoD order; O5 is the Reviewable item.
- **P3 — Invariants.** The prior surfaces this task assembles must not regress: task 23's shell (`shell/src/`) still spawns the core, negotiates the handshake, and registers the two tools + command when loaded via the manifest factory; task 12's `SubagentRegistry` (`core/src/subagents/`) still resolves Project>User>Builtin case-insensitively with per-invocation hot reload when fed the package `agents/` tier; task 02's named constants remain the single source of every default that a `Settings` override layers over. Task 24 introduces the package root (manifest, `dist/`, `bin/`, `agents/`); it composes these prior modules rather than redefining them.

## Obligations

- **O1 — The package installs into Pi and loads the shell via the manifest factory; the correct per-target core binary is present and selectable with no install-time build step.**
  - *Claim:* the Pi package manifest declares the compiled shell module as the default-export factory entry plus name/version metadata; installing the package and loading it calls that factory with an `ExtensionAPI`; the package ships a prebuilt `bin/dw-core-<target>` per supported platform and the shell selects the binary matching the host target at activation; no build step runs at install time.
  - *Evidence to collect:* read the Pi package manifest at the package root and confirm it names `dist/extension.js` as the default-export factory entry with package name/version, matching [14-pi-integration-and-packaging.md](../../../pi-flow/specs/14-pi-integration-and-packaging.md) §Packaging and install. Confirm `dist/extension.js` (the compiled shell) and `bin/dw-core-<target>` for each declared target are present in the package tree. Run the package's test command and confirm the named install/load test: a package installed into Pi (or its fake) loads the shell via the manifest factory, and the per-target binary selection picks the binary for the host target. Confirm no compile/build of the core or shell is triggered by install.
  - *Checks:* resolution — confirm the target-selection logic reads the host target and resolves to the present `bin/dw-core-<target>` file (no fall-through to a build), and that the factory entry path in the manifest matches the emitted `dist/extension.js`.
  - *Status:* ☐ unverified

- **O2 — Built-in definitions are discoverable as the lowest precedence tier and resolve Project>User>Builtin with per-invocation hot reload.**
  - *Claim:* built-in `SubagentDefinition` markdown files ship under the package `agents/` directory and are wired into discovery as the lowest precedence tier; discovery precedence is package built-in → user → project, resolving Project>User>Builtin on a name collision; each discovered entry is tagged with its `SubagentScope` (Builtin for the package tier); definitions are re-scanned per invocation so an edit to any tier is seen on the next invocation (hot reload).
  - *Evidence to collect:* read the discovery-wiring code (the path that feeds the package `agents/` directory into the registry) and the built-in `agents/` markdown files in the package tree; confirm the built-in tier is registered as `SubagentScope::Builtin` and at lowest precedence per [14-pi-integration-and-packaging.md](../../../pi-flow/specs/14-pi-integration-and-packaging.md) §Discovery and configuration and [12-subagent_registry.md](../12-subagent_registry.md). Run the package's test command and confirm the named tests: (a) a built-in definition is discoverable and resolves when no user/project entry shadows it; (b) a name present in built-in and project resolves to the project entry, and built-in/user resolves to user (Project>User>Builtin); (c) an edit to a definition file is seen on the next invocation (hot reload).
  - *Checks:* resolution — confirm the package `agents/` directory is supplied as the Builtin tier into task 12's `SubagentRegistry` (not a parallel re-implementation) and that the precedence order is Project>User>Builtin, not scan order.
  - *Status:* ☐ unverified

- **O3 — A project override beats a user override field-by-field; an absent value falls back to the page-12 default; the settings-block schema is declared.**
  - *Claim:* constant-override loading reads the extension's configuration block through the layered `Settings` adapter — global (user) settings deep-merged with project settings — applying project-over-user field by field; a field absent from both layers falls back to the page-12 default for that constant (`DEFAULT_SUBAGENT_DEPTH`, `MAX_BACKGROUND_SUBAGENTS`, `GRACE_TURNS`, `DEFAULT_MAX_TURNS`, and the existing workflow constants); the package manifest declares the extension's settings-block schema.
  - *Evidence to collect:* read the constant-override loading path (the `Settings`-block reader) and confirm the deep-merge + field-by-field project-over-user behaviour, and read the settings-block schema declaration in the package manifest, against [14-pi-integration-and-packaging.md](../../../pi-flow/specs/14-pi-integration-and-packaging.md) §Settings layering and the page-12 default table. Run the package's test command and confirm the named tests: (a) a field set in both user and project layers resolves to the project value, with sibling fields from the user layer preserved (field-by-field merge, not whole-object replacement); (b) a constant absent from both layers resolves to its page-12 default (e.g. `DEFAULT_MAX_TURNS` = 32, `DEFAULT_SUBAGENT_DEPTH` = 2) by name; (c) the declared settings-block schema accepts a valid override block and rejects a malformed one.
  - *Checks:* resolution — confirm the fallback for each overridable constant resolves to task 02's named constant (the page-12 default), with no competing inline literal in the override path; confirm the merge is field-by-field (project field overrides the matching user field) rather than a coarse project-replaces-user.
  - *Status:* ☐ unverified

- **O4 — Meets the repo definition of done.**
  - *Claim:* the package satisfies the project baseline for the TypeScript-shell and packaging surface: it builds and lints clean with the project's gates; the tree carries no generated artifacts or secrets beyond the declared prebuilt `bin/dw-core-<target>` binary; and the install, discovery, and override paths are covered by tests.
  - *Evidence to collect:* run the project's lint command (clean), the project's format/style check (clean), the project's type-check command (clean), and the project's test command (all pass) for the package/shell — the TypeScript-shell gates, not the Rust `cargo` gates. Confirm the package tree contains no committed generated artifacts or secrets beyond the declared `bin/dw-core-<target>` prebuilt binary (e.g. `dist/extension.js` is the one declared build output, and there is no stray build cache, credential, or env file). Confirm the install (O1), discovery (O2), and override (O3) paths each have at least one covering test in the suite. Cross-reference the [plan.md](../plan.md) baseline.
  - *Status:* ☐ unverified

- **O5 — A reviewer installs the package into a Pi instance (or its fake), loads the extension, and sees the three surfaces, a built-in definition resolved, and a project-over-user constant override applied (Reviewable).**
  - *Claim:* a reviewer can install the package into a Pi instance (or its fake), load the extension, and observe the three registered surfaces (`RunWorkflow` tool, `RunWorkflow` command, `Agent` tool), a built-in `SubagentDefinition` resolved from the package `agents/` tier, and a project-over-user constant override taking effect.
  - *Evidence to collect:* install the package into a Pi instance or the SDK fake, load the extension via the manifest factory, and observe: (a) the three surfaces register (the two tools + the command); (b) a built-in definition from the package `agents/` directory resolves through the registry when not shadowed; (c) with a constant set in both the user and project settings layers, the resolved value is the project value (project-over-user). Run the package's test/demo command that exercises this end-to-end against the Pi SDK fake and confirm each observation.
  - *Status:* ☐ unverified

## Regression check

- **Task 23 (TypeScript adapter shell).** Trace: when loaded through the package manifest factory, the shell still runs `startCore` (per-target binary select + handshake), registers the two tools + command, and holds `BridgeTransport`; packaging composes `dist/extension.js` from the shell without changing its activation behaviour or surface registration. ☐ (PRESERVED / REGRESSION)
- **Task 12 (subagent registry).** Trace: feeding the package `agents/` directory in as the Builtin tier, the `SubagentRegistry` still resolves Project>User>Builtin case-insensitively, excludes disabled definitions, and rebuilds per invocation (hot reload); the package adds the Builtin source path without altering precedence or resolution semantics. ☐ (PRESERVED / REGRESSION)
- **Task 02 (named constants).** Trace: every constant the override path layers (`DEFAULT_SUBAGENT_DEPTH`, `MAX_BACKGROUND_SUBAGENTS`, `GRACE_TURNS`, `DEFAULT_MAX_TURNS`, and the existing workflow constants) still falls back to its task 02 / page-12 default by name when no `Settings` override is present; this task introduces no competing inline default. ☐ (PRESERVED / REGRESSION)

## Residue

- The Bridge envelope, handshake, transport, and crash-replay (task 22) and the consolidated deterministic-replay corpus, Bridge contract tests, and the 85% coverage floor + rebase-and-fast-forward CI policy (task 25) are not asserted here; this task delivers the installable package, not the CI gate.
- The content of the built-in `SubagentDefinition` files (which agents ship as defaults) is a curation choice outside the DoD; this certificate checks only that the `agents/` tier is shipped, wired as Builtin, and lowest-precedence.
- Spec-page-14 open questions — richer Bridge capability handshake, the binary-selection order when multiple targets match a host (e.g. universal builds), and progress backpressure — are deferred and not exercised here.
- The disabled-on-activation-failure registration of the surfaces is task 23's contract; this task does not re-verify the failure path beyond confirming the manifest loads the same shell.

## Conclusion

VERDICT: ☐ (DONE | PARTIAL | NOT_DONE)
CONFIDENCE: ☐ (high | medium | low)
SUMMARY: ☐
