> **DEPRECATED / 已弃用（2026-12-06）**：本包保留仅为兼容；新用户请改用 [`dsh-test-drive`](https://github.com/PerryLink/dsh-test-drive)。本包已从插件列表默认隐藏。

<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness real tool-result card (DeepSeek Harness Web UI): the expanded bash call showing the genuine output of dsh-test-harness run — the genuine verdict pass output with install / config / uninstall / cleanup all pass and smoke skipped by config">

<sub>Real screenshot (2026-12-13, DSH <code>dsh-v0.3.0-rc.1</code>): the DeepSeek Harness Web UI rendering the <code>bash</code> tool-result card — the command <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> was really executed in this repository and the card shows its genuine output (the genuine verdict pass output with install / config / uninstall / cleanup all pass and smoke skipped by config); the test drive targets a demo-plugin skeleton created by <code>dsh-dev new</code>, and <code>--dsh</code> points at the real DSH CLI of the read-only host checkout. The session was built as a host-validated v4 fixture from that real output, rendered under an isolated <code>DSH_HOME</code> and captured with Playwright; the command, selectors, assertions and sha256 are recorded in <code>capture.json</code> at the repository root. The generated hero remains an illustrative asset kept under <code>docs/assets/</code> for old links.</sub>

# dsh-test-harness

Current version `0.1.19`.

**Run a DeepSeek Harness plugin's install-and-smoke check outside DeepSeek Harness.**

*Install → patch proof → keyless boot → uninstall → cleanup in a throwaway `DSH_HOME`, with the frozen `dsh-test-drive/v1` record and the Markdown/JUnit reports as the only output that counts.*

Last verified on DeepSeek Harness `dsh-v0.4.1-alpha.1` (2026-12-29).

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E24.22.3%20%7C%7C%20%3E%3D26.13.1-339933?style=flat-square&labelColor=2B3245)](#requirements)

</div>

`dsh-test-harness` is the standalone home of the extracted `dsh-test-drive` engine.
It installs a target into a throwaway `DSH_HOME` profile, verifies that the
bundle patch layer actually mounted, runs a keyless boot smoke, uninstalls the
package, cleans up every directory it owns, and writes the frozen
`dsh-test-drive/v1` JSON record plus Markdown and JUnit reports.

This repository is self-contained: `src/core/` lives here, no monorepo checkout,
no `@deepseek-ai/*` runtime import, and no DSH host process are required. The
only things a drive needs are the `dsh` CLI, pnpm, and network access for the
throwaway profile's install.

- **Starts with plain Node.** The CLI bundles `zod`; a clean checkout boots with
  `node lib/cli.js --version`.
- **Never reports success for unknown output.** Missing or invalid JSON is
  rejected; `fail`, `partial`, and `unknown` all have non-zero exit codes.
- **`boot-ok` is not `pass`.** A non-zero boot without loader-failure markers is
  `partial`; `pass` requires a real boot (`smoke.status=pass`, exit 0) or an
  explicitly skipped smoke.
- **Isolation by construction.** Throwaway `DSH_HOME`, throwaway cwd, redirected
  pnpm store; the host profile is never read or written.
- **Sanitized reports.** Token literals, URL credentials, bearer headers, and
  temp paths are redacted before any string reaches a report.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="dsh-test-harness structure: a plugin target is installed into a throwaway DSH_HOME, the dump-config patch layer is checked, a keyless headless smoke boots it, then the package is removed and the owned temp root quarantined; the frozen dsh-test-drive/v1 record drives the Markdown/JUnit reports and the pass/fail/partial/unknown verdict">
</picture>

*Structure: install → prove → record; `verdict` and the exit code are derived from `stages[]`, `render` re-folds the verdict instead of trusting the record's own claim, and the token labels inside the diagram are the real stage, flag and file names, so the same picture serves all five languages.*

<!-- automd:npm-downloads -->
> npm 累计下载量：**334**（2026-12-21 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->


### First command to try

> Run `dsh-test-harness run npm:dsh-score --dsh /path/to/dsh --json out.json` in your terminal to execute an isolated install-and-smoke check outside your real `~/.dsh`.

## Status

- **Source of truth:** this repository. The package was extracted from the
  `dsh-test-drive` monorepo into a self-contained `src/` + `src/core/` tree.
- **npm:** npm `latest` is `0.1.0` as of 2026-12-14, behind the local `0.1.15`;
  the GitHub Release `v0.1.15` is published. Until the next npm publish, build
  from source or use the GitHub Action.
- **Schema:** frozen at `schema: "dsh-test-drive/v1"`. The kit does not add
  fields, so existing scorers and dashboards keep working.
- **macOS:** verified in GitHub-hosted CI (`macos-latest`, Node 24). The
  extraction host has no macOS hardware, so the local macOS run is **BLOCKED**;
  the `macos-latest` Actions job is the authoritative macOS result.

## Requirements

| Requirement | Notes |
|---|---|
| Node.js | `^24.22.3 \|\| >=26.13.1` |
| `dsh` CLI | any `0.4.0-rc.1` / `0.4.1-alpha.1` (or legacy `0.2.x`/`0.3.x`) build providing `plugin add` and `--dump-config`; pass `--dsh <path>` or put `dsh` on `PATH` |
| Network | only for the throwaway profile's pnpm install |
| pnpm | the `dsh plugin` manager uses its own pnpm; a working registry is required |

## Install

From npm (npm `latest` is `0.1.0` as of 2026-12-14; the local source is `0.1.15`):

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

Until then, build the standalone checkout:

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

`lib/cli.js` is a single self-contained ESM entry (zod bundled); the build fails
if zod is externalized or the frozen schema string is missing.

## Quick start

```sh
# A GitHub ref (the checkout/pack path plugin authors actually ship)
dsh-test-harness run github:owner/repo#<sha> --dsh /path/to/dsh --json out.json

# A published plugin
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /path/to/dsh --json out.json

# A local checkout or tarball
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json

# Render the CI report pair from the settled record
dsh-test-harness render --input out.json --out-dir reports
```

`render` writes `reports/out.md` (PR comment body) and
`reports/out.junit.xml` (test reporter input), then prints one JSON line with
the absolute paths and the verdict.

## Targets

| Form | Example | Notes |
|---|---|---|
| GitHub ref | `github:owner/repo#<sha>` | passed to `dsh plugin add` |
| git URL | `git+https://host/repo.git#ref` | any pnpm-supported git spec |
| npm registry | `npm:name`, `npm:@scope/name@1.2.3` | the `npm:` marker is stripped before install |
| local path | `./plugin`, `/abs/plugin` | anchored at the invoking directory |
| tarball | `./plugin.tgz` | packed plugin |

## The result record

```json
{
  "schema": "dsh-test-drive/v1",
  "run": { "runId": "tdr_…", "harnessVersion": "0.2.2-rc.3", "pluginVersion": "0.1.3", "…": "…" },
  "target": { "kind": "npm", "spec": "dsh-score@0.2.28", "resolved": { "packageName": "dsh-score", "packageVersion": "0.2.28", "hasBundleManifest": true } },
  "stages": {
    "install":   { "status": "pass", "…": "…" },
    "config":    { "status": "pass", "patchEffective": true, "layers": ["dsh-score"], "…": "…" },
    "smoke":     { "status": "boot-ok", "bootFailed": false, "taskCompleted": false, "…": "…" },
    "uninstall": { "status": "pass", "…": "…" },
    "cleanup":   { "status": "pass", "quarantined": true, "removed": true, "…": "…" }
  },
  "verdict": "partial",
  "verdictReason": "install, patch, and uninstall verified; boot smoke exited 1 without loader-failure markers, so a successful boot is not proven"
}
```

`verdict=pass` requires `smoke.status=pass` with exit 0, or an explicitly
skipped smoke. A non-zero boot (`boot-ok`) is **always** `partial`. An empty
matrix is `unknown`, never `pass`.

### Verdicts

| Verdict | Meaning | `run` exit code |
|---|---|---|
| `pass` | install, patch layer, and uninstall verified, plus either a real boot (`smoke.pass` with exit 0) or an explicitly skipped smoke (empty task / `--no-smoke`) | 0 |
| `fail` | install failed, boot found loader failures (including `Cannot find module`), or a capability assertion failed | 1 |
| `partial` | install passed but the patch/boot/uninstall could not be fully verified; `boot-ok` (non-zero exit) is always here | 2 |
| `unknown` | the stage combination has no conclusive rule (typically install never ran) | 3 |

## `render` integrity rules (P2 fix)

`render` re-folds the verdict from the record's own stages before writing a
report. A record that **claims `pass` while its stages say otherwise** is never
rendered as green:

- any failed stage (`install`, `config`, `smoke`, `capability`, `uninstall`, or
  `cleanup`) → report shows the stage-derived `fail`, exit **1**;
- partial evidence such as `patchEffective: false` → report shows `partial`,
  exit **2**;
- inconclusive evidence → `unknown`, exit **3**.

Exit codes for `render` are therefore:

| Code | Meaning |
|---|---|
| `0` | reports written from a consistent record |
| `1` | record claimed `pass` but a stage is `fail` |
| `2` | record claimed `pass` but the stage evidence is `partial` |
| `3` | record claimed `pass` but the stage evidence is inconclusive |
| `64` | usage error |
| `65` | input is not a `dsh-test-drive/v1` record (including placeholder JSON) |

Placeholder JSON such as `{"note":"replace this step"}` is **rejected**, never
rendered as a success.

### What the stages actually check

1. **install** — `dsh plugin --profile <name> add <target>` in the throwaway
   home. A pnpm `allowBuilds` gate hit on a git source is allowlisted and
   retried once.
2. **config** — `dsh --profile <name> --dump-config`; the installed package must
   appear as a layer or a row. Install success alone is not enough.
3. **smoke** — one headless invocation. Exit 0 with no loader-failure markers
   is `pass`; a non-zero exit **is not a verified boot** and yields `boot-ok`
   → verdict `partial`; loader/module failures (`Cannot find module` etc.) make
   it `fail`. An empty task skips the stage entirely (install/patch/uninstall
   still yield `pass`).
4. **capability** (optional) — prove one named tool/command is registered,
   invoked, and observed in the durable session log. Needs a model credential
   forwarded explicitly; otherwise the stage is `skipped`, not failed.
5. **uninstall / cleanup** — remove the package and always run the owned
   quarantine → delete ladder, including on abort and pipeline errors.

## GitHub Action

The action lives at the repository root; reference `@main`, or pin the released
tag `v0.1.15` for reproducible CI:

```yaml
name: test-drive
on: [pull_request, workflow_dispatch]
jobs:
  smoke:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install the dsh CLI (or use your own cache)
        run: npm install -g @deepseek-ai/dsh@0.2.2-rc.3
      - name: Drive this plugin
        id: drive
        uses: PerryLink/dsh-test-harness@main
        with:
          target: github:${{ github.repository }}#${{ github.sha }}
          # Optional: headless-task: 'Reply with exactly: ok'
          # Optional: dsh: /usr/local/bin/dsh
      - name: Publish JUnit
        uses: EnricoMi/publish-unit-test-result-action@v2
        with:
          files: ${{ steps.drive.outputs.junit }}
      - name: Comment the report
        run: cat "${{ steps.drive.outputs.markdown }}"
```

| Input | Default | Purpose |
|---|---|---|
| `target` | — (required) | same target forms as the CLI |
| `headless-task` | `''` | empty skips the smoke stage |
| `dsh` | `dsh` | absolute path, bare command, or `npm:<pkg>@<version>` |
| `node-version` | `24` | Node used by the kit |
| `kit-version` | `latest` | only used when the checkout has no local kit |
| `allow-partial` | `false` | `partial` passes only when explicitly allowed |

Outputs: `markdown`, `junit`, `verdict`, `result`.

The action installs/builds the kit, runs the drive with `--no-fail`, validates
and renders the record, then **fails the job on `fail` or `unknown`** (and on
`partial` unless `allow-partial: true`). It never substitutes a placeholder
result.

## Security model

- **Owned temp roots only.** Every directory is created with `mkdtemp` under the
  OS temp dir with the `dsh-test-drive-` prefix, registered, and removed through
  the dry-run → quarantine-rename → delete ladder. `assertOwned` refuses
  anything else.
- **Throwaway profile.** The child gets `DSH_HOME=<owned root>/home`, a
  throwaway cwd, and `npm_config_store_dir=<owned root>/store`. The real
  `~/.dsh` is never read or written; the record asserts
  `isolation.hostHomeTouched: false`.
- **No implicit secrets.** The adapter starts from the parent environment minus
  credential-shaped names (`/KEY|PASSWORD|SECRET|TOKEN/i`) and all `DSH_*`
  names; only values named with `--forward-env` survive.
- **Sanitized output.** Every report string passes the engine sanitizers; stage
  output is byte-capped and temp paths are redacted.

## Source layout

```
src/core/                  self-contained engine (10 modules)
  config.ts                defaults + fail-loud resolveConfig (no Schemastery)
  driver.ts                dsh location, argv-only spawning, allowBuilds, dump parsing
  drive.ts                 install → config → smoke → capability → uninstall → cleanup
  result.ts                frozen zod schema + verdictOf
  report.ts                Markdown + JUnit renderers
  workspace.ts             owned temp roots, quarantine ladder
  capability.ts            session-log capability analyzer
  session-log.ts           multi-frame zstd session reader
  sanitize.ts              secret/temp-path redaction
  version.ts               engine version

src/cli.ts                 run / render, argument parsing, exit codes
src/subprocess.ts          node:child_process adapter for the engine seam
action.yml                 composite GitHub Action
lib/cli.js                 built single-file bundle (committed so the Action needs no build)
tests/                     CLI + subprocess specs and the scripted fake dsh
```

Dependency direction is one-way: the CLI imports the engine, the engine imports
nothing from DSH (type-only seams live in `driver.ts`), and only
`subprocess.ts` starts processes. That is what makes `dsh-test-harness run` startable
with plain Node.

## Development

![dsh-test-harness: a real test-drive run against the committed scripted dsh fixture — install, config, smoke, uninstall and cleanup all pass, the frozen record is written, and render emits the Markdown + JUnit pair](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*Illustrative mockup — frames rendered from the real command output; not a screenshot.*

*Animated: the CLI's own output for `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` followed by `render` (re-run 2026-11-21). The `dsh` here is the committed scripted fixture, so the full run → record → render loop is real without a network install or a DSH host; a real target uses the same command with `--dsh /path/to/dsh`.*

```sh
npm ci
npm run typecheck      # tsc --noEmit over src/ and tests/
npm test               # vitest: CLI + subprocess specs
npm run build          # tsdown bundle + self-contained bundle guard
npm run verify         # verify lib/cli.js bundles zod and the frozen schema
node lib/cli.js run npm:dsh-score@0.2.28 --json /tmp/out.json
node lib/cli.js render --input /tmp/out.json --out-dir /tmp/reports
```

The tests use a scripted `dsh` (`tests/fixtures/fake-dsh.mjs`), so the full
run → JSON → render loop is exercised without a network install. The P2
regression test forges `verdict: pass` over a failed install and asserts
`render` exits `1` and writes a `fail` report.

## CI

`.github/workflows/ci.yml` runs `npm ci`, typecheck, tests, build, and
`node lib/cli.js --version` on:

| Job | Runner | Node |
|---|---|---|
| `test` | `ubuntu-latest`, `windows-latest` | 22, 24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

The `action` job runs this repository's composite action end-to-end against the
scripted `dsh` and asserts a `pass` verdict. The `macos` job exists because the
extraction host has no macOS hardware (local macOS run: BLOCKED); CI is the
authoritative macOS check.

## v0.1 limits

- One target per `run`; batch matrices are still a plugin-only feature
  (`/testdrive` + `drive-batch`).
- The smoke stage is keyless by default; forwarding a model credential is
  always an explicit `--forward-env` decision.
- Windows: the adapter refuses to spawn `.cmd`/`.bat`/`.ps1` shims directly (no
  shell). Pass a `.exe`, or a JS/ESM entry (`.js`/`.mjs`/`.cjs`) — JS entries are
  launched through `node`.
- `--dsh npm:<pkg>@<version>` uses `npm exec --package=… -- dsh`; npm must be
  resolvable as a JS entry (the adapter locates `npm-cli.js`).
- The GitHub Release `v0.1.15` is published; npm `latest` is still `0.1.0` as of 2026-12-14.

## License

Apache-2.0. The bundled `zod` is MIT; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## What it does not do

- It does not test the plugin's own logic, output, or business behavior; it only proves that the install → patch → keyless boot → uninstall → cleanup lifecycle happened and records the evidence.
- It does not judge quality, UX, or security — `pass` means the lifecycle was verified, not that the plugin is good.
- It does not touch a real profile: every run uses an owned throwaway `DSH_HOME`, cwd and store, and the host `~/.dsh` is never read or written.
- It does not publish, tag, or upload anything: the frozen record and the Markdown/JUnit pair stay on your machine (or in the Action's outputs).
- It does not forward credentials implicitly: the smoke stage is keyless unless `--forward-env` names a value explicitly.

## Capability table

| You ask | What it checks | What it does not judge |
|---|---|---|
| Will this plugin install and boot outside DSH? | Installs the target into a throwaway profile, verifies the dumped-config patch layer, runs one keyless headless boot, then uninstalls and cleans up | Whether the plugin's features actually work, or whether its output is correct |
| Does this record deserve a pass? | Recomputes `verdict` from the recorded stages; unknown or invalid JSON is rejected and `fail`/`partial`/`unknown` exit non-zero | The record's own claim when it contradicts the stage evidence — it recomputes instead of trusting |
| What did the run leave behind? | The owned-temp quarantine → delete ladder, the host-home isolation assertion, and secret/temp-path sanitization on every report string | Whether the target's dependencies are secure or its license is acceptable |

## 兼容性

- DeepSeek Harness：`dsh-v0.4.0-rc.1`（2026-12-18 验证）
- Node 与运行时要求：见 `package.json#engines`


## 家族与致谢

<details>
<summary>展开全部插件</summary>

| 插件 | 状态 |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 已退役 — 见仓库 README |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-drill-script-check](https://github.com/PerryLink/dsh-drill-script-check)** |  |
| **[dsh-eia-guide-check](https://github.com/PerryLink/dsh-eia-guide-check)** |  |
| **[dsh-emergency-plan](https://github.com/PerryLink/dsh-emergency-plan)** |  |
| **[dsh-essay-rubric-check](https://github.com/PerryLink/dsh-essay-rubric-check)** |  |
| **[dsh-evidence-check](https://github.com/PerryLink/dsh-evidence-check)** |  |
| **[dsh-export-ctl-check](https://github.com/PerryLink/dsh-export-ctl-check)** |  |
| **[dsh-fast](https://github.com/PerryLink/dsh-fast)** |  |
| **[dsh-fmea-table-check](https://github.com/PerryLink/dsh-fmea-table-check)** |  |
| **[dsh-forecast-penalty](https://github.com/PerryLink/dsh-forecast-penalty)** |  |
| **[dsh-fund-research](https://github.com/PerryLink/dsh-fund-research)** |  |
| **[dsh-github-bot](https://github.com/PerryLink/dsh-github-bot)** |  |
| **[dsh-gongwen-flow-check](https://github.com/PerryLink/dsh-gongwen-flow-check)** |  |
| **[dsh-gongwen-word-check](https://github.com/PerryLink/dsh-gongwen-word-check)** |  |
| **[dsh-guard-plan-qc](https://github.com/PerryLink/dsh-guard-plan-qc)** |  |
| **[dsh-hazchem-check](https://github.com/PerryLink/dsh-hazchem-check)** |  |
| **[dsh-hazplan-check](https://github.com/PerryLink/dsh-hazplan-check)** |  |
| **[dsh-hidden-risk-map](https://github.com/PerryLink/dsh-hidden-risk-map)** |  |
| **[dsh-hs-classify](https://github.com/PerryLink/dsh-hs-classify)** |  |
| **[dsh-icd-rule-check](https://github.com/PerryLink/dsh-icd-rule-check)** |  |
| **[dsh-industry-research](https://github.com/PerryLink/dsh-industry-research)** |  |
| **[dsh-lawcite-adapter](https://github.com/PerryLink/dsh-lawcite-adapter)** |  |
| **[dsh-laya](https://github.com/PerryLink/dsh-laya)** |  |
| **[dsh-lc-doc-check](https://github.com/PerryLink/dsh-lc-doc-check)** |  |
| **[dsh-learning-gap-check](https://github.com/PerryLink/dsh-learning-gap-check)** |  |
| **[dsh-library](https://github.com/PerryLink/dsh-library)** |  |
| **[dsh-local-ai](https://github.com/PerryLink/dsh-local-ai)** |  |
| **[dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions)** |  |
| **[dsh-mask](https://github.com/PerryLink/dsh-mask)** |  |
| **[dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel)** |  |
| **[dsh-medrec-qc](https://github.com/PerryLink/dsh-medrec-qc)** |  |
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-nsfc-form-check](https://github.com/PerryLink/dsh-nsfc-form-check)** |  |
| **[dsh-nurse-record-check](https://github.com/PerryLink/dsh-nurse-record-check)** |  |
| **[dsh-observe](https://github.com/PerryLink/dsh-observe)** |  |
| **[dsh-origin-rvc-check](https://github.com/PerryLink/dsh-origin-rvc-check)** |  |
| **[dsh-ota-review-check](https://github.com/PerryLink/dsh-ota-review-check)** |  |
| **[dsh-output-styles](https://github.com/PerryLink/dsh-output-styles)** |  |
| **[dsh-paper-doc-adapter](https://github.com/PerryLink/dsh-paper-doc-adapter)** |  |
| **[dsh-param-repair](https://github.com/PerryLink/dsh-param-repair)** |  |
| **[dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules)** |  |
| **[dsh-permit-report-check](https://github.com/PerryLink/dsh-permit-report-check)** |  |
| **[dsh-phocinae](https://github.com/PerryLink/dsh-phocinae)** |  |
| **[dsh-phone-inbox](https://github.com/PerryLink/dsh-phone-inbox)** |  |
| **[dsh-pipeline-check](https://github.com/PerryLink/dsh-pipeline-check)** |  |
| **[dsh-pleading-draft](https://github.com/PerryLink/dsh-pleading-draft)** |  |
| **[dsh-policy-brief-draft](https://github.com/PerryLink/dsh-policy-brief-draft)** |  |
| **[dsh-power-loss-split](https://github.com/PerryLink/dsh-power-loss-split)** |  |
| **[dsh-power-ticket-check](https://github.com/PerryLink/dsh-power-ticket-check)** |  |
| **[dsh-ppap-check](https://github.com/PerryLink/dsh-ppap-check)** |  |
| **[dsh-primer](https://github.com/PerryLink/dsh-primer)** |  |
| **[dsh-protest-deadline](https://github.com/PerryLink/dsh-protest-deadline)** |  |
| **[dsh-railway-window](https://github.com/PerryLink/dsh-railway-window)** |  |
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 已退役 — 见仓库 README |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 已退役 — 见仓库 README |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>

### 从 DSH Desktop 市场安装

所有 PerryLink 插件均可在 DSH Desktop 内置市场中浏览：**市场 → 来源 → 添加来源 → 粘贴** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **→ 选中**。安装仍需通过市场的 npm 身份校验与你的确认。
