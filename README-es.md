<div align="center">

<img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-tool-card-2026-12-13.png" width="100%" alt="dsh-test-harness tarjeta real de resultado de herramienta (interfaz Web de DeepSeek Harness): la llamada bash expandida mostrando la salida real de dsh-test-harness run — la salida real con veredicto pass, install / config / uninstall / cleanup en pass y smoke omitido por configuración">

<sub>Captura real (2026-12-13, DSH <code>dsh-v0.3.0-rc.1</code>): la interfaz Web de DeepSeek Harness mostrando la tarjeta de resultado de la herramienta <code>bash</code> — el comando <code>node lib/cli.js run /tmp/cli-card-demo --dsh &lt;dsh-shim&gt; --no-smoke --json &lt;out.json&gt;</code> se ejecutó de verdad en este repositorio y la tarjeta muestra su salida real (la salida real con veredicto pass, install / config / uninstall / cleanup en pass y smoke omitido por configuración); el test drive apunta a un esqueleto demo-plugin creado por <code>dsh-dev new</code>, y <code>--dsh</code> apunta al CLI real de DSH del checkout de host de solo lectura. La sesión se construyó como un fixture v4 validado por el host a partir de esa salida real, se renderizó bajo un <code>DSH_HOME</code> aislado y se capturó con Playwright; el comando, los selectores, las aserciones y el sha256 están en <code>capture.json</code>, en la raíz del repositorio. La imagen hero generada sigue siendo un recurso ilustrativo conservado en <code>docs/assets/</code> para enlaces antiguos.</sub>

# dsh-test-harness

Versión actual `0.1.19`.

**Ejecuta la comprobación de instalación y arranque de un plugin de DeepSeek Harness fuera de DeepSeek Harness.**

*Instalar → probar el parche → arrancar sin credenciales → desinstalar → limpiar en un `DSH_HOME` desechable, con el registro congelado `dsh-test-drive/v1` y los informes Markdown/JUnit como única salida que cuenta.*

Última verificación: DeepSeek Harness `dsh-v0.4.0-rc.1` (2026-12-24).

[English](README.md) · [简体中文](README-zh.md) · [繁體中文](README-zh-TW.md) · [Français](README-fr.md) · [Русский](README-ru.md) · [Español](README-es.md) · [Português](README-pt.md) · [Deutsch](README-de.md) · [日本語](README-ja.md) · [हिन्दी](README-hi.md)

[![ci](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PerryLink/dsh-test-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

`dsh-test-harness` es el hogar independiente del motor `dsh-test-drive` extraído.
Instala un objetivo en un perfil `DSH_HOME` desechable, verifica que la capa de
parche del bundle se haya montado de verdad, ejecuta un arranque en frío sin
credenciales, desinstala el paquete, limpia cada directorio que posee y escribe
el registro JSON congelado `dsh-test-drive/v1` más informes Markdown y JUnit.

Este repositorio es autocontenido: `src/core/` vive aquí, no hace falta ningún
checkout del monorepo, ninguna importación de runtime `@deepseek-ai/*` ni ningún
proceso anfitrión de DSH. Lo único que necesita un drive es el CLI `dsh`, pnpm y
acceso de red para la instalación del perfil desechable.

- **Arranca con Node a secas.** El CLI lleva `zod` empaquetado; un checkout limpio
  arranca con `node lib/cli.js --version`.
- **Nunca informa éxito ante salida desconocida.** El JSON ausente o inválido se
  rechaza; `fail`, `partial` y `unknown` tienen todos códigos de salida distintos de cero.
- **`boot-ok` no es `pass`.** Un arranque con salida distinta de cero y sin marcadores
  de fallo de carga es `partial`; `pass` exige un arranque real (`smoke.status=pass`,
  salida 0) o un smoke omitido explícitamente.
- **Aislamiento por construcción.** `DSH_HOME` desechable, cwd desechable y store de
  pnpm redirigido; el perfil anfitrión nunca se lee ni se escribe.
- **Informes saneados.** Los literales de token, las credenciales de URL, las
  cabeceras bearer y las rutas temporales se redactan antes de llegar a cualquier informe.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-dark.svg">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-flow-v5-light.svg" width="100%" alt="estructura de dsh-test-harness: un objetivo de plugin se instala en un DSH_HOME desechable, se comprueba la capa de parche de dump-config, un smoke headless sin credenciales lo arranca, luego se elimina el paquete y se pone en cuarentena la raíz temporal propia; el registro congelado dsh-test-drive/v1 alimenta los informes Markdown/JUnit y el veredicto pass/fail/partial/unknown">
</picture>

*Estructura: instalar → probar → registrar; `verdict` y el código de salida se derivan de `stages[]`, `render` vuelve a plegar el veredicto en vez de fiarse de la afirmación del propio registro, y las etiquetas dentro del diagrama son los nombres reales de fases, flags y ficheros, así que la misma imagen sirve para los cinco idiomas.*

<!-- automd:npm-downloads -->
> Descargas acumuladas en npm: **334** (2026-12-21 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-12-21:2026-12-21/dsh-test-harness); conteo bruto de npm incl. CI/espejos/bots)
<!-- /automd:npm-downloads -->

## Estado

- **Fuente de verdad:** este repositorio. El paquete se extrajo del monorepo
  `dsh-test-drive` a un árbol autocontenido `src/` + `src/core/`.
- **npm:** el `latest` de npm es `0.1.0` al 2026-12-14, por detrás del `0.1.15` local;
  la GitHub Release `v0.1.15` ya está publicada. Hasta la próxima publicación en npm,
  compila desde el código o usa la GitHub Action.
- **Schema:** congelado en `schema: "dsh-test-drive/v1"`. El kit no añade campos,
  así que los scorers y dashboards existentes siguen funcionando.
- **macOS:** verificado en CI alojado en GitHub (`macos-latest`, Node 24). La
  máquina de extracción no tiene hardware macOS, así que la ejecución local en
  macOS está **BLOQUEADA**; el job `macos-latest` de Actions es el resultado
  autoritativo para macOS.

## Requisitos

| Requisito | Notas |
|---|---|
| Node.js | `^22.19.0` o `>=24.9.0` |
| CLI `dsh` | cualquier build 0.2.x que ofrezca `plugin add` y `--dump-config`; pasa `--dsh <ruta>` o pon `dsh` en `PATH` |
| Red | solo para la instalación pnpm del perfil desechable |
| pnpm | el gestor `dsh plugin` usa su propio pnpm; hace falta un registry operativo |

## Instalación

Desde npm (el `latest` de npm es `0.1.0` al 2026-12-14; el código local es `0.1.15`):

```sh
npm install -g dsh-test-harness
dsh-test-harness --version
```

Mientras tanto, compila el checkout independiente:

```sh
git clone https://github.com/PerryLink/dsh-test-harness.git
cd dsh-test-harness
npm ci
npm run build
node lib/cli.js --version
```

`lib/cli.js` es una única entrada ESM autocontenida (zod empaquetado); la
compilación falla si zod se externaliza o si falta la cadena de schema congelada.

## Inicio rápido

```sh
# Un ref de GitHub (la ruta checkout/pack que los autores de plugins publican de verdad)
dsh-test-harness run github:owner/repo#<sha> --dsh /ruta/a/dsh --json out.json

# Un plugin publicado
dsh-test-harness run npm:dsh-score@0.2.28 --dsh /ruta/a/dsh --json out.json

# Un checkout local o un tarball
dsh-test-harness run ./my-plugin --json out.json
dsh-test-harness run ./my-plugin.tgz --json out.json

# Renderiza el par de informes de CI desde el registro asentado
dsh-test-harness render --input out.json --out-dir reports
```

`render` escribe `reports/out.md` (cuerpo del comentario de PR) y
`reports/out.junit.xml` (entrada del reporter de tests), y luego imprime una
línea JSON con las rutas absolutas y el veredicto.

## Objetivos

| Forma | Ejemplo | Notas |
|---|---|---|
| Ref de GitHub | `github:owner/repo#<sha>` | se pasa a `dsh plugin add` |
| URL git | `git+https://host/repo.git#ref` | cualquier spec git soportado por pnpm |
| Registry npm | `npm:name`, `npm:@scope/name@1.2.3` | el marcador `npm:` se elimina antes de instalar |
| Ruta local | `./plugin`, `/abs/plugin` | anclada al directorio de invocación |
| Tarball | `./plugin.tgz` | plugin empaquetado |

## El registro de resultados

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

`verdict=pass` exige `smoke.status=pass` con salida 0, o un smoke omitido
explícitamente. Un arranque distinto de cero (`boot-ok`) es **siempre** `partial`.
Una matriz vacía es `unknown`, nunca `pass`.

### Veredictos

| Veredicto | Significado | Código de salida de `run` |
|---|---|---|
| `pass` | install, capa de parche y uninstall verificados, más un arranque real (`smoke.pass` con salida 0) o un smoke omitido explícitamente (task vacía / `--no-smoke`) | 0 |
| `fail` | falló install, el arranque encontró fallos de carga (incluido `Cannot find module`), o falló una aserción de capacidad | 1 |
| `partial` | install pasó pero el parche/arranque/desinstalación no pudieron verificarse del todo; `boot-ok` (salida distinta de cero) siempre está aquí | 2 |
| `unknown` | la combinación de fases no tiene regla concluyente (normalmente install nunca se ejecutó) | 3 |

## Reglas de integridad de `render` (arreglo P2)

`render` vuelve a plegar el veredicto a partir de las fases del propio registro
antes de escribir un informe. Un registro que **afirma `pass` mientras sus fases
dicen otra cosa** nunca se renderiza en verde:

- cualquier fase fallida (`install`, `config`, `smoke`, `capability`, `uninstall` o
  `cleanup`) → el informe muestra el `fail` derivado de las fases, salida **1**;
- evidencia parcial como `patchEffective: false` → el informe muestra `partial`,
  salida **2**;
- evidencia no concluyente → `unknown`, salida **3**.

Por tanto los códigos de salida de `render` son:

| Código | Significado |
|---|---|
| `0` | informes escritos desde un registro consistente |
| `1` | el registro afirmaba `pass` pero una fase es `fail` |
| `2` | el registro afirmaba `pass` pero la evidencia de fases es `partial` |
| `3` | el registro afirmaba `pass` pero la evidencia de fases no es concluyente |
| `64` | error de uso |
| `65` | la entrada no es un registro `dsh-test-drive/v1` (incluido JSON de relleno) |

Un JSON de relleno como `{"note":"replace this step"}` se **rechaza**, nunca se
renderiza como éxito.

### Qué comprueba cada fase en realidad

1. **install** — `dsh plugin --profile <name> add <target>` en el home desechable.
   Si una fuente git activa la puerta `allowBuilds` de pnpm, se permite y se
   reintenta una vez.
2. **config** — `dsh --profile <name> --dump-config`; el paquete instalado debe
   aparecer como layer o como row. El éxito de install por sí solo no basta.
3. **smoke** — una invocación headless. Salida 0 sin marcadores de fallo de carga
   es `pass`; una salida distinta de cero **no es un arranque verificado** y da
   `boot-ok` → veredicto `partial`; los fallos de carga/módulo (`Cannot find module`
   etc.) lo convierten en `fail`. Una task vacía omite la fase entera
   (install/parche/uninstall siguen dando `pass`).
4. **capability** (opcional) — demuestra que una tool/command concreta está
   registrada, se invoca y se observa en el log de sesión duradero. Necesita una
   credencial de modelo reenviada explícitamente; si no, la fase es `skipped`, no fallida.
5. **uninstall / cleanup** — elimina el paquete y ejecuta siempre la escalera de
   cuarentena → borrado de los directorios propios, incluso en abortos y errores
   de pipeline.

## GitHub Action

La action vive en la raíz del repositorio; referencia `@main`, o fija la etiqueta
publicada `v0.1.15` para una CI reproducible:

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

| Entrada | Por defecto | Propósito |
|---|---|---|
| `target` | — (obligatorio) | mismas formas de objetivo que el CLI |
| `headless-task` | `''` | vacío omite la fase de smoke |
| `dsh` | `dsh` | ruta absoluta, comando simple o `npm:<pkg>@<version>` |
| `node-version` | `24` | Node que usa el kit |
| `kit-version` | `latest` | solo se usa cuando el checkout no tiene kit local |
| `allow-partial` | `false` | `partial` pasa solo si se permite explícitamente |

Salidas: `markdown`, `junit`, `verdict`, `result`.

La action instala/compila el kit, ejecuta el drive con `--no-fail`, valida y
renderiza el registro, y luego **hace fallar el job ante `fail` o `unknown`** (y
ante `partial` salvo `allow-partial: true`). Nunca sustituye un resultado por relleno.

## Modelo de seguridad

- **Solo raíces temporales propias.** Cada directorio se crea con `mkdtemp` bajo el
  directorio temporal del SO con el prefijo `dsh-test-drive-`, se registra y se
  elimina mediante la escalera dry-run → rename a cuarentena → borrado.
  `assertOwned` rechaza cualquier otra cosa.
- **Perfil desechable.** El hijo recibe `DSH_HOME=<owned root>/home`, un cwd
  desechable y `npm_config_store_dir=<owned root>/store`. El `~/.dsh` real nunca se
  lee ni se escribe; el registro afirma `isolation.hostHomeTouched: false`.
- **Sin secretos implícitos.** El adaptador parte del entorno padre menos los
  nombres con forma de credencial (`/KEY|PASSWORD|SECRET|TOKEN/i`) y todos los
  nombres `DSH_*`; solo sobreviven los valores nombrados con `--forward-env`.
- **Salida saneada.** Cada cadena de informe pasa por los sanitizadores del motor;
  la salida de fase se recorta por bytes y las rutas temporales se redactan.

## Estructura del código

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

La dirección de dependencias es única: el CLI importa el motor, el motor no
importa nada de DSH (las costuras de tipo viven en `driver.ts`) y solo
`subprocess.ts` inicia procesos. Eso es lo que hace que `dsh-test-harness run` pueda
arrancar con Node a secas.

## Desarrollo

![dsh-test-harness: una mockup ilustrativo (salida real renderizada) de test drive contra el fixture dsh con guion incluido en el repo — install, config, smoke, uninstall y cleanup pasan, se escribe el registro congelado y render emite el par Markdown + JUnit](https://raw.githubusercontent.com/PerryLink/dsh-test-harness/main/docs/assets/dsh-test-harness-demo.gif)

*Animado: la salida real del CLI para `node lib/cli.js run npm:dsh-example@1.0.0 --dsh tests/fixtures/fake-dsh.mjs` seguida de `render` (re-ejecutado el 2026-11-21). El `dsh` aquí es el fixture con guion incluido en el repo, así que el ciclo completo run → registro → informes es real sin instalación de red ni host de DSH; un objetivo real usa el mismo comando con `--dsh /ruta/a/dsh`.*

```sh
npm ci
npm run typecheck      # tsc --noEmit over src/ and tests/
npm test               # vitest: CLI + subprocess specs
npm run build          # tsdown bundle + self-contained bundle guard
npm run verify         # verify lib/cli.js bundles zod and the frozen schema
node lib/cli.js run npm:dsh-score@0.2.28 --json /tmp/out.json
node lib/cli.js render --input /tmp/out.json --out-dir /tmp/reports
```

Los tests usan un `dsh` con guion (`tests/fixtures/fake-dsh.mjs`), así que el ciclo
completo run → JSON → render se ejercita sin instalación de red. El test de
regresión P2 falsifica `verdict: pass` sobre un install fallido y comprueba que
`render` sale con `1` y escribe un informe `fail`.

## CI

`.github/workflows/ci.yml` ejecuta `npm ci`, typecheck, tests, build y
`node lib/cli.js --version` en:

| Job | Runner | Node |
|---|---|---|
| `test` | `ubuntu-latest`, `windows-latest` | 22, 24 |
| `macos` | `macos-latest` | 24 |
| `action` | `ubuntu-latest` | 24 |

El job `action` ejecuta de extremo a extremo la composite action de este
repositorio contra el `dsh` con guion y afirma un veredicto `pass`. El job
`macos` existe porque la máquina de extracción no tiene hardware macOS
(ejecución local en macOS: BLOCKED); CI es la comprobación autoritativa en macOS.

## Límites de v0.1

- Un objetivo por `run`; las matrices por lotes siguen siendo una función solo del
  plugin (`/testdrive` + `drive-batch`).
- La fase de smoke no usa credenciales por defecto; reenviar una credencial de
  modelo es siempre una decisión explícita de `--forward-env`.
- Windows: el adaptador se niega a lanzar shims `.cmd`/`.bat`/`.ps1` directamente
  (sin shell). Pasa un `.exe` o una entrada JS/ESM (`.js`/`.mjs`/`.cjs`) — las
  entradas JS se lanzan a través de `node`.
- `--dsh npm:<pkg>@<version>` usa `npm exec --package=… -- dsh`; npm debe poder
  resolverse como entrada JS (el adaptador localiza `npm-cli.js`).
- La GitHub Release `v0.1.15` ya está publicada; el `latest` de npm sigue en `0.1.0` al 2026-12-14.

## Licencia

Apache-2.0. El `zod` empaquetado es MIT; ver [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Lo que no hace

- No prueba la lógica, la salida ni el comportamiento de negocio del plugin; solo demuestra que ocurrió el ciclo install → patch → arranque sin credenciales → desinstalación → limpieza y deja la evidencia registrada.
- No juzga la calidad, la UX ni la seguridad: `pass` significa que el ciclo de vida quedó verificado, no que el plugin sea bueno.
- No toca un perfil real: cada ejecución usa su propio `DSH_HOME` temporal, cwd y store; el `~/.dsh` del host nunca se lee ni se escribe.
- No publica, no etiqueta ni sube nada: el registro congelado y el par Markdown/JUnit se quedan en tu máquina (o en los outputs de la Action).
- No reenvía credenciales de forma implícita: la etapa de smoke va sin credenciales salvo que `--forward-env` nombre un valor explícitamente.

## Tabla de capacidades

| Lo que preguntas | Qué comprueba | Qué no juzga |
|---|---|---|
| ¿Este plugin se instala y arranca fuera de DSH? | Instala el objetivo en un perfil desechable, verifica la capa de patch en el dump-config, ejecuta un arranque headless sin credenciales y después desinstala y limpia | Si las funciones del plugin realmente operan, o si su salida es correcta |
| ¿Este registro merece un pass? | Recalcula el `verdict` a partir de las etapas registradas; el JSON desconocido o inválido se rechaza y `fail`/`partial`/`unknown` salen con código distinto de cero | La afirmación del propio registro cuando contradice la evidencia de las etapas: recalcula en vez de confiar |
| ¿Qué dejó la ejecución detrás? | La escalera de cuarentena → borrado de los temporales propios, la aserción de aislamiento del home del host y la sanitización de secretos/rutas temporales en cada cadena del informe | Si las dependencias del objetivo son seguras o si su licencia es aceptable |

## Compatibilidad

- DeepSeek Harness: `dsh-v0.4.0-rc.1` (verificado el 2026-12-18)
- Requisitos de Node y runtime: ver `package.json#engines`


## Familia y agradecimientos

<details>
<summary>Desplegar todos los plugins</summary>

| Plugin | Estado |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 RETIRADO — ver el README del repositorio |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 CONGELADO — ver el README del repo |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 CONGELADO — ver el README del repositorio |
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
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 CONGELADO — ver el README del repo |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 CONGELADO — ver el README del repo |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 RETIRADO — ver el README del repositorio |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 RETIRADO — ver el README del repositorio |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>
