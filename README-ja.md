> **非推奨 / DEPRECATED（2026-12-06）**：本パッケージは互換維持のためのみ残されています。新規利用者は [`dsh-test-drive`](https://github.com/PerryLink/dsh-test-drive) をご利用ください。既定ではプラグイン一覧から非表示です。

<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness 実ツール結果カード（DeepSeek Harness Web UI）：pass 判定となった dsh-test-harness run の実出力">

<sub>実スクリーンショット（2026-12-13、DSH <code>dsh-v0.3.0-rc.1</code>）：DeepSeek Harness Web UI 上の <code>bash</code> ツール結果カード。コマンド <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> を本リポジトリで実際に実行した結果（install / config / uninstall / cleanup が pass、smoke は設定でスキップ、判定 pass）を表示しています。詳細は <code>capture.json</code> に記録されています。</sub>

# dsh-test-harness

現在のバージョン `0.1.19`。

**DeepSeek Harness 本体の外で、プラグインのインストール＆スモーク検証を実行します。**

*使い捨ての `DSH_HOME` 内で「インストール → パッチ適用証明 → 認証なし起動 → アンインストール → 後片付け」を完結し、固定スキーマ `dsh-test-drive/v1` の記録と Markdown / JUnit レポートのみを根拠として出力します。*

最終確認：DeepSeek Harness `dsh-v0.4.0-rc.1`（2026-12-24）。

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

`dsh-test-harness` は `dsh-test-drive` から抽出したエンジンの独立リポジトリです。使い捨ての `DSH_HOME` プロファイルにターゲットを導入し、バンドルパッチ層のマウント確認、認証なしブートスモーク、アンインストール、作成ディレクトリの完全削除を行い、固定スキーマの `dsh-test-drive/v1` JSON と Markdown / JUnit レポートを出力します。

モノレポや `@deepseek-ai/*` ランタイム依存、DSH ホストプロセスは不要で、`dsh` CLI・pnpm・使い捨てインストール用ネットワークのみで動作します。

- **素の Node で起動可能。** CLI に `zod` を同梱（`node lib/cli.js --version`）。
- **不明出力を成功扱いにしない。** 欠損・不正 JSON は拒否され、`fail` / `partial` / `unknown` は非ゼロ終了コードを返します。
- **`boot-ok` は `pass` ではない。** ローダー失敗なしの非ゼロ終了は `partial`、`pass` には終了コード 0 または明示的スキップが必要です。
- **構造的な隔離。** 使い捨て `DSH_HOME`・cwd・pnpm ストアを使用し、ホストプロファイルは一切読み書きしません。
- **レポートのサニタイズ。** トークン・URL 認証情報・Bearer ヘッダ・一時パスを出力前にマスクします。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="dsh-test-harness 構成：導入 → dump-config 検証 → 認証なしスモーク → 削除と隔離清掃 → Markdown/JUnit と判定">
</picture>

*構成：導入 → 証明 → 記録。`verdict` と終了コードは `stages[]` から導出され、`render` は自己申告を鵜呑みにせず再計算します。*

<!-- automd:npm-downloads -->
> npm 累計ダウンロード数：**334**（2026-12-21 ～ 2026-12-21、[公式 API で確認](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness)；CI・ミラー・ボットを含む npm 公式集計）
<!-- /automd:npm-downloads -->

### インストール後の最初の確認

> dsh-test-harness を使って現在のワークスペースをクイック検査し、構造化サマリーを出力する。

## ステータス

- **正規ソース**：本リポジトリ（`src/` + `src/core/`）。
- **npm**：2026-12-14 時点の npm `latest` は `0.1.0`（ローカル `0.1.15` より古い）；GitHub Release `v0.1.15` 公開済み。
- **スキーマ**：`schema: "dsh-test-drive/v1"` で固定。
- **macOS**：GitHub CI（`macos-latest`、Node 24）で検証済み（ローカルはハードウェア不在で **BLOCKED**）。

## 動作要件

| 要件 | 備考 |
|---|---|
| Node.js | `^22.19.0` または `>=24.9.0` |
| `dsh` CLI | `plugin add` と `--dump-config` を備える 0.2.x（`--dsh <path>` または `PATH`） |
| ネットワーク | 使い捨てプロファイルの pnpm インストール時のみ |
| pnpm | `dsh plugin` マネージャが利用するためレジストリ接続が必要 |

## インストール

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

ソースからビルド：

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

## クイックスタート

```sh
dsh-test-harness run github:owner/repo#<sha> --dsh /path/to/dsh --json out.json
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /path/to/dsh --json out.json
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json
dsh-test-harness render --input out.json --out-dir reports
```

`render` は `reports/out.md` と `reports/out.junit.xml` を書き出し、絶対パスと判定を含む 1 行 JSON を出力します。

## 対応ターゲット形式

| 形式 | 例 | 備考 |
|---|---|---|
| GitHub ref | `github:owner/repo#<sha>` | `dsh plugin add` に渡される |
| git URL | `git+https://host/repo.git#ref` | pnpm 対応の任意の git 指定 |
| npm レジストリ | `npm:name`, `npm:@scope/name@1.2.3` | 導入前に `npm:` 接頭辞を除去 |
| ローカルパス | `./plugin`, `/abs/plugin` | 実行ディレクトリ基準 |
| tarball | `./plugin.tgz` | パック済みプラグイン |

## 結果レコード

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

### 判定一覧

| 判定 | 意味 | `run` 終了コード |
|---|---|---|
| `pass` | 導入・パッチ層・削除を検証し、実起動（`smoke.pass` 終了 0）または明示的スモーク省略を確認 | 0 |
| `fail` | 導入失敗、ローダー失敗（`Cannot find module` 等）、または能力アサーション失敗 | 1 |
| `partial` | 導入は通過したがパッチ／起動／削除の完全検証に至らず（`boot-ok` は常にここ） | 2 |
| `unknown` | ステージ組合せに確定ルールなし | 3 |

## `render` 整合性ルール（P2 修正）

`render` は各ステージから判定を再計算し、ステージと矛盾する `pass` を緑表示しません：

| 終了コード | 意味 |
|---|---|
| `0` | 整合するレコードからレポートを出力 |
| `1` | `pass` 申告だが `fail` ステージあり |
| `2` | `pass` 申告だが証跡は `partial` |
| `3` | `pass` 申告だが証跡不確定 |
| `64` | 使用法エラー |
| `65` | 入力が `dsh-test-drive/v1` 形式でない（ダミー JSON 含む） |

### 各ステージの検証内容

1. **install** — 使い捨てホームで `dsh plugin --profile <name> add <target>`（git ソースで pnpm `allowBuilds` に当たった場合は許可追加して 1 回再試行）。
2. **config** — `dsh --profile <name> --dump-config` でレイヤーまたは行に現れることを確認。
3. **smoke** — ヘッドレス起動を 1 回実行（終了 0 = `pass`、非ゼロでローダー異常なし = `boot-ok` → `partial`、ローダー異常 = `fail`、空タスク = スキップ）。
4. **capability**（任意）— 指定ツール／コマンドの登録・呼出をセッションログで確認（認証情報未指定なら `skipped`）。
5. **uninstall / cleanup** — パッケージ削除と一時ディレクトリの隔離 → 削除を確実に実行。

## GitHub Action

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

| 入力 | 既定 | 用途 |
|---|---|---|
| `target` | —（必須） | CLI と同じターゲット形式 |
| `headless-task` | `''` | 空ならスモークをスキップ |
| `dsh` | `dsh` | 絶対パス、コマンド名、または `npm:<pkg>@<version>` |
| `node-version` | `24` | 使用する Node バージョン |
| `kit-version` | `latest` | ローカル kit が無い場合のみ使用 |
| `allow-partial` | `false` | 明示許可時のみ `partial` を通過扱い |

出力：`markdown`、`junit`、`verdict`、`result`。

## セキュリティモデル

- 自己作成の一時ルートのみ操作（`mkdtemp` + `dsh-test-drive-` 接頭辞、隔離 → 削除）。
- 使い捨てプロファイル（`DSH_HOME`・cwd・pnpm ストア分離、`~/.dsh` 不干渉、`isolation.hostHomeTouched: false`）。
- 暗黙のシークレット転送なし（`/KEY|PASSWORD|SECRET|TOKEN/i` と `DSH_*` を除去、`--forward-env` 指定のみ転送）。
- レポート出力からシークレットと一時パスをすべてマスク。

## ソース構成

```
src/core/                  自己完結エンジン（10 モジュール）
  config.ts                既定値 + resolveConfig
  driver.ts                dsh 検出、argv のみ起動、allowBuilds、dump 解析
  drive.ts                 install → config → smoke → capability → uninstall → cleanup
  result.ts                固定 zod スキーマ + verdictOf
  report.ts                Markdown + JUnit レンダラ
  workspace.ts             一時ルートと隔離削除
  capability.ts            セッションログ能力アナライザ
  session-log.ts           マルチフレーム zstd リーダー
  sanitize.ts              シークレット／一時パスマスク
  version.ts               エンジンバージョン

src/cli.ts                 run / render、引数解析、終了コード
src/subprocess.ts          node:child_process アダプタ
action.yml                 複合 GitHub Action
lib/cli.js                 単一ファイルビルド（Action 用にコミット済み）
tests/                     CLI + サブプロセステストと疑似 dsh
```

## 開発

![dsh-test-harness の実行デモ動画](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*`node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` と `render` の実出力から生成したデモ（2026-11-21）。*

```sh
npm ci
npm run typecheck
npm test
npm run build
npm run verify
node lib/cli.js run npm:dsh-score@0.2.28 --json /tmp/out.json
node lib/cli.js render --input /tmp/out.json --out-dir /tmp/reports
```

## CI

| Job | Runner | Node |
|---|---|---|
| `test` | `ubuntu-latest`, `windows-latest` | 22, 24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

## v0.1 の制限

- 1 回の `run` は 1 ターゲットのみ（バッチは `/testdrive` + `drive-batch`）。
- スモークは既定で認証なし（`--forward-env` で明示指定）。
- Windows では `.cmd`/`.bat`/`.ps1` の直接起動を拒否；`.exe` または JS エントリ（`.js`/`.mjs`/`.cjs`）を指定してください。
- `--dsh npm:<pkg>@<version>` は `npm-cli.js` 経由の `npm exec` を使用。
- GitHub Release `v0.1.15` 公開済み（2026-12-14 時点の npm `latest` は `0.1.0`）。

## ライセンス

Apache-2.0。同梱の `zod` は MIT ライセンスです（[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 参照）。

## 行わないこと

- プラグイン固有ロジックや業務出力のテスト（ライフサイクル検証のみ）。
- 品質・UX・セキュリティの評価。
- 実プロファイル `~/.dsh` への読み書き。
- 公開・タグ付け・アップロード。
- `--forward-env` なしの暗黙の認証情報転送。

## 機能対照表

| 確認したいこと | 検査すること | 判定しないこと |
|---|---|---|
| DSH 外で導入・起動できるか？ | 使い捨てプロファイルへの導入、dump-config 検証、認証なしヘッドレス起動、削除と後片付け | プラグイン機能の有用性や出力の正しさ |
| このレコードは `pass` に値するか？ | 各ステージから `verdict` を再計算し、不正 JSON や `fail`/`partial`/`unknown` を非ゼロ終了 | ステージと矛盾する自己申告の `pass` |
| 実行後に残骸は残らないか？ | 隔離 → 削除、ホストホーム隔離アサーション、シークレット／一時パスのマスク | 依存関係の安全性やライセンス適合性 |

## 互換性

- DeepSeek Harness：`dsh-v0.4.0-rc.1`（2026-12-18 確認）
- Node とランタイム要件：`package.json#engines` を参照

## ファミリーと謝辞

<details>
<summary>全プラグインを表示</summary>

| プラグイン | 状態 |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 退役済み — リポジトリ README を参照 |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 凍結済み — リポジトリ README を参照 |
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
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 凍結済み — リポジトリ README を参照 |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 凍結済み — リポジトリ README を参照 |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 退役済み — リポジトリ README を参照 |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 退役済み — リポジトリ README を参照 |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>

### DSH Desktop マーケットプレイスからインストール

すべての PerryLink プラグインは DSH Desktop 内蔵マーケットで閲覧できます：**マーケット → ソース → ソースを追加 →** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **を貼り付け → 選択**。インストール時には引き続き npm 本人確認とユーザー確認が必要です。
