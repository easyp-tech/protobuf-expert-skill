# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [v1.1.0] - 2026-12-19

Targets EasyP v1 (verified against EasyP `v1.2.0` and `main` @ `4c67c9c`).

### Added

- Documented `easyp build` (`v1.2.0`): producer `FileDescriptorSet` export (`binpb`/`json`/`txtpb`, `--compression none|gzip`, `-o -`, `--exclude-imports`, `--exclude-source-info`, `--path`, `--package`, `--dir`, `--frozen`).
- Documented `easyp lsp` (`v1.1.0`): built-in Protocol Buffers Language Server (LSP 3.17) over `--stdio` with `--config` support, live compile/lint diagnostics, navigation, completion, rename, formatting, and quick fixes.
- Documented remote plugin environment variables `EASYP_REMOTE_TIMEOUT` (default `120s` for `GenerateCode`, `30s` for `Plugins` lookup) and `EASYP_TOKEN` (`authorization: Bearer <token>` over TLS or loopback only; blocked on plaintext non-loopback `http://`; mTLS unsupported), plus `EASYP_PROXY`.
- Documented the 6th BSR compatibility snapshot (`buf.build/temporalio/nexus-annotations` → `github.com/nexus-rpc/nexus-proto-annotations` `v0.1.0`), `buf.build/bufbuild/protovalidate` bumped to `v1.3.0`, and `resolution: unresolved` warnings for unknown BSR modules.

### Changed

- Updated `easyp.gen.yaml` v1 references and templates for the top-level `inputs` (`modules`, `paths`, `packages`), top-level `managed` (`enabled`, `go.package_prefix`, `disable`, `override`), and `plugins` layout, including automatic `managed.enabled` activation when `override` rules are declared.
- Updated `protobuf.lock` reference for string `version: v1` (unified with `easyp.yaml` and `easyp.gen.yaml`).
- Documented `easyp migrate` automatic `plugins.beta.easyp.tech` host rewrite, latest-semver resolution for unpinned remote plugins under `--resolve-lock`, and canonical linter preset folding, plus `easyp init` `--root`, Git default-branch `baseline`, stdout summary, and legacy v0 protection.
- Updated major-version, tag, and commit-ordering rules for EasyP `main`: unsuffixed module identities accept any semantic major (`v2.26.0`, `v2.0.0+build.1`); `/vN` is optional for parallel major lines and must match `N` when present (`/v0`, `/v1`, `/v01`, `/v2.0` remain invalid); `+incompatible` stays valid for pre-native `v2+` without bypassing native `protobuf.mod` and is no longer added by `easyp get`.
- Documented numeric unprefixed Git tags (`0.0.326` and peeled `0.0.326^{}` → `v0.0.326`, preferring `v`-prefixed on the same commit and erroring on divergence), exact non-`+incompatible` short SemVer tags (`v1`, `v1.2`), and UTC committer-date ordering for untagged full commits (including normalized legacy pseudo-versions) with zero-network cached `parent`-header tie-breaking (`--depth=1` safe).
- Documented `easyp migrate` hardening: omitted `directory.root` / `git_selection` handling, ignoring unused legacy `version`/`name` keys, skipping gitlink submodules (`160000`), and strict `CommitTime` lock validation so migrated locks pass `--frozen`.
- Updated installation, CI/CD, and migration references for GA `v1.2.0` (removing obsolete pre-GA nightly instructions, `v1.0.0` `--root proto` lint workarounds, and Docker `PATH` workarounds).

## [v1.0.0] - 2026-12-04

Targets EasyP v1 (verified against EasyP `main` @ `1fc28b0`, pre-`v1.0.0` GA contract).

### Added

- `references/migration-v0-to-v1.md` — a v0 → v1 migration procedure built around `easyp migrate`:
  - inventory, including nested configs and named `*.easyp.yaml` / `*.easyp.gen.yaml` profiles;
  - v0 baseline;
  - choosing the module identity;
  - preview, and a table of migrate errors with their fixes;
  - a dependency re-resolution fallback;
  - apply, then verification with a generated-code parity check;
  - behaviour changes, CI updates, rollback;
  - full key mapping.
- Step 0 in `SKILL.md`: detect v0 / v1.0-rc / v1 / buf before giving advice.
- v1 starters:
  - `easyp.gen-go-grpc.yaml`
  - `easyp.gen-remote.yaml` (using production `plugins.easyp.tech`)
  - `protobuf-example.mod`
- Documented 44 lint rules (`MINIMAL` 5 including `PACKAGE_NO_IMPORT_CYCLE`, `BASIC` 22 including `SYNTAX_SPECIFIED` and `FIELD_NOT_REQUIRED`, `STANDARD` 8, `COMMENTS` 7, `UNARY_RPC` 2), command-local `--config` and named `*.easyp.yaml` / `*.easyp.gen.yaml` profiles, standardized Unix exit codes (`0` / `1` / `2` / `130`), `EASYP_GIT_TIMEOUT`, and v1 `breaking` support for v0 baselines with `easyp.lock`.

### Changed

- All references rewritten for the v1 file model (`protobuf.mod`, `protobuf.lock`, `easyp.yaml`, `easyp.gen.yaml`):
  - commands: `get`, `mod tidy`, `migrate`, `--frozen`; command-local `--config` (replacing global `--cfg` / `EASYP_CFG`); `generate --project/--all/--config` instead of `-p/-r`;
  - lint presets (`NONE` 0 → `MINIMAL` 5 → `BASIC` 27 → `STANDARD` 35 → `COMMENTS` 42) and breaking profiles;
  - CI and installation covering both pre-GA (`@main` / `v1.0.0-nightly.20261014.1`) and `v1.0.0` GA.
- Starter policies `easyp-minimal.yaml`, `easyp-go-grpc.yaml`, `easyp-strict.yaml` now use the v1 syntax.

### Fixed

- Lint groups were documented as cumulative in v0. They are disjoint: v0 `use: [DEFAULT]` enabled 8 rules, not 35. v1 presets are cumulative.
- The inline suppression syntax was documented as `// easyp:off` / `// easyp:on`. That form is invalid; it is a hard error in v1. Use `// easyp:disable RULE` / `// easyp:enable RULE` (standalone closing `// easyp:enable` comments at EOF and before closing braces are retained).
- `ENUM_ZERO_VALUE_SUFFIX` default was documented as `_UNSPECIFIED` (with the v0 key); EasyP defaults to `NONE`, so `linters.settings.ENUM_ZERO_VALUE_SUFFIX.suffix: _UNSPECIFIED` must be set explicitly for Google/buf style. Documented `--root proto` for `easyp lint` with subdirectory `roots` and `--path proto` for `easyp breaking` against nested v0 baselines.

## [v0.1.0] - 2026-03-30

### Added

- `protobuf-expert-skill` — Protocol Buffers expert with deep EasyP CLI knowledge
- References: CLI commands, lint rules (42 rules, 5 groups), breaking checks, config reference, protobuf best practices
- References: installation guide, migration from buf.build, troubleshooting, CI/CD integration
- Starter configs: `easyp-minimal.yaml`, `easyp-go-grpc.yaml`, `easyp-strict.yaml`

[v1.1.0]: https://github.com/easyp-tech/protobuf-expert-skill/releases/tag/v1.1.0
[v1.0.0]: https://github.com/easyp-tech/protobuf-expert-skill/releases/tag/v1.0.0
[v0.1.0]: https://github.com/easyp-tech/protobuf-expert-skill/releases/tag/v0.1.0
