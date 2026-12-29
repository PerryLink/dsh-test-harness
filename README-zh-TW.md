> **DEPRECATED / 已棄用（2026-12-06）**：本套件保留僅為相容；新使用者請改用 [`dsh-test-drive`](https://github.com/PerryLink/dsh-test-drive)。本套件已從外掛清單預設隱藏。

<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness 真實工具結果卡片（DeepSeek Harness Web UI）：展開的 bash 呼叫，顯示 dsh-test-harness run 的真實輸出——install / config / uninstall / cleanup 全 pass、smoke 按設定略過、判定 pass">

<sub>真實截圖（2026-12-13，DSH <code>dsh-v0.3.0-rc.1</code>）：DeepSeek Harness Web UI 中 <code>bash</code> 工具結果卡片的真實渲染——指令 <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> 在本倉目錄真實執行，卡片顯示其真實輸出（install / config / uninstall / cleanup 全 pass、smoke 按設定略過、判定 pass）；test drive 的目標是用 <code>dsh-dev new</code> 建立的 demo-plugin 骨架，<code>--dsh</code> 指向唯讀宿主 checkout 的真實 DSH CLI。工作階段由本次真實輸出建置為經宿主驗證的 v4 fixture，在隔離 <code>DSH_HOME</code> 中渲染並以 Playwright 擷取；指令、選擇器、斷言與 sha256 均記錄於儲存庫根目錄的 <code>capture.json</code>。原生成式 hero 保留於 <code>docs/assets/</code> 供舊連結使用。</sub>

# dsh-test-harness

目前版本 `0.1.19`。

**在 DeepSeek Harness 之外，跑通一個外掛的安裝與冒煙檢查。**

*在一次性 `DSH_HOME` 裡走完：安裝 → 補丁生效證明 → 無憑證啟動 → 解除安裝 → 清理；最終只有凍結 schema 的 `dsh-test-drive/v1` 記錄與 Markdown / JUnit 報告算數。*

最近一次核驗：DeepSeek Harness `dsh-v0.4.0-rc.1`（2026-12-24）。

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

`dsh-test-harness` 是抽離出來的 `dsh-test-drive` 引擎獨立儲存庫。它把目標裝進一次性的 `DSH_HOME` profile，確認 bundle 補丁層確實掛載，執行一次無憑證啟動冒煙，解除安裝套件，清理其擁有的所有目錄，並寫出凍結 schema 的 `dsh-test-drive/v1` JSON 記錄及 Markdown 與 JUnit 報告。

本儲存庫完全自包含：`src/core/` 就在這裡，不需要 monorepo checkout、不匯入 `@deepseek-ai/*` 執行期，也不需要 DSH 宿主行程。一次 drive 只需要 `dsh` CLI、pnpm，以及一次性 profile 安裝時的網路連線。

- **純 Node 即可啟動。** CLI 已內嵌 `zod`，乾淨 checkout 直接 `node lib/cli.js --version`。
- **未知輸出絕不回報成功。** 缺失或非法 JSON 一律拒絕；`fail`、`partial`、`unknown` 皆回傳非零結束碼。
- **`boot-ok` 不是 `pass`。** 非零結束且無載入器失敗標記的啟動為 `partial`；`pass` 需要真實成功啟動（`smoke.status=pass`，exit 0）或明確略過冒煙。
- **結構上完全隔離。** 一次性 `DSH_HOME`、一次性 cwd、重導 pnpm store；絕不讀寫宿主 profile。
- **報告已去敏。** Token 字面值、URL 憑證、Bearer 標頭與暫存路徑在寫入報告前均已遮罩。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="dsh-test-harness 結構：在一次性 DSH_HOME 安裝外掛 → 驗證 dump-config 補丁層 → 無憑證無頭冒煙 → 解除安裝並隔離清理暫存目錄 → 依凍結的 dsh-test-drive/v1 產出 Markdown/JUnit 報告與四態判定">
</picture>

*結構：安裝 → 證明 → 記錄；`verdict` 與結束碼均由 `stages[]` 推導，`render` 會重新折算判定而非輕信記錄自報。*

<!-- automd:npm-downloads -->
> npm 累計下載量：**334**（2026-12-21 至 2026-12-21，[官方 API 核驗](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness)；npm 官方口徑，含 CI/鏡像/爬蟲）
<!-- /automd:npm-downloads -->

### 裝完後第一句試試

> 使用 dsh-test-harness 對目前工作區執行一次快速檢查並輸出結構化摘要。

## 狀態

- **唯一事實來源**：本儲存庫。本套件已從 `dsh-test-drive` monorepo 抽離為自包含的 `src/` + `src/core/` 結構。
- **npm**：截至 2026-12-14，npm `latest` 為 `0.1.0`，落後本機 `0.1.15`；GitHub Release `v0.1.15` 已發布。在下次 npm 發布前，請從原始碼建置或使用 GitHub Action。
- **Schema**：凍結於 `schema: "dsh-test-drive/v1"`，不新增欄位以保持既有評分器與儀表板相容。
- **macOS**：已在 GitHub-hosted CI（`macos-latest`，Node 24）驗證。抽離主機無 macOS 硬體，本機 macOS 為 **BLOCKED**，`macos-latest` Actions 工作為權威結果。

## 系統需求

| 需求 | 說明 |
|---|---|
| Node.js | `^22.19.0` 或 `>=24.9.0` |
| `dsh` CLI | 任何提供 `plugin add` 與 `--dump-config` 的 0.2.x 建置；透過 `--dsh <path>` 傳入或置於 `PATH` |
| 網路 | 僅供一次性 profile 的 pnpm 安裝使用 |
| pnpm | `dsh plugin` 管理器使用其自帶 pnpm，需可連通的 registry |

## 安裝

從 npm 安裝（截至 2026-12-14，npm `latest` 為 `0.1.0`；本機原始碼為 `0.1.15`）：

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

或從獨立原始碼建置：

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

`lib/cli.js` 是單檔自包含 ESM 入口（內嵌 zod）；若 zod 被外部化或凍結 schema 字串遺失，建置會直接失敗。

## 快速上手

```sh
# GitHub ref（外掛作者實際交付的路徑）
dsh-test-harness run github:owner/repo#<sha> --dsh /path/to/dsh --json out.json

# 已發布外掛
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /path/to/dsh --json out.json

# 本機目錄或 tarball
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json

# 由記錄渲染 CI 雙報告
dsh-test-harness render --input out.json --out-dir reports
```

`render` 會寫出 `reports/out.md`（PR 留言內容）與 `reports/out.junit.xml`（測試報告器輸入），並在 stdout 印出一行包含絕對路徑與判定的 JSON。

## 支援的目標格式

| 形式 | 範例 | 說明 |
|---|---|---|
| GitHub ref | `github:owner/repo#<sha>` | 傳給 `dsh plugin add` |
| git URL | `git+https://host/repo.git#ref` | 任何 pnpm 支援的 git spec |
| npm registry | `npm:name`, `npm:@scope/name@1.2.3` | 安裝前會去除 `npm:` 前綴 |
| 本機路徑 | `./plugin`, `/abs/plugin` | 相對於呼叫目錄解析 |
| tarball | `./plugin.tgz` | 已打包的外掛壓縮檔 |

## 結果記錄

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

`verdict=pass` 必須滿足 `smoke.status=pass`（exit 0）或明確略過冒煙。非零啟動（`boot-ok`）**一律**判定為 `partial`；空矩陣為 `unknown`，絕不為 `pass`。

### 判定對照

| 判定 | 意義 | `run` 結束碼 |
|---|---|---|
| `pass` | 安裝、補丁層與解除安裝均驗證通過，且真實啟動成功（`smoke.pass`、exit 0）或明確略過冒煙（空任務 / `--no-smoke`） | 0 |
| `fail` | 安裝失敗、啟動出現載入器錯誤（含 `Cannot find module`），或能力斷言失敗 | 1 |
| `partial` | 安裝通過但補丁/啟動/解除安裝未能完全驗證；`boot-ok`（非零結束）一律歸此類 | 2 |
| `unknown` | 階段組合無明確規則可判（通常是安裝根本未執行） | 3 |

## `render` 完整性規則（P2 修正）

`render` 寫報告前會依記錄自身的 stages 重新折算判定。**自報 `pass` 但階段證據不符**的記錄絕不會被渲染成綠燈：

- 任一階段失敗（`install`、`config`、`smoke`、`capability`、`uninstall` 或 `cleanup`）→ 報告顯示 `fail`，exit **1**；
- 部分證據（例如 `patchEffective: false`）→ 報告顯示 `partial`，exit **2**；
- 證據不足 → `unknown`，exit **3**。

`render` 結束碼：

| 結束碼 | 意義 |
|---|---|
| `0` | 記錄一致，報告已寫出 |
| `1` | 記錄自報 `pass` 但有階段為 `fail` |
| `2` | 記錄自報 `pass` 但階段證據為 `partial` |
| `3` | 記錄自報 `pass` 但階段證據不足 |
| `64` | 用法錯誤 |
| `65` | 輸入不是 `dsh-test-drive/v1` 記錄（包含佔位 JSON） |

像 `{"note":"replace this step"}` 這類佔位 JSON 會直接**被拒**，絕不會渲染為成功。

### 各階段實際檢查內容

1. **install** — 在一次性 home 執行 `dsh plugin --profile <name> add <target>`；若 git 來源撞到 pnpm `allowBuilds` 閘門，會加入白名單並重試一次。
2. **config** — 執行 `dsh --profile <name> --dump-config`；已安裝套件必須出現在 layer 或 row 中，僅安裝成功不夠。
3. **smoke** — 執行一次無頭啟動。exit 0 且無載入器失敗標記為 `pass`；非零結束不是已驗證啟動，記為 `boot-ok` → `partial`；載入器／模組錯誤（`Cannot find module` 等）記為 `fail`。空任務會略過此階段。
4. **capability**（選用）— 驗證指定工具／指令已註冊、呼叫並出現在持久工作階段日誌中；需要明確轉發模型憑證，否則為 `skipped` 而非失敗。
5. **uninstall / cleanup** — 移除套件並始終執行自建目錄的隔離 → 刪除階梯，即使中止或管線出錯亦然。

## GitHub Action

Action 位於儲存庫根目錄；可引用 `@main`，或鎖定已發布標籤 `v0.1.15` 以確保 CI 可重現：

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

| 輸入 | 預設 | 用途 |
|---|---|---|
| `target` | —（必填） | 與 CLI 相同的目標格式 |
| `headless-task` | `''` | 留空則略過 smoke 階段 |
| `dsh` | `dsh` | 絕對路徑、指令名或 `npm:<pkg>@<version>` |
| `node-version` | `24` | 工具使用的 Node 版本 |
| `kit-version` | `latest` | 僅在無本機 kit 時使用 |
| `allow-partial` | `false` | 僅在明確允許時讓 `partial` 通過 |

輸出：`markdown`、`junit`、`verdict`、`result`。

Action 會安裝／建置工具、以 `--no-fail` 執行 drive、驗證並渲染記錄，隨後在 **`fail` 或 `unknown` 時讓工作失敗**（除非 `allow-partial: true`，`partial` 亦會失敗），絕不以佔位結果替代。

## 安全模型

- **僅操作自建暫存根目錄。** 所有目錄均在系統暫存區以 `dsh-test-drive-` 前綴經 `mkdtemp` 建立、登記並走預演 → 隔離改名 → 刪除流程，`assertOwned` 拒絕其他路徑。
- **一次性 profile。** 子行程取得 `DSH_HOME=<owned root>/home`、一次性 cwd 與 `npm_config_store_dir=<owned root>/store`，絕不讀寫真實 `~/.dsh`（記錄斷言 `isolation.hostHomeTouched: false`）。
- **無隱含密鑰。** 轉接器從父環境剔除憑證類變數（`/KEY|PASSWORD|SECRET|TOKEN/i`）與所有 `DSH_*`，僅保留 `--forward-env` 明確指定的變數。
- **輸出已去敏。** 所有報告字串均經過引擎去敏，階段輸出設有位元組上限且遮罩暫存路徑。

## 原始碼結構

```
src/core/                  自包含引擎（10 個模組）
  config.ts                預設值與顯式失敗 resolveConfig（無 Schemastery）
  driver.ts                dsh 定位、純 argv 啟動、allowBuilds、dump 解析
  drive.ts                 install → config → smoke → capability → uninstall → cleanup
  result.ts                凍結 zod schema + verdictOf
  report.ts                Markdown + JUnit 渲染器
  workspace.ts             自建暫存根目錄與隔離刪除階梯
  capability.ts            工作階段日誌能力分析器
  session-log.ts           多幀 zstd 工作階段讀取器
  sanitize.ts              密鑰／暫存路徑去敏
  version.ts               引擎版本

src/cli.ts                 run / render、參數解析、結束碼
src/subprocess.ts          node:child_process 轉接器
action.yml                 複合 GitHub Action
lib/cli.js                 單檔建置產物（提交入倉讓 Action 免建置）
tests/                     CLI + 子行程測試與腳本化假 dsh
```

依賴方向單向：CLI 匯入引擎，引擎不匯入 DSH（型別介面在 `driver.ts`），僅 `subprocess.ts` 啟動子行程，因此純 Node 即可直接執行 `dsh-test-harness run`。

## 開發

![dsh-test-harness 真實執行示範：對腳本化 dsh 夾具跑完 install、config、smoke、uninstall、cleanup 並產出 Markdown + JUnit](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*示意動畫——畫面由真實指令輸出渲染，非螢幕截圖。*

*動畫內容：對 `tests/fixtures/fake-dsh.mjs` 執行 `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` 與 `render`（2026-11-21 重跑）；真實目標只需改為 `--dsh /path/to/dsh`。*

```sh
npm ci
npm run typecheck      # tsc --noEmit 檢查 src/ 與 tests/
npm test               # vitest：CLI + 子行程測試
npm run build          # tsdown 打包 + 自包含產物守衛
npm run verify         # 驗證 lib/cli.js 內嵌 zod 與凍結 schema
node lib/cli.js run npm:dsh-score@0.2.28 --json /tmp/out.json
node lib/cli.js render --input /tmp/out.json --out-dir /tmp/reports
```

測試使用腳本化 `dsh`（`tests/fixtures/fake-dsh.mjs`），無需連網安裝即可跑通 run → JSON → render。P2 回歸測試會針對失敗的 install 偽造 `verdict: pass`，並斷言 `render` 以 `1` 結束且輸出 `fail` 報告。

## CI

`.github/workflows/ci.yml` 在以下環境執行 `npm ci`、typecheck、測試、建置與 `node lib/cli.js --version`：

| Job | Runner | Node |
|---|---|---|
| `test` | `ubuntu-latest`, `windows-latest` | 22, 24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

`action` 工作會端到端對腳本化 `dsh` 執行本倉複合 Action 並斷言 `pass`。由於抽離主機無 macOS 硬體（本機 BLOCKED），`macos` 工作為權威 macOS 驗證。

## v0.1 限制

- 每次 `run` 僅測單一目標；批次矩陣仍為外掛限定功能（`/testdrive` + `drive-batch`）。
- smoke 階段預設無憑證；轉發模型憑證一律需明確傳入 `--forward-env`。
- Windows：轉接器拒絕直接啟動 `.cmd`/`.bat`/`.ps1`（不經過 shell），請傳入 `.exe` 或 `.js`/`.mjs`/`.cjs`（JS 入口透過 `node` 啟動）。
- `--dsh npm:<pkg>@<version>` 使用 `npm exec --package=… -- dsh`，npm 需能解析為 JS 入口（`npm-cli.js`）。
- GitHub Release `v0.1.15` 已發布；截至 2026-12-14，npm `latest` 仍為 `0.1.0`。

## 授權條款

Apache-2.0。內嵌的 `zod` 採用 MIT 授權，見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 它不做什麼

- 不測試外掛自身邏輯、輸出或業務行為，只證明安裝 → 補丁 → 無憑證啟動 → 解除安裝 → 清理的生命週期並留下證據。
- 不評價品質、UX 或安全性——`pass` 只代表生命週期驗證通過。
- 不觸碰真實 profile：每次執行皆使用自建一次性 `DSH_HOME`、cwd 與 store，絕不讀寫 `~/.dsh`。
- 不發布、不打標籤、不上傳任何資料：凍結記錄與 Markdown/JUnit 留在你的本機（或 Action 輸出）。
- 不隱含轉發憑證：除非明確使用 `--forward-env`，smoke 始終無憑證。

## 能力對照表

| 你想確認 | 它檢查什麼 | 它不判斷什麼 |
|---|---|---|
| 這個外掛能在 DSH 外完成安裝與啟動嗎？ | 安裝到一次性 profile、驗證 dump-config 補丁層、執行無憑證無頭啟動、解除安裝並清理 | 外掛功能是否好用、輸出是否正確 |
| 這份記錄配得上 pass 嗎？ | 依各階段重新計算 `verdict`；非法 JSON 直接拒收，`fail`/`partial`/`unknown` 回傳非零 | 不輕信與階段證據矛盾的自報判定 |
| 執行完是否留下殘留？ | 自建暫存隔離 → 刪除階梯、宿主 home 隔離斷言、報告字串密鑰／路徑去敏 | 目標依賴是否安全或授權是否合規 |

## 相容性

- DeepSeek Harness：`dsh-v0.4.0-rc.1`（2026-12-18 驗證）
- Node 與執行期需求：見 `package.json#engines`

## 家族與致謝

<details>
<summary>展開全部外掛</summary>

| 外掛 | 狀態 |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 已退役 — 見儲存庫 README |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 已凍結 — 見儲存庫 README |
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
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 已凍結 — 見儲存庫 README |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 已凍結 — 見儲存庫 README |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 已退役 — 見儲存庫 README |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 已退役 — 見儲存庫 README |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>

### 從 DSH Desktop 市場安裝

所有 PerryLink 外掛均可在 DSH Desktop 內建市場中瀏覽：**市場 → 來源 → 新增來源 → 貼上** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **→ 勾選**。安裝仍需通過市場的 npm 身分校驗與你的確認。
