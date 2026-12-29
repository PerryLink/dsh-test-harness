# Changelog — dsh-test-harness

## [Unreleased]

## [0.1.18] - 2026-12-29

- feat(schema): allow optional `runMeta.cordisVersion` and `runMeta.harnessCommit` to record DSH 0.4.0-rc.1 host provenance while keeping `dsh-test-drive/v1`.
- docs: refresh the current-version stamps in the README editions to `0.1.18`.

## [0.1.17] - 2026-12-27

- Compatibility: support DeepSeek Harness `0.4.0-rc.1` and Node `>=24.9.0 <25 || >=26.13.1`.

## [0.1.16] - 2026-12-24

- Compatibility: align with DeepSeek Harness 0.4.0-alpha.1 (`dsh-v0.4.0-alpha.1`); refresh devDependencies/toolchain pins, append-only peer/engines clauses, and the five-language README verification stamps.

## [0.1.15] - 2026-12-23

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.1.14] - 2026-12-22

- Repository, README brand and CLI binary renamed from `dsh-test-kit` to `dsh-test-harness`; the npm package has been `dsh-test-harness` since 0.1.13. Invoke the CLI as `dsh-test-harness`.

## [0.1.13] - 2026-12-21

- Package renamed from `@perrylink/dsh-test-kit` to bare `dsh-test-harness`; the CLI binary and repository keep the `dsh-test-kit` name. The old scoped name is deprecated.

## [0.1.12] - 2026-12-21

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.1.11] - 2026-12-18

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.4 and refresh the README verification stamps; devDependencies/toolchain pins are aligned to 0.3.0-rc.4 (engines.dsh/peers only append >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

### Fixed

- Docs: refresh the stale npm/publish status in all five READMEs (npm `latest` is `0.1.0` as of 2026-12-14, behind the local `0.1.10`; the GitHub Release `v0.1.10` is published) and add the "current version" line (`0.1.10`). No code/API change.

## [0.1.10] - 2026-12-13

### Changed

- Docs: the README image is now a **real tool-result-card screenshot** (`docs/assets/dsh-test-kit-tool-card-2026-12-13.png`), captured from the DeepSeek Harness Web UI after really running `node lib/cli.js run /tmp/cli-card-demo --dsh <dsh-shim> --no-smoke --json <out.json>` in this repository against a demo-plugin skeleton created by `dsh-dev new`, with `--dsh` pointing at the real DSH CLI of the read-only host checkout and `--no-smoke` skipping the boot smoke. The session is a host-validated v4 fixture built from the genuine command output, rendered under an isolated `DSH_HOME` and captured with Playwright; `capture.json` and `screenshots.json` record the command, selectors, assertions and sha256. The generated hero artwork remains available for old links.

## [0.1.9] - 2026-12-13

### Fixed

- Docs: removed a duplicated compatibility section and a reference to a non-existent `docs/compatibility.md` (five-language parity).

## [0.1.8] - 2026-12-13

### Changed

- Docs structure: added a "What it does not do" boundary section and a "Capability table" (question / what it checks / what it does not judge) in all five languages, placed before the compatibility section. No code/API change.

## [0.1.7] - 2026-12-13

### Changed

- Docs structure: added the canonical PerryLink family table where missing, made relative image URLs absolute (raw.githubusercontent.com), and added a compatibility section where absent. No code/API change.

## [0.1.6] - 2026-12-13

### Changed

- Image assets are now labelled as **Illustrative mockup** (frames rendered from real command output, not screenshots): README captions/alt text were corrected, and `capture.json`/`screenshots.json` record the illustrative flag. No code/API change.

## [0.1.5] - 2026-12-13

### Changed

- README language filenames switched from `README.<lang>.md` to `README-<lang>.md` so the npm package page selects `README.md` (npm takes the alphabetically last `README*` file). Five-language switch links, `package.json#files`, and packaging checks were updated accordingly. No code/API change.

## [0.1.4] - 2026-12-13

- Fixed: drop the stale `dsh.bundle.patch` declaration (`. /cordis.patch.yml` did not exist, was not in `files[]`, and made `dsh plugin add @perrylink/dsh-test-kit` fail before boot). The kit is a CLI/action package, not a DSH bundle.

## [0.1.3] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-rc.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.1.2] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-alpha.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-alpha.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.1.1] - 2026-12-05

- Compatibility: declare DeepSeek Harness 0.2.3-alpha.4 support (>=0.2.3-0 <0.3.0-0 in engines.dsh and every @deepseek-ai/dsh-* peer range) and refresh README verification stamps.

## 0.1.0 (unreleased)

First implementation of the standalone kit. The source now lives in its own
repository, `PerryLink/dsh-test-kit`. **Not published and not tagged**; npm
publication and release tags require explicit owner approval.

### Added

- `dsh-test-kit run <target>`: drives `github:`, `git+https`, `npm:`, local
  path, and `.tgz` targets through the extracted `dsh-test-drive` engine
  (install → patch check → boot smoke → uninstall → cleanup) in a throwaway
  `DSH_HOME`, and writes the frozen `schema: "dsh-test-drive/v1"` JSON record.
- `dsh-test-kit render --input <json> --out-dir <dir>`: validates the record and
  emits Markdown (PR comment) and JUnit XML; rejects placeholder/invalid JSON.
- `node:child_process` subprocess adapter (`src/subprocess.ts`) implementing the
  engine's subprocess seam outside DSH: PATH/PATHEXT resolution, scrubbed
  parent env, tail-bounded collected output, abort → tree termination.
- Composite `action.yml`: install/build kit → run with `--no-fail` → render →
  enforce `pass` (with `fail`/`unknown` always failing, `partial` opt-in).
- Standalone extraction: `src/core/` (10 engine modules) lives in this
  repository; imports are package-relative (`./core/...`), with no monorepo
  path or `@deepseek-ai/*` runtime dependency. CLI/subprocess tests moved to
  `tests/` and run with plain `npm test`.
- `.github/workflows/ci.yml`: Ubuntu/Windows on Node 22 and 24, a dedicated
  `macos-latest` job (Node 24), and a composite-action end-to-end job.
- Exit codes by verdict: 0 pass, 1 fail, 2 partial, 3 unknown.

### Fixed in P0 verification

- **Boot verdicts are honest.** `pass` now requires `smoke.status=pass` with exit 0 (or an explicitly skipped smoke from an empty task). `boot-ok` (non-zero exit) is `partial`, and `Cannot find module` / `Cannot find package` / `ERR_MODULE_NOT_FOUND` are boot-failure markers → `fail`. The `dsh-todo@0.1.0` real boot crash is no longer reported as pass.
- **Published package is self-contained.** A clean standalone checkout resolved `zod` from outside the package and emitted a 105 KB externalized bundle. The build now aliases `zod` via `import.meta.resolve`, `verify-build.mjs` fails the build unless zod is bundled, and `zod` is also declared as a dependency. `npm pack` + bare install runs.
- **Empty headless-task no longer defaults to partial.** The action's default (empty task → `--no-smoke`) yields `pass` from install/patch/uninstall; only an explicit config skip is accepted as a pass.
- **Empty/unknown matrices are failures.** Empty matrix → `unknown`, with a synthetic JUnit `empty-matrix` failure; `unknown` rows and the overall drive verdict are counted as JUnit failures.
- **CI gates** now build/typecheck/test/verify/pack the kit and run the composite action against a scripted `dsh` (default empty task must pass).

### Fixed in P2 verification

- **`render` cannot publish a green report over failed stages.** A record that
  claims `verdict: pass` while its own stages say `fail` now renders the
  stage-derived verdict (including a corrected `verdictReason`) and exits `1`
  instead of `0`. Contradictions with partial/inconclusive evidence exit `2`/`3`
  respectively. Regression test: `tests/cli.spec.ts` forges `pass` over a failed
  install and asserts exit `1` plus a `fail` report.
- **Windows JS/ESM `--dsh` entries run.** A `.js`/`.mjs`/`.cjs` executable is
  launched through `node` on Windows (direct `CreateProcess` fails with
  `EFTYPE`), so the scripted test dsh and JS-entry deployments work there.
  Aborted runs settle with `exitCode: null` on Windows too (the `taskkill /F`
  path used to surface exit `1`).
- **Cross-platform test suite is green locally.** `npm test` passes 30/30 on
  Linux and on Windows (Node 24); macOS is covered by the `macos-latest` CI
  job because no macOS hardware was available for the extraction.

### Changed in the shared engine

- Engine modules moved to `src/core/` and re-exported from their original
  paths, so the existing `dsh-test-drive` public API and tests remain valid.
- The subprocess seam is structural (`DriverSubprocessService`) instead of a
  `@deepseek-ai/*` type, and `resolveConfig` no longer imports Schemastery;
  the plugin still exports the loader-facing Schemastery `Config` schema.
- `classifyTarget` recognizes the explicit `npm:` registry form and the drive
  strips the marker before `dsh plugin add`.

### Not done (needs owner approval or a later release)

- npm publish, git tag, GitHub release, announcements (owner action).
- Batch/matrix CLI, multi-target runs, capability-credential automation.
- macOS was not available on the extraction host; the `macos-latest` CI job is
  the verification path.
