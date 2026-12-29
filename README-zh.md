<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness 真实工具结果卡片（DeepSeek Harness Web UI）：展开的 bash 调用，显示 dsh-test-harness run 的真实输出——install / config / uninstall / cleanup 全 pass、smoke 按配置跳过、判定 pass 的真实输出">

<sub>真实截图（2026-12-13，DSH <code>dsh-v0.3.0-rc.1</code>）：DeepSeek Harness Web UI 中 <code>bash</code> 工具结果卡片的真实渲染——命令 <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> 在本仓目录里真实执行，卡片显示它的真实输出（install / config / uninstall / cleanup 全 pass、smoke 按配置跳过、判定 pass 的真实输出）；test drive 的对象是用 <code>dsh-dev new</code> 生成的 demo-plugin 骨架，<code>--dsh</code> 指向只读宿主 checkout 的真实 DSH CLI。会话由这次真实输出构建成 v4 fixture，经宿主校验后在隔离 <code>DSH_HOME</code> 中渲染，并由 Playwright 截取；命令、选择器、断言与 sha256 记录在仓库根目录的 <code>capture.json</code>。原来的生成式 hero 仍是示意素材，保留在 <code>docs/assets/</code> 供旧链接使用。</sub>

# dsh-test-harness

当前版本 `0.1.19`。

**在 DeepSeek Harness 之外，跑通一个插件的安装与冒烟检查。**

*一次性 `DSH_HOME` 里走完：安装 → 补丁生效证明 → 无凭据真启动 → 卸载 → 清理；最终只有冻结 schema 的 `dsh-test-drive/v1` 记录和 Markdown / JUnit 报告算数。*

最近一次核验：DeepSeek Harness `dsh-v0.4.0-rc.1`（2026-12-24）。

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

`dsh-test-harness` 是抽出来的 `dsh-test-drive` 引擎的独立仓库。它把一个目标装进一次性的 `DSH_HOME` profile，核对 bundle 补丁层是否真的挂上，跑一次无凭据的启动冒烟，卸载包，清理它创建的每一个目录，并写出冻结 schema 的 `dsh-test-drive/v1` JSON 记录以及 Markdown 和 JUnit 报告。

本仓库自包含：`src/core/` 就在这里，不需要 monorepo checkout，不 import `@deepseek-ai/*` 运行时，也不需要 DSH 宿主进程。一次 drive 只需要 `dsh` CLI、pnpm，以及为一次性 profile 安装时的网络访问。

- **朴素的 Node 就能起。** CLI 把 `zod` 打了进去，干净 checkout 直接 `node lib/cli.js --version`。
- **未知输出绝不报成功。** 缺失或非法 JSON 一律拒绝；`fail`、`partial`、`unknown` 都有非零退出码。
- **`boot-ok` 不是 `pass`。** 非零退出且无加载失败标记只能是 `partial`；`pass` 要求真启动（`smoke.status=pass`、退出码 0），或显式跳过冒烟。
- **隔离是构造出来的。** 一次性 `DSH_HOME`、一次性 cwd、重定向的 pnpm store；宿主 profile 从不读也不写。
- **报告经过脱敏。** token 字面量、URL 里的凭据、bearer 头、临时路径，在进入任何报告字符串前都被抹掉。

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="dsh-test-harness 结构图：插件目标装进一次性 DSH_HOME，核对 dump-config 里的补丁层，用无凭据的 headless 冒烟真启动一次，然后卸载包并把自有的临时根目录隔离删除；冻结 schema 的 dsh-test-drive/v1 记录驱动 Markdown / JUnit 报告，并给出 pass/fail/partial/unknown 判定">
</picture>

*结构：安装 → 证明 → 记录；`verdict` 与退出码都由 `stages[]` 推导，`render` 会重新折叠判定而不是相信记录自己的声明；图内只有真实的阶段名、参数名与文件名，五语共用同一张结构图。*

<!-- automd:npm-downloads -->
> npm 累计下载量：**334**（2026-12-21 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->

## 状态

- **事实源：** 本仓库。包从 `dsh-test-drive` monorepo 抽出，成为自包含的 `src/` + `src/core/` 树。
- **npm：** 截至 2026-12-14，npm `latest` 为 `0.1.0`，滞后于本地 `0.1.15`；GitHub Release `v0.1.15` 已发布。在 npm 再次发布之前，从源码构建或使用 GitHub Action。
- **Schema：** 冻结在 `schema: "dsh-test-drive/v1"`。本 kit 不新增字段，既有打分器与仪表盘继续可用。
- **macOS：** 已在 GitHub 托管的 CI（`macos-latest`、Node 24）上验证。抽取用机器没有 macOS 硬件，所以本地 macOS 运行是 **BLOCKED**；`macos-latest` Actions job 才是权威的 macOS 结果。

## 环境要求

| 要求 | 说明 |
|---|---|
| Node.js | `^22.19.0` 或 `>=24.9.0` |
| `dsh` CLI | 任意 0.2.x 构建，需提供 `plugin add` 和 `--dump-config`；用 `--dsh <path>` 指定，或把 `dsh` 放进 `PATH` |
| 网络 | 只用于一次性 profile 的 pnpm 安装 |
| pnpm | `dsh plugin` 管理器用它自己的 pnpm；需要一个可用的 registry |

## 安装

从 npm 安装（截至 2026-12-14，npm `latest` 为 `0.1.0`；本地源码为 `0.1.15`）：

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

在那之前，构建这个独立 checkout：

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

`lib/cli.js` 是单个自包含 ESM 入口（zod 已内联）；如果 zod 被外置，或冻结的 schema 字符串缺失，构建会失败。

## 快速开始

```sh
# 一个 GitHub ref（插件作者实际发布的 checkout/pack 路径）
dsh-test-harness run github:owner/repo#<sha> --dsh /path/to/dsh --json out.json

# 一个已发布的插件
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /path/to/dsh --json out.json

# 本地 checkout 或 tarball
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json

# 从落定的记录生成那一对 CI 报告
dsh-test-harness render --input out.json --out-dir reports
```

`render` 写出 `reports/out.md`（PR 评论正文）和 `reports/out.junit.xml`（测试报告器输入），然后打印一行 JSON，包含绝对路径与判定。

## 目标形式

| 形式 | 示例 | 说明 |
|---|---|---|
| GitHub ref | `github:owner/repo#<sha>` | 传给 `dsh plugin add` |
| git URL | `git+https://host/repo.git#ref` | 任意 pnpm 支持的 git spec |
| npm registry | `npm:name`、`npm:@scope/name@1.2.3` | 安装前会剥掉 `npm:` 标记 |
| 本地路径 | `./plugin`、`/abs/plugin` | 以调用目录为锚点 |
| tarball | `./plugin.tgz` | 打包好的插件 |

## 结果记录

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

`verdict=pass` 要求 `smoke.status=pass` 且退出码 0，或显式跳过冒烟。非零启动（`boot-ok`）**永远**是 `partial`。空矩阵是 `unknown`，绝不是 `pass`。

### 判定

| 判定 | 含义 | `run` 退出码 |
|---|---|---|
| `pass` | install、补丁层、uninstall 均已验证，且要么真启动（`smoke.pass` 且退出码 0），要么显式跳过冒烟（空 task / `--no-smoke`） | 0 |
| `fail` | install 失败、启动时发现加载失败（包括 `Cannot find module`），或能力断言失败 | 1 |
| `partial` | install 通过，但补丁/启动/卸载无法完全验证；`boot-ok`（非零退出）永远属于这里 | 2 |
| `unknown` | 阶段组合没有可下结论的规则（通常是从未跑过 install） | 3 |

## `render` 的完整性规则（P2 修复）

`render` 在写报告之前，会用记录自己的 stages 重新折叠判定。**声明 `pass` 而 stages 并不支持**的记录，永远不会被渲染成绿色：

- 任何失败阶段（`install`、`config`、`smoke`、`capability`、`uninstall`、`cleanup`）→ 报告显示由阶段推导出的 `fail`，退出码 **1**；
- 部分证据，例如 `patchEffective: false` → 报告显示 `partial`，退出码 **2**；
- 证据不足以下结论 → `unknown`，退出码 **3**。

因此 `render` 的退出码是：

| 退出码 | 含义 |
|---|---|
| `0` | 记录自洽，报告已写出 |
| `1` | 记录声明 `pass`，但有阶段是 `fail` |
| `2` | 记录声明 `pass`，但阶段证据是 `partial` |
| `3` | 记录声明 `pass`，但阶段证据无法下结论 |
| `64` | 用法错误 |
| `65` | 输入不是 `dsh-test-drive/v1` 记录（包括占位 JSON） |

占位 JSON 例如 `{"note":"replace this step"}` 会被**拒绝**，绝不渲染成成功。

### 各阶段到底检查什么

1. **install** —— 在一次性 home 里执行 `dsh plugin --profile <name> add <target>`。git 源上撞到 pnpm `allowBuilds` 闸门时，会加白名单并重试一次。
2. **config** —— `dsh --profile <name> --dump-config`；装上的包必须以 layer 或 row 的形式出现。只装成功还不够。
3. **smoke** —— 一次 headless 调用。退出码 0 且无加载失败标记是 `pass`；非零退出**不是一次被验证的启动**，只给 `boot-ok` → 判定 `partial`；加载/模块失败（`Cannot find module` 等）则记 `fail`。空 task 会整段跳过冒烟（install/patch/uninstall 仍然给出 `pass`）。
4. **capability**（可选）—— 证明某个具名 tool/command 已注册、被调用、并出现在持久的会话日志里。需要显式转发模型凭据；否则该阶段是 `skipped`，不是失败。
5. **uninstall / cleanup** —— 卸载包，并且永远走完自有的 quarantine → delete 阶梯，包括中途 abort 和 pipeline 报错的情况。

## GitHub Action

Action 位于仓库根目录；引用 `@main`，或钉住已发布的标签 `v0.1.15` 以获得可复现的 CI：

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

| 输入 | 默认值 | 用途 |
|---|---|---|
| `target` | —（必填） | 与 CLI 相同的目标形式 |
| `headless-task` | `''` | 为空则跳过冒烟阶段 |
| `dsh` | `dsh` | 绝对路径、裸命令，或 `npm:<pkg>@<version>` |
| `node-version` | `24` | kit 使用的 Node |
| `kit-version` | `latest` | 仅当 checkout 里没有本地 kit 时使用 |
| `allow-partial` | `false` | 只有显式允许时 `partial` 才算通过 |

输出：`markdown`、`junit`、`verdict`、`result`。

Action 会安装/构建 kit，用 `--no-fail` 跑一次 drive，校验并渲染记录，然后在 `fail` 或 `unknown` 时**让 job 失败**（`partial` 也会失败，除非 `allow-partial: true`）。它从不替换成占位结果。

## 安全模型

- **只用自有的临时根目录。** 每个目录都用 `mkdtemp` 在 OS 临时目录下创建，前缀 `dsh-test-drive-`，登记在案，并走 dry-run → quarantine-rename → delete 阶梯删除。`assertOwned` 拒绝其他任何路径。
- **一次性 profile。** 子进程拿到 `DSH_HOME=<owned root>/home`、一次性 cwd 和 `npm_config_store_dir=<owned root>/store`。真实的 `~/.dsh` 从不读也不写；记录里断言 `isolation.hostHomeTouched: false`。
- **没有隐式密钥。** 适配器从父进程环境出发，先剔除形似凭据的名字（`/KEY|PASSWORD|SECRET|TOKEN/i`）和所有 `DSH_*` 名字；只有用 `--forward-env` 点名的值才会留下。
- **输出脱敏。** 每个报告字符串都过引擎的 sanitizer；阶段输出按字节截断，临时路径被抹掉。

## 源码布局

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

依赖方向是单向的：CLI import 引擎，引擎不从 DSH import 任何东西（类型接缝在 `driver.ts`），只有 `subprocess.ts` 会启动进程。正因如此，`dsh-test-harness run` 用朴素的 Node 就能跑起来。

## 开发

![dsh-test-harness 动图：对着仓库自带的脚本化 dsh fixture 跑的一次真实测试 —— install、config、smoke、uninstall、cleanup 全部通过，冻结记录写出，render 再产出 Markdown + JUnit 报告](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*示意渲染（Illustrative mockup）：由真实命令输出渲染的示意帧，不是真实截图。*

*动图是 CLI 的真实输出：先 `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs`，再 `render`（2026-11-21 复跑）。这里的 `dsh` 是仓库自带的脚本化 fixture，所以完整的 run → 记录 → 报告闭环、不联网、不需要 DSH 宿主都是真的；换真实目标只需把 `--dsh` 指向本机 dsh。*

```sh
npm ci
npm run typecheck      # tsc --noEmit over src/ and tests/
npm test               # vitest: CLI + subprocess specs
npm run build          # tsdown bundle + self-contained bundle guard
npm run verify         # verify lib/cli.js bundles zod and the frozen schema
node lib/cli.js run npm:dsh-score@0.2.28 --json /tmp/out.json
node lib/cli.js render --input /tmp/out.json --out-dir /tmp/reports
```

测试使用脚本化的 `dsh`（`tests/fixtures/fake-dsh.mjs`），所以完整的 run → JSON → render 闭环不需要网络安装就能被覆盖。P2 回归测试在失败的 install 上伪造 `verdict: pass`，断言 `render` 退出码为 `1` 并写出 `fail` 报告。

## CI

`.github/workflows/ci.yml` 在以下矩阵上运行 `npm ci`、typecheck、测试、构建以及 `node lib/cli.js --version`：

| Job | Runner | Node |
|---|---|---|
| `test` | `ubuntu-latest`、`windows-latest` | 22、24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

`action` job 对着脚本化的 `dsh` 端到端运行本仓库的 composite action，并断言 `pass` 判定。`macos` job 存在的原因是抽取用机器没有 macOS 硬件（本地 macOS 运行：BLOCKED）；CI 才是权威的 macOS 检查。

## v0.1 限制

- 一次 `run` 只测一个目标；批量矩阵仍是插件侧功能（`/testdrive` + `drive-batch`）。
- 冒烟阶段默认无凭据；转发模型凭据永远是显式的 `--forward-env` 决定。
- Windows：适配器拒绝直接 spawn `.cmd`/`.bat`/`.ps1` shim（不经过 shell）。请传 `.exe`，或 JS/ESM 入口（`.js`/`.mjs`/`.cjs`）—— JS 入口会通过 `node` 启动。
- `--dsh npm:<pkg>@<version>` 使用 `npm exec --package=… -- dsh`；npm 必须能以 JS 入口解析（适配器会定位 `npm-cli.js`）。
- GitHub Release `v0.1.15` 已发布；截至 2026-12-14，npm `latest` 仍为 `0.1.0`。

## 许可

Apache-2.0。内联的 `zod` 是 MIT；见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 它不做什么

- 不测试插件自身的逻辑、输出或业务行为；它只证明「安装 → 应用 patch → 无凭据启动 → 卸载 → 清理」这条生命周期确实发生过，并留下证据。
- 不评判质量、UX 或安全性——`pass` 只表示生命周期已验证，不表示插件好用。
- 不碰真实 profile：每次运行都使用自有的临时 `DSH_HOME`、cwd 与 store，宿主 `~/.dsh` 从不读取或写入。
- 不发布、不打 tag、不上传任何东西：冻结记录与 Markdown/JUnit 报告留在本机（或 Action 的 outputs）。
- 不隐式转发凭据：除非用 `--forward-env` 显式指定，冒烟阶段始终无凭据。

## 能力表

| 你会问 | 它检查什么 | 它不判断什么 |
|---|---|---|
| 这个插件离开 DSH 还能装上并启动吗？ | 把目标装进一次性 profile，核对 dump-config 里的 patch 层，跑一次无凭据无头启动，然后卸载并清理 | 插件功能是否真的可用，或它的输出是否正确 |
| 这条记录配得上 pass 吗？ | 从记录的各阶段重新折叠 `verdict`；未知或非法 JSON 会被拒收，`fail`/`partial`/`unknown` 均以非零码退出 | 记录自己的声明——当它与阶段证据矛盾时，重算而不采信 |
| 这次运行留下了什么？ | 自有临时目录的隔离→删除阶梯、宿主 home 隔离断言，以及对每条报告字符串做密钥/临时路径脱敏 | 目标的依赖是否安全，或许可证是否可接受 |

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
