> **УСТАРЕЛО / DEPRECATED (2026-12-06)**: пакет сохранён только для совместимости; новым пользователям рекомендуется [`dsh-test-drive`](https://github.com/PerryLink/dsh-test-drive). Пакет по умолчанию скрыт из списка плагинов.

<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness реальная карточка результата инструмента (DeepSeek Harness Web UI): вывод dsh-test-harness run с вердиктом pass">

<sub>Реальный скриншот (2026-12-13, DSH <code>dsh-v0.3.0-rc.1</code>): карточка результата инструмента <code>bash</code> в DeepSeek Harness Web UI — команда <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> действительно выполнялась в этом репозитории (вердикт pass, install / config / uninstall / cleanup pass, smoke пропущен по конфигурации). Сессия собрана как валидированная хостом фикстура v4, отрендерена в изолированном <code>DSH_HOME</code> и снята через Playwright; подробности зафиксированы в <code>capture.json</code>.</sub>

# dsh-test-harness

Текущая версия `0.1.19`.

**Запускайте проверку установки и дымовой тест плагина DeepSeek Harness вне DeepSeek Harness.**

*Установка → проверка патча → запуск без учётных данных → удаление → очистка в одноразовом `DSH_HOME`, где единственным значимым результатом служат замороженная запись `dsh-test-drive/v1` и отчёты Markdown/JUnit.*

Последняя проверка на DeepSeek Harness `dsh-v0.4.0-rc.1` (2026-12-24).

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

`dsh-test-harness` — автономный репозиторий движка, выделенного из `dsh-test-drive`. Он устанавливает целевой плагин в одноразовый профиль `DSH_HOME`, проверяет реальное подключение слоя патча бандла, выполняет дымовой запуск без учётных данных, удаляет пакет, очищает созданные каталоги и записывает JSON-запись `dsh-test-drive/v1` плюс отчёты Markdown и JUnit.

Репозиторий автономен: `src/core/` находится здесь, без монорепозитория, без runtime-импортов `@deepseek-ai/*` и без процесса хоста DSH. Нужны только `dsh` CLI, pnpm и сеть для одноразовой установки.

- **Запускается чистым Node.** CLI включает `zod` (`node lib/cli.js --version`).
- **Не выдаёт неизвестный вывод за успех.** Отсутствующий или невалидный JSON отклоняется; `fail`, `partial` и `unknown` дают ненулевой код возврата.
- **`boot-ok` — не `pass`.** Ненулевой запуск без ошибок загрузчика считается `partial`; для `pass` нужен реальный выход 0 или явный пропуск smoke.
- **Изоляция по конструкции.** Одноразовый `DSH_HOME`, cwd и store pnpm; реальный профиль хоста никогда не читается и не изменяется.
- **Очищенные отчёты.** Токены, учётные данные в URL, заголовки Bearer и временные пути маскируются до вывода.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="Структура dsh-test-harness: установка → dump-config → smoke без ключей → удаление и очистка → отчёты Markdown/JUnit и вердикт">
</picture>

*Структура: установить → доказать → записать; `verdict` и код возврата вычисляются из `stages[]`, а `render` пересчитывает вердикт заново вместо доверия самодекларации.*

<!-- automd:npm-downloads -->
> Всего загрузок на npm: **334** (с 2026-12-21 по 2026-12-21, [официальный API](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness); официальный подсчёт npm, включая CI/зеркала/ботов)
<!-- /automd:npm-downloads -->

### Первая команда после установки

> Используйте dsh-test-harness для быстрой проверки текущего рабочего пространства и вывода структурированной сводки.

## Статус

- **Источник истины**: этот репозиторий (`src/` + `src/core/`).
- **npm**: на 2026-12-14 `latest` на npm — `0.1.0`, позади локального `0.1.15`; GitHub Release `v0.1.15` опубликован.
- **Схема**: заморожена на `schema: "dsh-test-drive/v1"`.
- **macOS**: проверено в GitHub CI (`macos-latest`, Node 24); локальный прогон **BLOCKED** из-за отсутствия оборудования macOS.

## Требования

| Требование | Примечание |
|---|---|
| Node.js | `^22.19.0` или `>=24.9.0` |
| `dsh` CLI | Любая сборка 0.2.x с `plugin add` и `--dump-config` (`--dsh <path>` или в `PATH`) |
| Сеть | Только для установки pnpm в одноразовый профиль |
| pnpm | Используется менеджером `dsh plugin`, требуется доступ к реестру |

## Установка

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

Сборка из исходников:

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

## Быстрый старт

```sh
dsh-test-harness run github:owner/repo#<sha> --dsh /path/to/dsh --json out.json
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /path/to/dsh --json out.json
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json
dsh-test-harness render --input out.json --out-dir reports
```

`render` создаёт `reports/out.md` и `reports/out.junit.xml`, после чего печатает одну JSON-строку с абсолютными путями и вердиктом.

## Поддерживаемые цели

| Форма | Пример | Примечание |
|---|---|---|
| GitHub ref | `github:owner/repo#<sha>` | Передаётся в `dsh plugin add` |
| git URL | `git+https://host/repo.git#ref` | Любая git-спецификация pnpm |
| Реестр npm | `npm:name`, `npm:@scope/name@1.2.3` | Префикс `npm:` удаляется перед установкой |
| Локальный путь | `./plugin`, `/abs/plugin` | Относительно текущего каталога |
| Tarball | `./plugin.tgz` | Упакованный плагин |

## Запись результата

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

### Вердикты

| Вердикт | Значение | Код возврата `run` |
|---|---|---|
| `pass` | Установка, слой патча и удаление подтверждены + успешный запуск (`smoke.pass`, exit 0) или явный пропуск smoke | 0 |
| `fail` | Сбой установки, ошибки загрузчика (`Cannot find module`) или провал проверки возможностей | 1 |
| `partial` | Установка прошла, но патч/запуск/удаление подтверждены не полностью; `boot-ok` всегда здесь | 2 |
| `unknown` | Нет однозначного правила для комбинации этапов | 3 |

## Правила целостности `render` (исправление P2)

`render` пересчитывает вердикт по этапам и никогда не рисует зелёным запись, которая заявляет `pass` вопреки этапам:

| Код | Значение |
|---|---|
| `0` | Отчёты записаны по согласованной записи |
| `1` | Заявлено `pass`, но один из этапов `fail` |
| `2` | Заявлено `pass`, но доказательства `partial` |
| `3` | Заявлено `pass`, но доказательства неопределённые |
| `64` | Ошибка аргументов |
| `65` | Вход не соответствует `dsh-test-drive/v1` (включая заглушечный JSON) |

### Что проверяют этапы

1. **install** — `dsh plugin --profile <name> add <target>` в одноразовом home (с единоразовым разрешением `allowBuilds` для git-источников).
2. **config** — `dsh --profile <name> --dump-config`; пакет должен появиться в слоях.
3. **smoke** — один headless-запуск (exit 0 = `pass`, ненулевой без ошибок загрузчика = `boot-ok` → `partial`, ошибка загрузчика = `fail`, пустая задача = пропуск).
4. **capability** (опционально) — проверка регистрации и вызова инструмента/команды в логе сессии; без учётных данных — `skipped`.
5. **uninstall / cleanup** — удаление пакета и гарантированный карантин → удаление временного каталога.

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

| Вход | По умолчанию | Назначение |
|---|---|---|
| `target` | — (обязательно) | Формат цели как в CLI |
| `headless-task` | `''` | Пустое значение пропускает smoke |
| `dsh` | `dsh` | Абсолютный путь, команда или `npm:<pkg>@<version>` |
| `node-version` | `24` | Версия Node |
| `kit-version` | `latest` | Используется при отсутствии локального kit |
| `allow-partial` | `false` | `partial` проходит только при явном разрешении |

Выходы: `markdown`, `junit`, `verdict`, `result`.

## Модель безопасности

- Только собственные временные каталоги (`mkdtemp` с префиксом `dsh-test-drive-`, карантин → удаление).
- Одноразовый профиль (`DSH_HOME`, cwd, store pnpm; `~/.dsh` не затрагивается, `isolation.hostHomeTouched: false`).
- Никаких неявных секретов (`/KEY|PASSWORD|SECRET|TOKEN/i` и `DSH_*` удаляются, кроме `--forward-env`).
- Очистка всех строк отчёта от секретов и временных путей.

## Структура исходного кода

```
src/core/                  автономный движок (10 модулей)
  config.ts                значения по умолчанию + resolveConfig
  driver.ts                поиск dsh, запуск без shell, allowBuilds, разбор dump
  drive.ts                 install → config → smoke → capability → uninstall → cleanup
  result.ts                замороженная zod-схема + verdictOf
  report.ts                рендереры Markdown + JUnit
  workspace.ts             временные каталоги и карантинная очистка
  capability.ts            анализатор возможностей лога сессии
  session-log.ts           чтение многокадрового zstd-лога
  sanitize.ts              маскирование секретов и путей
  version.ts               версия движка

src/cli.ts                 run / render, разбор аргументов, коды возврата
src/subprocess.ts          адаптер node:child_process
action.yml                 составной GitHub Action
lib/cli.js                 собранный однофайловый бандл
tests/                     тесты CLI + subprocess и сценарный fake dsh
```

## Разработка

![Анимация работы dsh-test-harness](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*Иллюстрация на основе реального вывода `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` и `render` (2026-11-21).*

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

## Ограничения v0.1

- Одна цель за запуск (`run`); пакетные матрицы остаются в плагине (`/testdrive` + `drive-batch`).
- Smoke без ключей по умолчанию (`--forward-env` задаётся явно).
- Windows: прямой запуск `.cmd`/`.bat`/`.ps1` запрещён; передавайте `.exe` или JS-вход (`.js`/`.mjs`/`.cjs`).
- `--dsh npm:<pkg>@<version>` использует `npm exec` через `npm-cli.js`.
- GitHub Release `v0.1.15` опубликован; npm `latest` на 2026-12-14 — `0.1.0`.

## Лицензия

Apache-2.0. Встроенный `zod` распространяется под MIT; см. [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Чего он не делает

- Не тестирует бизнес-логику плагина — только жизненный цикл install → patch → boot → uninstall → cleanup.
- Не оценивает качество, UX и безопасность.
- Не трогает реальный профиль `~/.dsh`.
- Ничего не публикует, не тегирует и не загружает.
- Не передаёт учётные данные без `--forward-env`.

## Таблица возможностей

| Вопрос | Что проверяется | Что не оценивается |
|---|---|---|
| Установится и запустится ли плагин вне DSH? | Установка в одноразовый профиль, проверка dump-config, headless-запуск без ключей, удаление и очистка | Работают ли функции плагина и корректен ли его вывод |
| Заслуживает ли запись `pass`? | Пересчитывает `verdict` по этапам; отклоняет невалидный JSON и возвращает ненулевой код при `fail`/`partial`/`unknown` | Не верит самодекларации вопреки этапам |
| Что осталось после прогона? | Карантин → удаление, утверждение изоляции хоста, очистка секретов и путей | Безопасность зависимостей и лицензии |

## Совместимость

- DeepSeek Harness: `dsh-v0.4.0-rc.1` (проверено 2026-12-18)
- Node и рантайм: см. `package.json#engines`

## Семейство и благодарности

<details>
<summary>Показать все плагины</summary>

| Плагин | Статус |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 Заморожен — см. README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 Выведен из эксплуатации — см. README |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 Заморожен — см. README |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 Заморожен — см. README |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 Заморожен — см. README |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 Заморожен — см. README |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 Заморожен — см. README |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 Заморожен — см. README |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 Заморожен — см. README |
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
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 Заморожен — см. README |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 Заморожен — см. README |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 Заморожен — см. README |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 Выведен из эксплуатации — см. README |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 Выведен из эксплуатации — см. README |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>

### Установка из маркетплейса DSH Desktop

Все плагины PerryLink доступны во встроенном маркетплейсе DSH Desktop: **Маркетплейс → Источники → Добавить источник → вставить** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **→ выбрать**. Установка по-прежнему требует проверки npm-идентичности и вашего подтверждения.
