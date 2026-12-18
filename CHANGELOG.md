# Changelog

All notable changes to `@orchesty/nodejs-ai` are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the package uses [Semantic Versioning](https://semver.org/).

After updating the package, re-run the copy/concat step from [AI-INSTRUCTIONS.md](AI-INSTRUCTIONS.md) so the materialized rules pick up the changes.

## [Unreleased]

### Changed

- `orchesty-actions.mdc` — an action is backed by a node of the type its work calls for: a connector when it calls an external API, a custom node (`ACommonNode`) when it only works with data or the worker's own storage. Needs the SDK release after 5.1.0, whose `IActionDefinition.connector` takes an `ACommonNode`.
- `orchesty-connectors.mdc`, `orchesty-project.mdc` — custom nodes cover the worker's own storage and can back an action.

## [1.2.0] - 2026-12-13

Covers `@orchesty/nodejs-sdk` up to 5.1.0.

### Added

- `orchesty-cache.mdc` — connector cache (`getCachePolicy()`, SDK >= 5.1.0): which connectors to cache, key and namespace, refresh variants, invalidation from write connectors, negative results, stale-if-error, encryption, `CACHE_DSN` storage and testing.
- `orchesty-connectors.mdc`, `orchesty-project.mdc`, `orchesty-testing.mdc` — pointers to the connector cache.

## [1.1.0] - 2026-12-04

Covers `@orchesty/nodejs-sdk` up to 5.0.16.

### Added

- `orchesty-user-interaction.mdc` — Confirm and Question nodes (`AConfirm`, `AQuestion`, SDK >= 5.0.16): asking the Pulse user for a Yes/No decision or a missing value, registration, testing, and that they act only in Pulse runs.
- `orchesty-actions.mdc` — Actions (`ActionRunner`, SDK >= 5.0.16): exposing a connector as a standalone tool for the Orchesty MCP server, definition fields, `read` / `write`, timeout, grant configuration and testing.
- `orchesty-mcp-manifest.mdc` — MCP manifest of a topology (`mcp_description`): making a topology a Pulse / MCP tool, allowed fields, supported JSON Schema keywords, interplay with Question, Confirm and Response nodes, and a manifest test.
- `orchesty-topologies.mdc`:
  - Confirm, Question and Response nodes in the node table, Confirm `yes` / `no` outputs.
  - Response node section — returning data to Pulse, MCP and `run-sync` callers, path rules and a Response node on both Confirm branches.
  - The `worker` value need not match the instance; the import lets the user map it.
- `orchesty-applications.mdc` — sync methods (`sync<Method>`, `/applications/{app}/sync/{method}`) and the `syncTrace` contract for the Trace / Pulse AI provider.
- `orchesty-project.mdc`:
  - Confirm, Question and Action in the architecture and registration.
  - Extending an application or connector from an `@orchesty/connector-*` package.
  - CustomNodes that read application settings — registered with the application.
- `orchesty-testing.mdc`:
  - `TopologyTester` for `.tplg.json` topologies (JSON since SDK 5.0.12): start node, per-node HTTP mocks, exclude list, unsupported node types.
  - `NodeTester` limits for Confirm, Question and actions.
  - Connectors and CustomNodes that load an `ApplicationInstall`: `user` / `sdk` headers, mocking the lookup and clearing the repository cache.
- `orchesty-naming.mdc` — directories, names and class suffixes for Confirm, Question and Action.
- `CHANGELOG.md`.

### Changed

- `orchesty-topologies.mdc`:
  - Every topology starts with a trigger; a webhook topology starts with a Webhook trigger that carries a `type: "webhook"` action and is named `<app>.<event>`.
  - Topology files always use the `.tplg.json` extension.
  - Icons are required only for nodes that have an application.
- `orchesty-project.mdc` — webhook topologies link the `WebhookSubscription` to the Webhook trigger node.
- `orchesty-connectors.mdc` — the audit checkpoint is also sent when `processAction` throws (SDK >= 5.0.14).
- `package.json` — description and keywords.

## [1.0.0] - 2026-05-06

### Added

- Initial AI coding rules for Orchesty Node.js workers: project, naming, connectors, applications, testing and topologies.
- `AI-INSTRUCTIONS.md` with setup for Cursor, Claude Code, Windsurf, GitHub Copilot, Cline and Aider.

[1.1.0]: https://github.com/Orchesty/orchesty-nodejs-ai/compare/9b1a9c8...v1.1.0
[1.0.0]: https://github.com/Orchesty/orchesty-nodejs-ai/commit/9b1a9c8
