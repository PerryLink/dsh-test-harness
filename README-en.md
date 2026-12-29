# dsh-test-harness

[![npm version](https://img.shields.io/npm/v/dsh-test-harness?style=flat-square&labelColor=2B3245&color=CB3837)](https://www.npmjs.com/package/dsh-test-harness)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-3366CC?style=flat-square&labelColor=2B3245)](LICENSE)
[![dshfind downloads](https://dshfind.com/api/badge/PerryLink/dsh-test-harness?metric=downloads)](https://dshfind.com/plugins/PerryLink/dsh-test-harness?ref=badge)

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

**Standalone install-and-smoke test drives for DeepSeek Harness plugins: run a target in a throwaway DSH_HOME, assert the bundle patch and boot, and emit a frozen-schema JSON record plus Markdown/JUnit CI reports — no DSH runtime required to start.**

<!-- automd:compat -->
> Compatibility: DSH `>=0.3.0-rc.4 <0.4.0-0 || >=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25 || >=26.13.1` · License `Apache-2.0`
<!-- /automd:compat -->

> Community plugin maintained by PerryLink (not affiliated with DeepSeek).

## Quick Start

1. Install in your DSH profile:

```bash
dsh plugin --profile <name> add dsh-test-harness
```

2. Verify the plugin is mounted:

```bash
# macOS / Linux
dsh --profile <name> --dump-config | grep -A4 'dsh-test-harness'
# Windows PowerShell
dsh --profile <name> --dump-config | Select-String 'dsh-test-harness' -Context 0,4
```

3. Uninstall anytime:

```bash
dsh plugin --profile <name> remove dsh-test-harness
```

### Try this first after install

> Use dsh-test-harness to run a quick dry-run check on my current workspace and summarize the results.

### Install from DSH Desktop Marketplace

Browse all PerryLink plugins inside DSH Desktop: **Marketplace -> Sources -> Add Source -> paste** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **-> Select**. Installation still goes through npm identity verification and your confirmation.

## Tools & Capabilities

| Tool | Permission / Risk | Purpose |
| --- | --- | --- |
| `pass` | install, patch layer, and uninstall verified, plus either a real boot (`smoke.pass` with exit 0) or an explicitly skipped smoke (empty task / `--no-smoke`) | 0 |
| `fail` | install failed, boot found loader failures (including `Cannot find module`), or a capability assertion failed | 1 |
| `partial` | install passed but the patch/boot/uninstall could not be fully verified; `boot-ok` (non-zero exit) is always here | 2 |
| `unknown` | the stage combination has no conclusive rule (typically install never ran) | 3 |
| `target` | — (required) | same target forms as the CLI |
| `headless-task` | `''` | empty skips the smoke stage |
| `dsh` | `dsh` | absolute path, bare command, or `npm:<pkg>@<version>` |
| `node-version` | `24` | Node used by the kit |
| `kit-version` | `latest` | only used when the checkout has no local kit |
| `allow-partial` | `false` | `partial` passes only when explicitly allowed |
| `test` | `ubuntu-latest`, `windows-latest` | 22, 24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

## Permissions & Security Boundary

- **Declared Capabilities**: `tools:register`
- **Local-First Execution**: Runs inside your local DeepSeek Harness runtime with zero telemetry sent to PerryLink.
- **Compatibility**: DeepSeek Harness `>=0.3.0-rc.4 <0.4.0-0 || >=0.4.0-alpha.1 <0.5.0-0`, Node.js `>=24.9.0 <25 || >=26.13.1`.

## Development & License

```bash
pnpm install
pnpm test
```

Released under the Apache-2.0 License.

## DSH Compatibility

- Verified compatible with **DeepSeek Harness `0.4.0-rc.1`** (Cordis 4.x lifecycle & plugin contract, `engines.dsh`: `>=0.3.0-rc.4 <0.4.0-0 || >=0.4.0-alpha.1 <0.5.0-0`).
