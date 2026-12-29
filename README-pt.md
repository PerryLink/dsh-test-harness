<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness cartão real de resultado de ferramenta (interface Web do DeepSeek Harness): a chamada bash expandida mostrando a saída real de dsh-test-harness run — a saída real com veredicto pass, install / config / uninstall / cleanup em pass e smoke ignorado pela configuração">

<sub>Captura real (2026-12-13, DSH <code>dsh-v0.3.0-rc.1</code>): a interface Web do DeepSeek Harness exibindo o cartão de resultado da ferramenta <code>bash</code> — o comando <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> foi realmente executado neste repositório e o cartão mostra a sua saída genuína (a saída real com veredicto pass, install / config / uninstall / cleanup em pass e smoke ignorado pela configuração); o test drive aponta para um esqueleto demo-plugin criado por <code>dsh-dev new</code>, e <code>--dsh</code> aponta para o CLI real do DSH do checkout de host somente leitura. A sessão foi construída como um fixture v4 validado pelo host a partir dessa saída real, renderizada num <code>DSH_HOME</code> isolado e capturada com Playwright; o comando, os seletores, as asserções e o sha256 estão registrados no <code>capture.json</code> na raiz do repositório. A imagem hero gerada continua a ser um recurso ilustrativo mantido em <code>docs/assets/</code> para links antigos.</sub>

# dsh-test-harness

Versão atual `0.1.19`.

**Rode a checagem de instalação e arranque de um plugin do DeepSeek Harness fora do DeepSeek Harness.**

*Instalar → provar o patch → arrancar sem credenciais → desinstalar → limpar num `DSH_HOME` descartável, com o registro congelado `dsh-test-drive/v1` e os relatórios Markdown/JUnit como a única saída que conta.*

Última verificação: DeepSeek Harness `dsh-v0.4.0-rc.1` (2026-12-24).

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

O `dsh-test-harness` é o lar independente do motor `dsh-test-drive` extraído.
Ele instala um alvo num perfil `DSH_HOME` descartável, verifica que a camada de
patch do bundle realmente montou, executa um smoke de boot sem credenciais,
desinstala o pacote, limpa cada diretório que possui e grava o registro JSON
congelado `dsh-test-drive/v1` mais relatórios Markdown e JUnit.

Este repositório é autocontido: `src/core/` mora aqui, não é preciso checkout do
monorepo, nem import de runtime `@deepseek-ai/*`, nem processo anfitrião do DSH.
A única coisa de que um drive precisa é o CLI `dsh`, o pnpm e acesso de rede para
a instalação do perfil descartável.

- **Começa com Node puro.** O CLI empacota o `zod`; um checkout limpo sobe com
  `node lib/cli.js --version`.
- **Nunca relata sucesso para saída desconhecida.** JSON ausente ou inválido é
  rejeitado; `fail`, `partial` e `unknown` têm todos códigos de saída diferentes de zero.
- **`boot-ok` não é `pass`.** Um boot com saída diferente de zero e sem marcadores de
  falha de carregamento é `partial`; `pass` exige um boot real (`smoke.status=pass`,
  saída 0) ou um smoke pulado explicitamente.
- **Isolamento por construção.** `DSH_HOME` descartável, cwd descartável e store do
  pnpm redirecionado; o perfil do host nunca é lido nem escrito.
- **Relatórios higienizados.** Literais de token, credenciais de URL, cabeçalhos
  bearer e caminhos temporários são redigidos antes de chegar a qualquer relatório.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="estrutura do dsh-test-harness: um alvo de plugin é instalado num DSH_HOME descartável, a camada de patch do dump-config é verificada, um smoke headless sem credenciais o inicia, o pacote é removido e a raiz temporária própria é colocada em quarentena; o registro congelado dsh-test-drive/v1 alimenta os relatórios Markdown/JUnit e o veredicto pass/fail/partial/unknown">
</picture>

*Estrutura: instalar → provar → registrar; `verdict` e o código de saída derivam de `stages[]`, o `render` refaz o veredicto em vez de confiar na declaração do próprio registro, e os rótulos dentro do diagrama são os nomes reais de fases, flags e arquivos, então a mesma imagem serve aos cinco idiomas.*

<!-- automd:npm-downloads -->
> Downloads acumulados no npm: **334** (2026-12-21 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness); contagem bruta do npm incl. CI/espelhos/bots)
<!-- /automd:npm-downloads -->

## Status

- **Fonte da verdade:** este repositório. O pacote foi extraído do monorepo
  `dsh-test-drive` para uma árvore autocontida `src/` + `src/core/`.
- **npm:** o `latest` do npm é `0.1.0` em 2026-12-14, atrás do `0.1.15` local;
  a GitHub Release `v0.1.15` já está publicada. Até a próxima publicação no npm,
  compile a partir do código ou use a GitHub Action.
- **Schema:** congelado em `schema: "dsh-test-drive/v1"`. O kit não adiciona
  campos, então scorers e dashboards existentes continuam funcionando.
- **macOS:** verificado em CI hospedado no GitHub (`macos-latest`, Node 24). A
  máquina da extração não tem hardware macOS, então a execução local em macOS é
  **BLOQUEADA**; o job `macos-latest` do Actions é o resultado autoritativo de macOS.

## Requisitos

| Requisito | Observações |
|---|---|
| Node.js | `^22.19.0` ou `>=24.9.0` |
| CLI `dsh` | qualquer build 0.2.x que ofereça `plugin add` e `--dump-config`; passe `--dsh <caminho>` ou coloque `dsh` no `PATH` |
| Rede | só para a instalação pnpm do perfil descartável |
| pnpm | o gerenciador `dsh plugin` usa o seu próprio pnpm; é preciso um registry funcionando |

## Instalação

Do npm (o `latest` do npm é `0.1.0` em 2026-12-14; o código local é `0.1.15`):

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

Até lá, compile o checkout independente:

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

`lib/cli.js` é uma única entrada ESM autocontida (zod empacotado); a compilação
falha se o zod for externalizado ou se a string de schema congelada faltar.

## Início rápido

```sh
# Um ref do GitHub (o caminho checkout/pack que os autores de plugins realmente publicam)
dsh-test-harness run github:owner/repo#<sha> --dsh /caminho/para/dsh --json out.json

# Um plugin publicado
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /caminho/para/dsh --json out.json

# Um checkout local ou um tarball
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json

# Renderize o par de relatórios de CI a partir do registro assentado
dsh-test-harness render --input out.json --out-dir reports
```

O `render` grava `reports/out.md` (corpo do comentário de PR) e
`reports/out.junit.xml` (entrada do reporter de testes) e então imprime uma linha
JSON com os caminhos absolutos e o veredicto.

## Alvos

| Forma | Exemplo | Observações |
|---|---|---|
| Ref do GitHub | `github:owner/repo#<sha>` | passado para `dsh plugin add` |
| URL git | `git+https://host/repo.git#ref` | qualquer spec git suportado pelo pnpm |
| Registry npm | `npm:name`, `npm:@scope/name@1.2.3` | o marcador `npm:` é removido antes de instalar |
| Caminho local | `./plugin`, `/abs/plugin` | ancorado no diretório de invocação |
| Tarball | `./plugin.tgz` | plugin empacotado |

## O registro de resultado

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

`verdict=pass` exige `smoke.status=pass` com saída 0, ou um smoke pulado
explicitamente. Um boot com saída diferente de zero (`boot-ok`) é **sempre**
`partial`. Uma matriz vazia é `unknown`, nunca `pass`.

### Veredictos

| Veredicto | Significado | Código de saída do `run` |
|---|---|---|
| `pass` | install, camada de patch e uninstall verificados, mais um boot real (`smoke.pass` com saída 0) ou um smoke pulado explicitamente (task vazia / `--no-smoke`) | 0 |
| `fail` | install falhou, o boot encontrou falhas de carregamento (incluindo `Cannot find module`), ou uma asserção de capacidade falhou | 1 |
| `partial` | install passou, mas patch/boot/desinstalação não puderam ser totalmente verificados; `boot-ok` (saída diferente de zero) fica sempre aqui | 2 |
| `unknown` | a combinação de fases não tem regra conclusiva (normalmente o install nunca rodou) | 3 |

## Regras de integridade do `render` (correção P2)

O `render` refaz o veredicto a partir das fases do próprio registro antes de
gravar um relatório. Um registro que **declara `pass` enquanto suas fases dizem
outra coisa** nunca é renderizado em verde:

- qualquer fase falha (`install`, `config`, `smoke`, `capability`, `uninstall` ou
  `cleanup`) → o relatório mostra o `fail` derivado das fases, saída **1**;
- evidência parcial como `patchEffective: false` → o relatório mostra `partial`,
  saída **2**;
- evidência inconclusiva → `unknown`, saída **3**.

Portanto os códigos de saída do `render` são:

| Código | Significado |
|---|---|
| `0` | relatórios gravados a partir de um registro consistente |
| `1` | o registro declarava `pass`, mas uma fase é `fail` |
| `2` | o registro declarava `pass`, mas a evidência das fases é `partial` |
| `3` | o registro declarava `pass`, mas a evidência das fases é inconclusiva |
| `64` | erro de uso |
| `65` | a entrada não é um registro `dsh-test-drive/v1` (incluindo JSON de placeholder) |

JSON de placeholder como `{"note":"replace this step"}` é **rejeitado**, nunca
renderizado como sucesso.

### O que cada fase realmente verifica

1. **install** — `dsh plugin --profile <name> add <target>` no home descartável.
   Se uma fonte git bater na trava `allowBuilds` do pnpm, ela é permitida e a
   instalação é repetida uma vez.
2. **config** — `dsh --profile <name> --dump-config`; o pacote instalado precisa
   aparecer como layer ou como row. Sucesso do install sozinho não basta.
3. **smoke** — uma invocação headless. Saída 0 sem marcadores de falha de
   carregamento é `pass`; uma saída diferente de zero **não é um boot verificado**
   e dá `boot-ok` → veredicto `partial`; falhas de carregamento/módulo
   (`Cannot find module` etc.) o tornam `fail`. Uma task vazia pula a fase inteira
   (install/patch/uninstall ainda dão `pass`).
4. **capability** (opcional) — prova que uma tool/command nomeada está registrada,
   invocada e observada no log de sessão durável. Precisa de uma credencial de
   modelo encaminhada explicitamente; senão a fase é `skipped`, não falha.
5. **uninstall / cleanup** — remove o pacote e sempre executa a escada de
   quarentena → exclusão dos diretórios próprios, inclusive em abortos e erros de
   pipeline.

## GitHub Action

A action mora na raiz do repositório; referencie `@main`, ou fixe a tag publicada
`v0.1.15` para CI reproduzível:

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

| Entrada | Padrão | Propósito |
|---|---|---|
| `target` | — (obrigatório) | mesmas formas de alvo do CLI |
| `headless-task` | `''` | vazio pula a fase de smoke |
| `dsh` | `dsh` | caminho absoluto, comando simples ou `npm:<pkg>@<version>` |
| `node-version` | `24` | Node usado pelo kit |
| `kit-version` | `latest` | só usado quando o checkout não tem kit local |
| `allow-partial` | `false` | `partial` passa só quando permitido explicitamente |

Saídas: `markdown`, `junit`, `verdict`, `result`.

A action instala/compila o kit, roda o drive com `--no-fail`, valida e renderiza o
registro e então **faz o job falhar em `fail` ou `unknown`** (e em `partial` a menos
que `allow-partial: true`). Ela nunca substitui por um resultado de placeholder.

## Modelo de segurança

- **Apenas raízes temporárias próprias.** Cada diretório é criado com `mkdtemp` sob
  o diretório temporário do SO com o prefixo `dsh-test-drive-`, registrado e
  removido pela escada dry-run → rename para quarentena → exclusão. O
  `assertOwned` recusa qualquer outra coisa.
- **Perfil descartável.** O filho recebe `DSH_HOME=<owned root>/home`, um cwd
  descartável e `npm_config_store_dir=<owned root>/store`. O `~/.dsh` real nunca é
  lido nem escrito; o registro afirma `isolation.hostHomeTouched: false`.
- **Sem segredos implícitos.** O adaptador parte do ambiente pai menos os nomes
  com forma de credencial (`/KEY|PASSWORD|SECRET|TOKEN/i`) e todos os nomes
  `DSH_*`; só sobrevivem os valores nomeados com `--forward-env`.
- **Saída higienizada.** Toda string de relatório passa pelos sanitizadores do
  motor; a saída de fase é cortada por bytes e os caminhos temporários são redigidos.

## Estrutura do código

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

A direção das dependências é única: o CLI importa o motor, o motor não importa
nada do DSH (as costuras de tipo vivem em `driver.ts`) e só o `subprocess.ts`
inicia processos. É isso que torna o `dsh-test-harness run` iniciável com Node puro.

## Desenvolvimento

![dsh-test-harness: uma mockup ilustrativo (saída real renderizada) de test drive contra o fixture dsh roteirizado que vem no repositório — install, config, smoke, uninstall e cleanup passam, o registro congelado é gravado e o render emite o par Markdown + JUnit](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*Animado: a saída real do CLI para `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` seguida de `render` (re-executado em 2026-11-21). O `dsh` aqui é o fixture roteirizado que vem no repositório, então o ciclo completo run → registro → relatórios é real sem instalação de rede ou host do DSH; um alvo real usa o mesmo comando com `--dsh /caminho/para/dsh`.*

```sh
npm ci
npm run typecheck      # tsc --noEmit over src/ and tests/
npm test               # vitest: CLI + subprocess specs
npm run build          # tsdown bundle + self-contained bundle guard
npm run verify         # verify lib/cli.js bundles zod and the frozen schema
node lib/cli.js run npm:dsh-score@0.2.28 --json /tmp/out.json
node lib/cli.js render --input /tmp/out.json --out-dir /tmp/reports
```

Os testes usam um `dsh` roteirizado (`tests/fixtures/fake-dsh.mjs`), então o ciclo
completo run → JSON → render é exercitado sem instalação de rede. O teste de
regressão P2 forja `verdict: pass` sobre um install falho e verifica que o
`render` sai com `1` e grava um relatório `fail`.

## CI

O `.github/workflows/ci.yml` roda `npm ci`, typecheck, testes, build e
`node lib/cli.js --version` em:

| Job | Runner | Node |
|---|---|---|
| `test` | `ubuntu-latest`, `windows-latest` | 22, 24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

O job `action` roda a composite action deste repositório de ponta a ponta contra
o `dsh` roteirizado e afirma um veredicto `pass`. O job `macos` existe porque a
máquina da extração não tem hardware macOS (execução local em macOS: BLOCKED); o
CI é a checagem autoritativa de macOS.

## Limites da v0.1

- Um alvo por `run`; matrizes em lote continuam sendo um recurso só do plugin
  (`/testdrive` + `drive-batch`).
- A fase de smoke é sem credenciais por padrão; encaminhar uma credencial de
  modelo é sempre uma decisão explícita de `--forward-env`.
- Windows: o adaptador se recusa a lançar shims `.cmd`/`.bat`/`.ps1` diretamente
  (sem shell). Passe um `.exe`, ou uma entrada JS/ESM (`.js`/`.mjs`/`.cjs`) — as
  entradas JS são lançadas via `node`.
- `--dsh npm:<pkg>@<version>` usa `npm exec --package=… -- dsh`; o npm precisa ser
  resolvível como entrada JS (o adaptador localiza o `npm-cli.js`).
- A GitHub Release `v0.1.15` já está publicada; o `latest` do npm continua `0.1.0` em 2026-12-14.

## Licença

Apache-2.0. O `zod` empacotado é MIT; veja [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## O que ele não faz

- Não testa a lógica, a saída ou o comportamento de negócio do plugin; apenas prova que o ciclo instalar → patch → boot sem credenciais → desinstalar → limpar aconteceu e registra a evidência.
- Não julga qualidade, UX nem segurança — `pass` significa que o ciclo de vida foi verificado, não que o plugin seja bom.
- Não toca um perfil real: cada execução usa seu próprio `DSH_HOME` temporário, cwd e store; o `~/.dsh` do host nunca é lido nem gravado.
- Não publica, não cria tag nem envia nada: o registro congelado e o par Markdown/JUnit ficam na sua máquina (ou nos outputs da Action).
- Não repassa credenciais de forma implícita: a etapa de smoke fica sem credenciais, a menos que `--forward-env` nomeie um valor explicitamente.

## Tabela de capacidades

| O que você pergunta | O que ele verifica | O que ele não julga |
|---|---|---|
| Este plugin instala e inicializa fora do DSH? | Instala o alvo em um perfil descartável, confere a camada de patch no dump-config, roda um boot headless sem credenciais, depois desinstala e limpa | Se os recursos do plugin realmente funcionam, ou se a saída dele está correta |
| Este registro merece um pass? | Recalcula o `verdict` a partir das etapas registradas; JSON desconhecido ou inválido é rejeitado e `fail`/`partial`/`unknown` saem com código diferente de zero | A alegação do próprio registro quando contradiz a evidência das etapas — ele recalcula em vez de confiar |
| O que a execução deixou para trás? | A escada de quarentena → exclusão dos temporários próprios, a asserção de isolamento do home do host e a sanitização de segredos/caminhos temporários em cada string do relatório | Se as dependências do alvo são seguras ou se a licença é aceitável |

## Compatibilidade

- DeepSeek Harness: `dsh-v0.4.0-rc.1` (verificado em 2026-12-18)
- Requisitos de Node e runtime: ver `package.json#engines`


## Família e agradecimentos

<details>
<summary>Expandir todos os plugins</summary>

| Plugin | Estado |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 CONGELADO — ver o README do repositório |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 RETIRADO — ver o README do repositório |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 CONGELADO — ver o README do repositório |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 CONGELADO — ver o README do repositório |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 CONGELADO — ver o README do repositório |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 CONGELADO — ver o README do repositório |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 CONGELADO — ver o README do repo |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 CONGELADO — ver o README do repositório |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 CONGELADO — ver o README do repositório |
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
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 CONGELADO — ver o README do repo |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 CONGELADO — ver o README do repositório |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 CONGELADO — ver o README do repo |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 RETIRADO — ver o README do repositório |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 RETIRADO — ver o README do repositório |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>
