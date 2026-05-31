# Pi Flow

Design specifications for **Pi Flow**, an extension to the [Pi agent harness](https://pi.dev).

Pi Flow delivers two capabilities through one package:

- **Dynamic workflows** — a model authors a small orchestration program at runtime and hands it off; the harness runs it unattended, deterministically, and within hard resource bounds, fanning out subagents and combining their results into a single return value plus a stream of progress events.
- **Subagent development** — defining, registering, and delegating to reusable subagent personas directly, without writing a workflow.

Both capabilities share one subagent registry and one runner. The package ships as a thin **TypeScript adapter shell** (the Pi extension) over a **Rust core** engine, bridged by a line-delimited JSON-RPC channel on stdio. Workflow scripts are written in [Rhai](https://rhai.rs); only the host shell is TypeScript.

## Why

Turn-by-turn orchestration spends a model turn per step and replays differently every time. A static graph removes the per-step cost but cannot express orchestration whose shape is unknown until the data arrives. Pi Flow moves the orchestration into a program the model writes once and the harness executes without further model turns — expressing data-dependent fan-out with ordinary control flow, while remaining journaled, resumable, and replayable because the sandbox provides no clock and no randomness.

## Repository layout

This repository currently holds the design specifications only.

```
docs/
├── README.md                     Documentation index
├── specs/                        Repo-wide global specs
│   ├── architecture-principles.md
│   ├── development-guidelines.md
│   └── canonical-types.schema.json
└── pi-flow/                      Pi Flow extension specs
    ├── README.md                 Reading order
    └── specs/                    00-overview … 14-pi-integration, schema sidecar
```

Start with [`docs/README.md`](docs/README.md) for the documentation index, then
[`docs/pi-flow/specs/00-overview.md`](docs/pi-flow/specs/00-overview.md) for the
design overview.

## Status

Draft specification. No implementation yet.
