> **OBSOLÈTE / DEPRECATED (2026-12-06)** : ce paquet est conservé uniquement pour compatibilité ; les nouveaux utilisateurs doivent utiliser [`dsh-test-drive`](https://github.com/PerryLink/dsh-test-drive). Ce paquet est masqué par défaut dans les listes de plugins.

<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness carte réelle de résultat d'outil (DeepSeek Harness Web UI) : appel bash montrant la sortie réelle de dsh-test-harness run avec verdict pass">

<sub>Capture réelle (2026-12-13, DSH <code>dsh-v0.3.0-rc.1</code>) : l'interface Web DeepSeek Harness affichant la carte de résultat <code>bash</code> — la commande <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> a réellement été exécutée dans ce dépôt (verdict pass, install / config / uninstall / cleanup pass et smoke ignoré par configuration). La session a été construite comme fixture v4 validée par l'hôte, rendue dans un <code>DSH_HOME</code> isolé et capturée avec Playwright ; les détails sont dans <code>capture.json</code>.</sub>

# dsh-test-harness

Version actuelle `0.1.19`.

**Exécutez le test d'installation et de démarrage d'un plugin DeepSeek Harness en dehors de DeepSeek Harness.**

*Installer → prouver le patch → démarrer sans identifiants → désinstaller → nettoyer dans un `DSH_HOME` jetable, avec l'enregistrement figé `dsh-test-drive/v1` et les rapports Markdown/JUnit comme seule sortie qui compte.*

Dernière vérification sur DeepSeek Harness `dsh-v0.4.0-rc.1` (2026-12-24).

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

`dsh-test-harness` est le dépôt autonome du moteur extrait de `dsh-test-drive`. Il installe une cible dans un profil `DSH_HOME` jetable, vérifie que la couche de patch du bundle est réellement montée, exécute un démarrage sans identifiants, désinstalle le paquet, nettoie tous les répertoires créés et écrit l'enregistrement JSON figé `dsh-test-drive/v1` ainsi que les rapports Markdown et JUnit.

Ce dépôt est autonome : `src/core/` réside ici, sans checkout monorepo, sans import runtime `@deepseek-ai/*` et sans processus hôte DSH. Seuls le CLI `dsh`, pnpm et l'accès réseau pour l'installation jetable sont nécessaires.

- **Démarre avec Node seul.** La CLI embarque `zod` (`node lib/cli.js --version`).
- **Ne déclare jamais un succès sur sortie inconnue.** JSON manquant ou invalide rejeté ; `fail`, `partial` et `unknown` renvoient des codes de sortie non nuls.
- **`boot-ok` n'est pas `pass`.** Un démarrage non nul sans marqueur d'échec chargeur vaut `partial` ; `pass` exige un démarrage réel (exit 0) ou un smoke explicitement ignoré.
- **Isolation par construction.** `DSH_HOME` jetable, cwd jetable, store pnpm redirigé ; le profil hôte n'est jamais lu ni modifié.
- **Rapports assainis.** Jetons, identifiants d'URL, en-têtes Bearer et chemins temporaires sont masqués avant écriture.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="Structure dsh-test-harness : installation → dump-config → smoke sans clé → désinstallation et nettoyage → rapports Markdown/JUnit et verdict">
</picture>

*Structure : installer → prouver → enregistrer ; `verdict` et le code de sortie dérivent de `stages[]`, et `render` recalcule le verdict au lieu de faire confiance à l'auto-déclaration.*

<!-- automd:npm-downloads -->
> Téléchargements npm cumulés : **334** (2026-12-21 au 2026-12-21, [vérification API officielle](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness) ; métrique officielle npm incluant CI/miroirs/bots)
<!-- /automd:npm-downloads -->

### Premier essai après installation

> Utilisez dsh-test-harness pour exécuter une vérification rapide sur l'espace de travail courant et produire un résumé structuré.

## État

- **Source de vérité** : ce dépôt (extrait du monorepo `dsh-test-drive` en arborescence autonome `src/` + `src/core/`).
- **npm** : au 2026-12-14, `latest` sur npm est `0.1.0` derrière le local `0.1.15` ; la release GitHub `v0.1.15` est publiée.
- **Schéma** : figé à `schema: "dsh-test-drive/v1"`.
- **macOS** : vérifié sur GitHub CI (`macos-latest`, Node 24) ; l'exécution locale macOS est **BLOCKED** faute de matériel.

## Prérequis

| Prérequis | Notes |
|---|---|
| Node.js | `^22.19.0` ou `>=24.9.0` |
| CLI `dsh` | Toute version 0.2.x fournissant `plugin add` et `--dump-config` (`--dsh <path>` ou sur `PATH`) |
| Réseau | Uniquement pour l'installation pnpm du profil jetable |
| pnpm | Utilisé par `dsh plugin` ; nécessite un registre accessible |

## Installation

Depuis npm (au 2026-12-14, `latest` est `0.1.0`, la source locale est `0.1.15`) :

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

Ou depuis les sources :

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

`lib/cli.js` est une entrée ESM autonome (zod embarqué) ; la compilation échoue si zod est externalisé ou si le schéma figé manque.

## Démarrage rapide

```sh
# Référence GitHub
dsh-test-harness run github:owner/repo#<sha> --dsh /path/to/dsh --json out.json

# Plugin publié
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /path/to/dsh --json out.json

# Dossier local ou archive tarball
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json

# Générer la paire de rapports CI
dsh-test-harness render --input out.json --out-dir reports
```

`render` écrit `reports/out.md` et `reports/out.junit.xml`, puis affiche une ligne JSON avec les chemins absolus et le verdict.

## Cibles supportées

| Forme | Exemple | Notes |
|---|---|---|
| Référence GitHub | `github:owner/repo#<sha>` | Passée à `dsh plugin add` |
| URL git | `git+https://host/repo.git#ref` | Toute spec git supportée par pnpm |
| Registre npm | `npm:name`, `npm:@scope/name@1.2.3` | Le préfixe `npm:` est retiré avant installation |
| Chemin local | `./plugin`, `/abs/plugin` | Résolu depuis le répertoire courant |
| Archive | `./plugin.tgz` | Plugin empaqueté |

## Enregistrement de résultat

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

`verdict=pass` exige `smoke.status=pass` (exit 0) ou un smoke explicitement ignoré. Un démarrage non nul (`boot-ok`) vaut **toujours** `partial`. Une matrice vide vaut `unknown`, jamais `pass`.

### Verdicts

| Verdict | Signification | Code de sortie `run` |
|---|---|---|
| `pass` | Installation, couche patch et désinstallation vérifiées + démarrage réel (`smoke.pass` exit 0) ou smoke ignoré (`--no-smoke` / tâche vide) | 0 |
| `fail` | Échec d'installation, erreur de chargeur (`Cannot find module`) ou échec d'assertion de capacité | 1 |
| `partial` | Installation réussie mais patch/démarrage/désinstallation non prouvés intégralement ; `boot-ok` est toujours ici | 2 |
| `unknown` | Combinaison d'étapes non concluante (souvent installation non exécutée) | 3 |

## Règles d'intégrité de `render` (correctif P2)

`render` recalcule le verdict à partir des étapes avant d'écrire un rapport. Un enregistrement qui **déclare `pass` alors que ses étapes disent le contraire** n'est jamais rendu en vert :

- toute étape en échec → `fail`, exit **1** ;
- preuve partielle (`patchEffective: false`) → `partial`, exit **2** ;
- preuve non concluante → `unknown`, exit **3**.

Codes de sortie de `render` :

| Code | Signification |
|---|---|
| `0` | Rapports écrits depuis un enregistrement cohérent |
| `1` | Déclare `pass` mais une étape est `fail` |
| `2` | Déclare `pass` mais preuve `partial` |
| `3` | Déclare `pass` mais preuve non concluante |
| `64` | Erreur d'usage |
| `65` | Entrée non conforme à `dsh-test-drive/v1` (y compris JSON factice) |

Un JSON factice tel que `{"note":"replace this step"}` est **rejeté**.

### Ce que chaque étape vérifie réellement

1. **install** — `dsh plugin --profile <name> add <target>` dans le home jetable (avec autorisation et réessai unique si pnpm bloque `allowBuilds` sur une source git).
2. **config** — `dsh --profile <name> --dump-config` ; le paquet installé doit apparaître comme couche ou ligne.
3. **smoke** — une exécution sans interface. Exit 0 sans erreur de chargeur = `pass` ; sortie non nulle = `boot-ok` → `partial` ; erreur chargeur/module = `fail`. Une tâche vide ignore l'étape.
4. **capability** (optionnel) — prouve l'enregistrement et l'appel d'un outil/commande dans le journal de session ; exige un identifiant modèle explicite, sinon `skipped`.
5. **uninstall / cleanup** — supprime le paquet et exécute toujours la séquence quarantaine → suppression, même en cas d'erreur.

## GitHub Action

L'action se trouve à la racine du dépôt ; utilisez `@main` ou la balise `v0.1.15` :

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

| Entrée | Défaut | Rôle |
|---|---|---|
| `target` | — (requis) | Même syntaxe que la CLI |
| `headless-task` | `''` | Vide = ignore le smoke |
| `dsh` | `dsh` | Chemin absolu, commande ou `npm:<pkg>@<version>` |
| `node-version` | `24` | Version Node utilisée |
| `kit-version` | `latest` | Utilisé seulement sans kit local |
| `allow-partial` | `false` | `partial` ne passe que si autorisé explicitement |

Sorties : `markdown`, `junit`, `verdict`, `result`. L'action échoue sur `fail` ou `unknown` (et sur `partial` sauf `allow-partial: true`).

## Modèle de sécurité

- **Répertoires temporaires possédés uniquement** (`mkdtemp` avec préfixe `dsh-test-drive-`, quarantaine puis suppression).
- **Profil jetable** (`DSH_HOME`, cwd et `npm_config_store_dir` isolés ; `~/.dsh` intact avec `isolation.hostHomeTouched: false`).
- **Aucun secret implicite** (variables `/KEY|PASSWORD|SECRET|TOKEN/i` et `DSH_*` retirées sauf `--forward-env`).
- **Sortie assainie** (troncature et masquage des secrets et chemins temporaires).

## Organisation des sources

```
src/core/                  moteur autonome (10 modules)
  config.ts                valeurs par défaut + resolveConfig (sans Schemastery)
  driver.ts                localisation dsh, spawn argv-only, allowBuilds, parse dump
  drive.ts                 install → config → smoke → capability → uninstall → cleanup
  result.ts                schéma zod figé + verdictOf
  report.ts                rendus Markdown + JUnit
  workspace.ts             racines temp possédées, échelle de quarantaine
  capability.ts            analyseur de capacités de journal de session
  session-log.ts           lecteur de session zstd multi-trames
  sanitize.ts              masquage secrets/chemins temp
  version.ts               version du moteur

src/cli.ts                 run / render, arguments, codes de sortie
src/subprocess.ts          adaptateur node:child_process
action.yml                 GitHub Action composite
lib/cli.js                 bundle mono-fichier commité pour l'Action
tests/                     tests CLI + subprocess et faux dsh scripté
```

## Développement

![Démonstration animée de dsh-test-harness](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*Maquette illustrative issue de la sortie réelle de `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` suivie de `render` (2026-11-21).*

```sh
npm ci
npm run typecheck      # tsc --noEmit sur src/ et tests/
npm test               # vitest : CLI + subprocess
npm run build          # bundle tsdown + garde autonome
npm run verify         # vérifie zod et le schéma figé dans lib/cli.js
node lib/cli.js run npm:dsh-score@0.2.28 --json /tmp/out.json
node lib/cli.js render --input /tmp/out.json --out-dir /tmp/reports
```

## CI

| Job | Runner | Node |
|---|---|---|
| `test` | `ubuntu-latest`, `windows-latest` | 22, 24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

## Limites v0.1

- Une cible par `run` (les matrices par lots restent dans le plugin `/testdrive` + `drive-batch`).
- Smoke sans clé par défaut (`--forward-env` explicite requis).
- Windows : refuse de lancer `.cmd`/`.bat`/`.ps1` directement ; passer un `.exe` ou un point d'entrée JS (`.js`/`.mjs`/`.cjs`).
- `--dsh npm:<pkg>@<version>` repose sur `npm exec` via `npm-cli.js`.
- Release GitHub `v0.1.15` publiée ; npm `latest` encore `0.1.0` au 2026-12-14.

## Licence

Apache-2.0. Le module embarqué `zod` est sous licence MIT ; voir [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Ce qu'il ne fait pas

- Ne teste pas la logique métier du plugin, uniquement le cycle install → patch → boot sans clé → uninstall → cleanup.
- N'évalue ni la qualité, ni l'UX, ni la sécurité.
- Ne touche jamais votre profil réel `~/.dsh`.
- Ne publie, ne tague et ne téléverse rien.
- Ne transmet aucun identifiant sans `--forward-env`.

## Tableau des capacités

| Votre question | Ce qui est vérifié | Ce qui n'est pas jugé |
|---|---|---|
| Ce plugin s'installe-t-il et démarre-t-il hors DSH ? | Installation jetable, vérification dump-config, boot headless sans clé, désinstallation et nettoyage | Si les fonctionnalités du plugin sont utiles ou correctes |
| Cet enregistrement mérite-t-il pass ? | Recalcule `verdict` depuis les étapes ; rejette JSON invalide et échoue sur `fail`/`partial`/`unknown` | Ne fait pas confiance à un `pass` contredit par les étapes |
| Que reste-t-il après l'exécution ? | Quarantaine → suppression, assertion d'isolation hôte et assainissement des chaînes | Sécurité des dépendances ou conformité de licence |

## Compatibilité

- DeepSeek Harness : `dsh-v0.4.0-rc.1` (vérifié le 2026-12-18)
- Node et runtime : voir `package.json#engines`

## Famille et remerciements

<details>
<summary>Afficher tous les plugins</summary>

| Plugin | Statut |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 Gelé — voir le README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 Retiré — voir le README |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 Gelé — voir le README |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 Gelé — voir le README |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 Gelé — voir le README |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 Gelé — voir le README |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 Gelé — voir le README |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 Gelé — voir le README |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 Gelé — voir le README |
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
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 Gelé — voir le README |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 Gelé — voir le README |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 Gelé — voir le README |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 Retiré — voir le README |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 Retiré — voir le README |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>

### Installer depuis la marketplace DSH Desktop

Tous les plugins PerryLink peuvent être parcourus dans la marketplace intégrée de DSH Desktop : **Marketplace → Sources → Ajouter une source → coller** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **→ sélectionner**. L'installation reste soumise à la vérification d'identité npm et à votre confirmation.
