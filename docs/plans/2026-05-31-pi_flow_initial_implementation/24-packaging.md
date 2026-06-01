# Task 24 — Packaging, built-in definitions, and install

**Plan:** [plan.md](plan.md) · **Status:** Todo · **Certificate:** [certificates/24-packaging.md](certificates/24-packaging.md)

**Implements:** [14-pi-integration-and-packaging.md](../../pi-flow/specs/14-pi-integration-and-packaging.md) §packaging layout, §definition discovery, §install flow, §settings layering
**Depends on:** 02, 12, 23
**Produces:** the Pi package (manifest, `dist/extension.js`, per-target core binary, built-in `agents/`) installs and loads with no install-time build; constant overrides resolve through layered settings.
**Pointers:** package root — the Pi package manifest, `dist/`, `bin/`, `agents/`.

## Steps

- [ ] Build the package layout: the Pi package manifest (default-export factory entry, name/version, settings-block schema), `dist/extension.js` (the compiled shell), `bin/dw-core-<target>` per platform, and `agents/` built-in `SubagentDefinition` markdown.
- [ ] Wire definition discovery precedence (package built-in → user → project, resolving Project>User>Builtin) and per-invocation hot reload, tagging `SubagentScope`.
- [ ] Implement constant-override loading through layered `Settings` (global deep-merged with project, field-by-field project-over-user) falling back to the 12-development defaults.
- [ ] Verify install: the package loads the shell via the manifest factory, selects the correct per-target binary, and exposes built-in definitions as the lowest precedence tier.

## Definition of done

- [ ] The package installs into Pi and loads the shell via the manifest factory; the correct per-target core binary is present and selectable with no install-time build step.
- [ ] Built-in definitions are discoverable as the lowest precedence tier and resolve Project>User>Builtin with per-invocation hot reload.
- [ ] A project override beats a user override field-by-field; an absent value falls back to the page-12 default; the settings-block schema is declared.
- [ ] Meets the repo definition of done — the package builds and lints clean with the project's gates, carries no generated artifacts or secrets in the tree beyond the declared prebuilt binary, and the install/discovery/override paths are covered by tests (see [plan.md](plan.md) baseline).
- [ ] Reviewable: a reviewer installs the package into a Pi instance (or its fake), loads the extension, and sees the three surfaces, a built-in definition resolved, and a project-over-user constant override applied.
