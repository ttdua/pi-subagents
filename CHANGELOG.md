# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Upstream history (before this fork was split) is in `UPSTREAM_CHANGELOG.md`.
See `CONTRIBUTING.md` for the release steps.

## [Unreleased]

### Fixed

- pi no longer prints the whole upstream changelog on every startup: upstream entries (numbered above this fork's versions) moved from `CHANGELOG.md` to `UPSTREAM_CHANGELOG.md`.

## [0.4.0](https://github.com/ttdua/pi-subagents/releases/tag/v0.4.0) (2026-11-28)

Structured `ask_parent` questions for service launches. Additive: the service and record gain optional fields, and launches without the new option behave as before.
Install with `pi install git:github.com/ttdua/pi-subagents@v0.4.0`.

### Added

- `SpawnOptions.questionSchema` makes the child's `ask_parent` take `{ question, ...fields }`, validated in the child; the parent reads `structuredQuestion` from the record, `wait()` and the lifecycle events ([#23](https://github.com/ttdua/pi-subagents/issues/23)).

## [0.3.1](https://github.com/ttdua/pi-subagents/releases/tag/v0.3.1) (2026-11-27)

Bug fix. The public service and types are unchanged.
Install with `pi install git:github.com/ttdua/pi-subagents@v0.3.1`.

### Fixed

- Built-in agents keep `source: "builtin"` when `pi-subagents` is itself one of pi's configured packages; its own `agents/` directory is no longer loaded a second time as `package`. Configured packages are also deduplicated by canonical root ([#20](https://github.com/ttdua/pi-subagents/issues/20), [#21](https://github.com/ttdua/pi-subagents/pull/21)).

## [0.3.0](https://github.com/ttdua/pi-subagents/releases/tag/v0.3.0) (2026-11-24)

Subagent viewers inside Herdr. Additive: outside Herdr nothing changes, and the public service and types are unchanged.
Install with `pi install git:github.com/ttdua/pi-subagents@v0.3.0`.

### Added

- Herdr viewer column: inside Herdr, each subagent gets a read-only viewer in a column right of Pi (at most 4, overflow in the sidebar under Pi; finished viewers are hidden). `/subagents:sessions` focuses a running agent's viewer or opens a finished one as a popup, and falls back to the in-TUI pane. The fleet list's `Enter` is unchanged ([#17](https://github.com/ttdua/pi-subagents/pull/17), [ADR 0015](docs/decisions/0015-subagent-viewers-in-a-herdr-column.md)).
- Herdr viewers render like `/subagents:sessions` (markdown, tool renderers including extension tools, streaming) instead of plain text, with scroll keys and mouse wheel and the run status in the footer. Pi renders and sends frames over a private Unix socket ([#18](https://github.com/ttdua/pi-subagents/pull/18), [ADR 0016](docs/decisions/0016-herdr-viewer-renders-in-pi.md)).

## [0.2.0](https://github.com/ttdua/pi-subagents/releases/tag/v0.2.0) (2026-11-22)

A launch policy can raise a launch's turn limit. Additive: existing policies and consumers are unaffected.
Install with `pi install git:github.com/ttdua/pi-subagents@v0.2.0`.

### Added

- `LaunchRequest.requested.maxTurns`: the turn limit the launch runs with if the policy changes nothing; absent for an unlimited launch ([#14](https://github.com/ttdua/pi-subagents/pull/14)).
- `LaunchAdjustment.maxTurns`: raise-only. Applied only above `requested.maxTurns`; dropped with a debug note when it is equal or lower, when the launch has no limit, or when the agent locks `max_turns`. A value that is not a positive integer makes the adjustment malformed, and the launch fails open. The raised limit is the session's limit, so resumes keep it ([#14](https://github.com/ttdua/pi-subagents/pull/14)).

## [0.1.1](https://github.com/ttdua/pi-subagents/releases/tag/v0.1.1) (2026-11-20)

Repository and release tooling; no runtime or public type changes.
Install with `pi install git:github.com/ttdua/pi-subagents@v0.1.1`.

### Changed

- Remaining `@gotgenes/pi-subagents` references in comments, generated declarations and docs now name `@ttdua/pi-subagents`; `SERVICE_KEY` keeps the upstream name ([#9](https://github.com/ttdua/pi-subagents/pull/9)).
- Behaviour specs live in `openspec/specs/` (OpenSpec, `superspec` schema) ([#11](https://github.com/ttdua/pi-subagents/pull/11)).
- The package no longer ships upstream plans, retros and phase history ([#10](https://github.com/ttdua/pi-subagents/pull/10)).

### Added

- Release check: `bun run test` fails when the `package.json` version, the newest changelog entry and the README install pin drift apart. `CONTRIBUTING.md` lists the release steps; pushing a `v*` tag creates the GitHub release ([#12](https://github.com/ttdua/pi-subagents/pull/12)).
- `packageManager: bun@1.4.4` and `engines.bun` ([#12](https://github.com/ttdua/pi-subagents/pull/12)).
- `test/upstream.test.ts` fails on upstream files edited without a row in `UPSTREAM.md`; `scripts/sync-upstream.sh` syncs a newer upstream release ([#8](https://github.com/ttdua/pi-subagents/pull/8)).

### Fixed

- Biome lint errors; CI runs `lint` and `lint:md` ([#7](https://github.com/ttdua/pi-subagents/pull/7), [#10](https://github.com/ttdua/pi-subagents/pull/10)).
- CI actions run on Node.js 24 (`actions/checkout@v7`, `actions/setup-node@v7`) ([#12](https://github.com/ttdua/pi-subagents/pull/12)).

## [0.1.0](https://github.com/ttdua/pi-subagents/releases/tag/v0.1.0) (2026-11-19)

First release of `@ttdua/pi-subagents`, a fork of `@gotgenes/pi-subagents` 25.0.5 split out of `ttdua/pi-jev-pilot`. Versions restart at 0.1.0.
Install with `pi install git:github.com/ttdua/pi-subagents@v0.1.0`. See the README's "Fork changes" and `UPSTREAM.md`.

### Migration: `context: fresh | fork`

A subagent's context is now one setting, `context`, with the values `fresh` (default) and `fork`.
The old names still work for one minor release, print a warning naming the replacement, and are then removed.
See [ADR 0014](docs/decisions/0014-subagent-context-is-fresh-or-fork.md).

| Old name | Replacement |
| --- | --- |
| `prompt_mode` (frontmatter) | None; ignored. A fresh child gets Pi's own prompt with the agent body as the last section. |
| `inherit_context` (frontmatter) | `context: fork` (`false` is `context: fresh`) |
| `inherit_context` (`subagent` tool parameter) | `context: "fork"`; if both are given, `context` wins and the alias still warns |
| `locked: inherit_context` | `locked: context` |
| `inheritContext` (`SubagentsService.spawn` option) | `context: "fork"`; if both are given, `context` wins and the alias still warns |
| `subagents.forkedLaunch` (jev config) | `subagents.forkLaunch`; a file with both keys is invalid |
| `promptInheritance` setting | None; kept in the file, otherwise ignored |

Behaviour changes:

- A `fresh` child no longer inherits a cut of the parent's prompt. A "parent twin" agent is now an ordinary fresh agent; use `context: fork` to reuse the parent's context.
- A `fork` clones the parent's live conversation under the parent's prompt and tool declarations; it can call only tools a fresh child of the same agent would have and the parent has, and cannot start subagents.
- The display label `twin` is gone; a fork shows `fork`, a fork that fell back shows `fork → fresh`.
