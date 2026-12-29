> **VERALTET / DEPRECATED (2026-12-06)**: Dieses Paket bleibt nur aus Kompatibilitätsgründen erhalten; neue Nutzer sollten [`dsh-test-drive`](https://github.com/PerryLink/dsh-test-drive) verwenden. Dieses Paket ist standardmäßig in Plugin-Listen ausgeblendet.

<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness echte Tool-Ergebniskarte (DeepSeek Harness Web UI): Ausgabe von dsh-test-harness run mit Urteil pass">

<sub>Echter Screenshot (2026-12-13, DSH <code>dsh-v0.3.0-rc.1</code>): DeepSeek Harness Web UI mit der <code>bash</code>-Ergebniskarte — der Befehl <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> wurde real in diesem Repository ausgeführt (Urteil pass, install / config / uninstall / cleanup pass, smoke per Konfiguration übersprungen). Details sind in <code>capture.json</code> dokumentiert.</sub>

# dsh-test-harness

Aktuelle Version `0.1.19`.

**Führe die Installations- und Smoke-Prüfung eines DeepSeek-Harness-Plugins außerhalb von DeepSeek Harness aus.**

*Installieren → Patch-Nachweis → schlüsselloser Start → Deinstallieren → Aufräumen in einem Wegwerf-`DSH_HOME`, mit dem eingefrorenen `dsh-test-drive/v1`-Datensatz und den Markdown/JUnit-Berichten als einzig maßgeblichem Ergebnis.*

Zuletzt verifiziert auf DeepSeek Harness `dsh-v0.4.0-rc.1` (2026-12-24).

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

`dsh-test-harness` ist das eigenständige Repository der aus `dsh-test-drive` extrahierten Engine. Es installiert ein Zielpaket in ein Wegwerf-`DSH_HOME`-Profil, prüft das Einbinden der Bundle-Patch-Schicht, führt einen schlüssellosen Boot-Smoke aus, deinstalliert das Paket, bereinigt alle eigenen Verzeichnisse und schreibt den eingefrorenen `dsh-test-drive/v1`-JSON-Datensatz sowie Markdown- und JUnit-Berichte.

Das Repository ist eigenständig: `src/core/` liegt hier, ohne Monorepo, ohne `@deepseek-ai/*`-Laufzeitimport und ohne DSH-Hostprozess. Benötigt werden nur die `dsh`-CLI, pnpm und Netzwerkzugriff für die Wegwerf-Installation.

- **Startet mit reinem Node.** Die CLI bündelt `zod` (`node lib/cli.js --version`).
- **Meldet niemals Erfolg bei unbekannter Ausgabe.** Fehlendes oder ungültiges JSON wird abgelehnt; `fail`, `partial` und `unknown` enden mit Exit-Code ungleich 0.
- **`boot-ok` ist kein `pass`.** Ein Exit-Code ungleich 0 ohne Loader-Fehler ergibt `partial`; `pass` verlangt Exit 0 oder einen explizit übersprungenen Smoke.
- **Isolation per Konstruktion.** Wegwerf-`DSH_HOME`, Wegwerf-cwd und umgeleiteter pnpm-Store; das Host-Profil wird nie berührt.
- **Bereinigte Berichte.** Token, URL-Zugangsdaten, Bearer-Header und Temp-Pfade werden vor der Ausgabe unkenntlich gemacht.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="dsh-test-harness Struktur: Installation → dump-config → schlüsselloser Smoke → Deinstallation und Bereinigung → Markdown/JUnit-Berichte und Urteil">
</picture>

*Struktur: installieren → beweisen → aufzeichnen; `verdict` und Exit-Code stammen aus `stages[]`, und `render` berechnet das Urteil neu, statt der Selbstangabe zu vertrauen.*

<!-- automd:npm-downloads -->
> Kumulierte npm-Downloads: **334** (2026-12-21 bis 2026-12-21, [offizielle API-Prüfung](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness); offizielle npm-Zählung inkl. CI/Mirrors/Bots)
<!-- /automd:npm-downloads -->

### Erster Test nach der Installation

> Nutze dsh-test-harness für eine Schnellprüfung des aktuellen Arbeitsbereichs mit strukturierter Zusammenfassung.

## Status

- **Single Source of Truth**: dieses Repository (`src/` + `src/core/`).
- **npm**: Stand 2026-12-14 liegt npm `latest` bei `0.1.0` hinter lokalem `0.1.15`; GitHub Release `v0.1.15` ist veröffentlicht.
- **Schema**: eingefroren auf `schema: "dsh-test-drive/v1"`.
- **macOS**: in GitHub CI verifiziert (`macos-latest`, Node 24); lokaler Lauf wegen fehlender Hardware **BLOCKED**.

## Voraussetzungen

| Anforderung | Hinweis |
|---|---|
| Node.js | `^22.19.0` oder `>=24.9.0` |
| `dsh` CLI | Jeder 0.2.x-Build mit `plugin add` und `--dump-config` (`--dsh <path>` oder im `PATH`) |
| Netzwerk | Nur für die pnpm-Installation im Wegwerf-Profil |
| pnpm | Vom `dsh plugin`-Manager genutzt; funktionierende Registry erforderlich |

## Installation

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

Aus den Quellen bauen:

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

## Schnellstart

```sh
dsh-test-harness run github:owner/repo#<sha> --dsh /path/to/dsh --json out.json
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /path/to/dsh --json out.json
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json
dsh-test-harness render --input out.json --out-dir reports
```

`render` schreibt `reports/out.md` und `reports/out.junit.xml` und gibt eine JSON-Zeile mit absoluten Pfaden und Urteil aus.

## Unterstützte Ziele

| Form | Beispiel | Hinweis |
|---|---|---|
| GitHub-Ref | `github:owner/repo#<sha>` | An `dsh plugin add` weitergereicht |
| Git-URL | `git+https://host/repo.git#ref` | Jede von pnpm unterstützte Git-Spec |
| npm-Registry | `npm:name`, `npm:@scope/name@1.2.3` | Präfix `npm:` wird vor der Installation entfernt |
| Lokaler Pfad | `./plugin`, `/abs/plugin` | Relativ zum Aufrufverzeichnis |
| Tarball | `./plugin.tgz` | Gepacktes Plugin |

## Ergebnisdatensatz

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

### Urteile

| Urteil | Bedeutung | `run`-Exit-Code |
|---|---|---|
| `pass` | Installation, Patch-Schicht und Deinstallation verifiziert + echter Start (`smoke.pass` Exit 0) oder explizit übersprungener Smoke | 0 |
| `fail` | Installationsfehler, Loader-Fehler (`Cannot find module`) oder fehlgeschlagene Capability-Assertion | 1 |
| `partial` | Installation ok, aber Patch/Boot/Deinstallation nicht vollständig belegt; `boot-ok` landet immer hier | 2 |
| `unknown` | Keine eindeutige Regel für die Phasenkombination | 3 |

## Integritätsregeln von `render` (P2-Fix)

`render` leitet das Urteil erneut aus den Phasen ab und rendert widersprüchliche `pass`-Behauptungen niemals grün:

| Code | Bedeutung |
|---|---|
| `0` | Berichte aus konsistentem Datensatz geschrieben |
| `1` | Datensatz behauptete `pass`, aber eine Phase ist `fail` |
| `2` | Datensatz behauptete `pass`, aber Belege sind `partial` |
| `3` | Datensatz behauptete `pass`, aber Belege sind nicht eindeutig |
| `64` | Aufruffehler |
| `65` | Eingabe ist kein `dsh-test-drive/v1`-Datensatz (inkl. Platzhalter-JSON) |

### Was die Phasen tatsächlich prüfen

1. **install** — `dsh plugin --profile <name> add <target>` im Wegwerf-Home (mit einmaliger `allowBuilds`-Freigabe bei Git-Quellen).
2. **config** — `dsh --profile <name> --dump-config`; das Paket muss als Schicht oder Zeile erscheinen.
3. **smoke** — ein Headless-Aufruf (Exit 0 = `pass`, Exit ≠ 0 ohne Loader-Fehler = `boot-ok` → `partial`, Loader-Fehler = `fail`, leere Aufgabe = übersprungen).
4. **capability** (optional) — weist Registrierung und Aufruf eines Tools/Befehls im Sitzungslog nach; ohne Zugangsdaten `skipped`.
5. **uninstall / cleanup** — entfernt das Paket und führt stets Quarantäne → Löschen für eigene Temp-Verzeichnisse aus.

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

| Eingabe | Standard | Zweck |
|---|---|---|
| `target` | — (erforderlich) | Gleiche Zielsyntax wie CLI |
| `headless-task` | `''` | Leer überspringt Smoke |
| `dsh` | `dsh` | Absoluter Pfad, Befehl oder `npm:<pkg>@<version>` |
| `node-version` | `24` | Node-Version |
| `kit-version` | `latest` | Nur ohne lokales Kit genutzt |
| `allow-partial` | `false` | `partial` besteht nur bei expliziter Freigabe |

Ausgaben: `markdown`, `junit`, `verdict`, `result`.

## Sicherheitsmodell

- Nur eigene Temp-Verzeichnisse (`mkdtemp` mit Präfix `dsh-test-drive-`, Quarantäne → Löschen).
- Wegwerf-Profil (`DSH_HOME`, cwd, pnpm-Store; `~/.dsh` bleibt unberührt, `isolation.hostHomeTouched: false`).
- Keine impliziten Secrets (`/KEY|PASSWORD|SECRET|TOKEN/i` und `DSH_*` entfernt, außer `--forward-env`).
- Bereinigte Ausgaben (Secrets und Temp-Pfade maskiert).

## Quellcode-Struktur

```
src/core/                  eigenständige Engine (10 Module)
  config.ts                Standards + resolveConfig
  driver.ts                dsh-Suche, argv-only-Spawn, allowBuilds, Dump-Parser
  drive.ts                 install → config → smoke → capability → uninstall → cleanup
  result.ts                eingefrorenes zod-Schema + verdictOf
  report.ts                Markdown- + JUnit-Renderer
  workspace.ts             eigene Temp-Roots, Quarantäne-Leiter
  capability.ts            Sitzungslog-Capability-Analysator
  session-log.ts           Multi-Frame-zstd-Leser
  sanitize.ts              Maskierung von Secrets/Temp-Pfaden
  version.ts               Engine-Version

src/cli.ts                 run / render, Argumente, Exit-Codes
src/subprocess.ts          node:child_process-Adapter
action.yml                 Composite GitHub Action
lib/cli.js                 eingechecktes Einzeldatei-Bundle
tests/                     CLI- + Subprocess-Tests und geskriptetes fake-dsh
```

## Entwicklung

![Animierte Demo von dsh-test-harness](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*Illustratives Mockup aus der echten Ausgabe von `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` gefolgt von `render` (2026-11-21).*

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

## v0.1-Einschränkungen

- Ein Ziel pro `run`; Batch-Matrizen bleiben im Plugin (`/testdrive` + `drive-batch`).
- Smoke standardmäßig schlüssellos (`--forward-env` explizit erforderlich).
- Windows: kein direktes Starten von `.cmd`/`.bat`/`.ps1`; `.exe` oder JS-Einstieg (`.js`/`.mjs`/`.cjs`) übergeben.
- `--dsh npm:<pkg>@<version>` nutzt `npm exec` über `npm-cli.js`.
- GitHub Release `v0.1.15` veröffentlicht; npm `latest` Stand 2026-12-14 noch `0.1.0`.

## Lizenz

Apache-2.0. Das gebündelte `zod` steht unter MIT; siehe [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Was es nicht tut

- Prüft nicht die Fachlogik des Plugins, sondern nur den Lebenszyklus install → patch → schlüsselloser Boot → uninstall → cleanup.
- Bewertet weder Qualität noch UX oder Sicherheit.
- Berührt niemals das echte Profil `~/.dsh`.
- Veröffentlicht, taggt und lädt nichts hoch.
- Leitet ohne `--forward-env` keine Zugangsdaten weiter.

## Fähigkeitstabelle

| Deine Frage | Was geprüft wird | Was nicht bewertet wird |
|---|---|---|
| Lässt sich dieses Plugin außerhalb von DSH installieren und starten? | Installation im Wegwerf-Profil, dump-config-Prüfung, schlüsselloser Headless-Boot, Deinstallation und Bereinigung | Ob die Funktionen des Plugins korrekt oder nützlich sind |
| Verdient dieser Datensatz ein `pass`? | Berechnet `verdict` neu aus den Phasen; lehnt ungültiges JSON ab und beendet bei `fail`/`partial`/`unknown` mit Exit ≠ 0 | Vertraut keinem selbst behaupteten `pass` bei widersprechenden Phasen |
| Was bleibt nach dem Lauf zurück? | Quarantäne → Löschen, Host-Home-Isolationsassertion, Maskierung von Secrets/Temp-Pfaden | Sicherheit der Abhängigkeiten oder Lizenzkonformität |

## Kompatibilität

- DeepSeek Harness: `dsh-v0.4.0-rc.1` (verifiziert am 2026-12-18)
- Node und Laufzeit: siehe `package.json#engines`

## Familie & Danksagung

<details>
<summary>Alle Plugins anzeigen</summary>

| Plugin | Status |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 Eingefroren — siehe README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 Eingestellt — siehe README |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 Eingefroren — siehe README |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 Eingefroren — siehe README |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 Eingefroren — siehe README |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 Eingefroren — siehe README |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 Eingefroren — siehe README |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 Eingefroren — siehe README |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 Eingefroren — siehe README |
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
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 Eingefroren — siehe README |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 Eingefroren — siehe README |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 Eingefroren — siehe README |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 Eingestellt — siehe README |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 Eingestellt — siehe README |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>

### Installation aus dem DSH Desktop Marketplace

Alle PerryLink-Plugins lassen sich im integrierten DSH Desktop Marketplace durchsuchen: **Marketplace → Quellen → Quelle hinzufügen →** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **einfügen → auswählen**. Die Installation erfordert weiterhin die npm-Identitätsprüfung und deine Bestätigung.
