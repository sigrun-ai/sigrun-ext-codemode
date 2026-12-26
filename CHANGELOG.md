# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.2] - 2026-12-26

### Changed

- Every schema is built with pi-schema instead of TypeBox. pi-durable 1.5.0 dropped TypeBox for its own library, and 1.12.0's tool and published-hook contracts are typed through `JsonSchema` and validated with pi-schema's `compile`, so the host no longer carries a compatible TypeBox copy. No behaviour change: objects stay open, and the emitted JSON Schema keeps the same shape apart from pi-schema's own rendering of a literal union (`{ enum }` where TypeBox wrote an `anyOf` of consts). `typebox` is no longer a dependency.

## [0.3.1] - 2026-12-26

### Changed

- pi-durable 1.9.0 made a code-mode namespace one line of the `codemode` section (`- mcp: <description>`) instead of an `## mcp` heading, and names each tool by the identifier a script calls it by (`acme_echo`, not `acme/echo`). The namespace contract is unchanged — one static namespace on the extension, no per-server section, no refresh surface — so only the section assertions moved.
- pi-durable 1.12.0, pi-ai 1.12.0 and chord 1.12.0, with the declared peers moved to `~1.12.0` and the dev pins to `1.12.0` — the shape a 1.12.0 host requires, since its loader quarantines an extension whose declared peer excludes the running host and treats pi-durable as an EXACT host module.
- The dev toolchain moves with the family: TypeScript 7.1.2 and vitest 5.1.2.

## [0.3.0] - 2026-11-24

### Changed

- pi-durable 1.6.0 and its per-extension code-mode namespace. The
  `CodemodeNamespace` type and the `namespaces` option of
  `createCodemodeExtension` are gone: a namespace now belongs to the
  extension that brings the tools (`Extension.namespace`). ext-mcp registers
  every server's tools in one extension, so all MCP tools group under a
  single static `mcp` namespace, and each tool keeps its `<server>/<tool>`
  name for provenance. The per-server refresh machinery (the `mcp.servers`
  poll on load, run settle and settings change) existed only to keep the old
  array current, and is removed with it.
- `createCodemodeWiring` no longer takes a host and no longer returns
  `namespaces`, `ready`, `conversationCreated`, `runSettled` or
  `onSettingsChanged`: the namespace is static, so nothing needs refreshing.

## [0.1.4] - 2026-11-08
- CI: grant actions: read to the release workflow (the release-test skip lookup). No code change.

## [0.1.3] - 2026-11-07

## [0.2.1] - 2026-11-09
- CI: needs-core true (the settings rework added the `@sigrun/sigrun` file: dev dependency; the v0.2.0 tag's test job failed before publishing, so the version was never live).

## [0.2.0] - 2026-11-09

### Changed

- MCP namespaces now come from the `mcp.servers` published hook and refresh
  after settings writes; legacy `mcp.json` reading is removed.
- peer pi-durable/pi-ai/chord ~1.5.0 (requires sigrun 0.11.0).

## [0.1.1] - 2026-10-27
### Changed

- Re-released through CI trusted publishing; this version carries SLSA
  provenance. No functional change from 0.1.0.

## [Unreleased]
### Changed

- Forward-compatible with pi-durable 1.4.0 (widened peer range). No behaviour change.

## [0.1.0] - 2026-10-13
### Added
- Renamed to `@sigrun/ext-codemode` for the 0.1.0 release (repo stays
  `sigrun-ai/sigrun-ext-codemode`): published package metadata
  (`publishConfig` access/provenance), host modules moved to
  `peerDependencies` mirrored in `devDependencies` at exact `1.3.0`
  (`quickjs-wasi` remains the one runtime dependency), and a manifest
  hygiene check wired into `npm test`.
- sigrun loader-contract wrapper over pi-durable's `createCodemodeExtension`:
  a `CodemodeSandbox` pinned `timeoutMs: 300_000` / `memoryLimitBytes: 256 MiB`
  at construction, MCP-config-driven namespaces (`SIGRUN_MCP_CONFIG` →
  `~/.config/sigrun/mcp.json; snapshot semantics), and the installed-not-offered
  notice section.
- Boot canary (`scripts/canary.mjs`): wasm resolution + a real harness
  `return 1+1`, fail-loud exit 1 — the image entry pre-step.
