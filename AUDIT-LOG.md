# AUDIT-LOG.md

Auditoría de endurecimiento del fork `angelcontreras/skills-registry`, ejecutada
siguiendo `skills-registry-hardening-claude-code.md`.

## Fase 1 — Verificación del repo

- Fecha: 2026-07-13
- Rama de trabajo: `claude/skills-registry-hardening-40b6a2` (worktree dedicado;
  no se crea una rama `hardening` separada porque este worktree ya cumple ese rol).
- Prerrequisitos: `go 1.25.4`, `git 2.49.0`, `gh 2.88.1` — todos presentes.
  `gh auth status`: logueado como `angelcontreras`, scopes `gist, read:org, repo, workflow`
  (cuenta personal, permisos amplios — ver hallazgo 2.4).
- `git status`: limpio, sin cambios pendientes.
- Remotes (ya correctos, sin cambios necesarios):
  - `origin` → `https://github.com/angelcontreras/skills-registry.git`
  - `upstream` → `https://github.com/nikships/skills-registry.git`
- **Punto auditado**: `main` local y `upstream/main` son idénticos, ambos en
  `cc5995c` ("docs: add skills-registry promo video"). No hay drift que reportar
  todavía — el diff de Fase 7 empezará limpio.

## Fase 2 — Auditoría de código (solo lectura)

### 2.1 Resolución del repo en `update`

- `cli/cmd/skills-registry/update.go:28` — `defaultUpdateRepo = "nikships/skills-registry"`,
  **hardcodeado a upstream**.
- Override disponible hoy vía flag `--repo` (update.go:88): funciona sin parche,
  ej. `skills-registry update --repo angelcontreras/skills-registry`.
- **No existe** la variable de entorno `SKILLS_REGISTRY_REPO` en ningún lugar del
  código (grep sin resultados) — el runbook la asumía como posible mecanismo
  existente; no lo es.
- `SKILLS_REGISTRY_AUTO_UPDATE` (main.go:167) está apagado por defecto y solo
  actúa si se exporta explícitamente. Cumplir la regla del runbook ("no exportar
  esta variable") es trivial, no requiere parche.
- **Veredicto: dispara el parche condicional 3.1.**

### 2.2 Escritura de skills en disco (path traversal / zip-slip)

- **Camino de escritura** (local → GitHub, `Publish` / `PushTreeViaGit`):
  `validateRelPath` (`cli/internal/registry/registry.go:712`) rechaza `..`, rutas
  absolutas, cadenas vacías y letras de unidad de Windows. Se aplica a cada
  archivo antes de subir el blob y antes de `git add`. Sólido, ya cubierto.
- **Camino de lectura** (GitHub → cache local / dot-folders, `Get` /
  `downloadRecursive` / `getViaMirror` / `copyTree`): **no hay un equivalente
  explícito a `validateRelPath`**. La seguridad es implícita: `downloadRecursive`
  usa el nombre de entrada que devuelve la API de Contents de GitHub
  (`e.Name`, registry.go:284), y git no permite crear una entrada de árbol
  llamada `..` o con `/` — así que la API nunca podría devolver ese nombre en
  la práctica. `copyTree` (mirror.go:298) usa `os.ReadDir`, que solo devuelve
  nombres reales de archivos ya materializados en disco.
- El import local de terceros (`add.go`, flag `--source`) sí tiene un guard
  explícito y bien construido: `validateLocalSourcePath` (add.go:363) rechaza
  backslashes, separadores codificados (`%2f`), `~`, rutas absolutas y
  segmentos `..`.
- **Veredicto: no hay hueco activo, pero sí una asimetría** — el camino de
  escritura tiene un guard nombrado y testeado; el de lectura depende de
  garantías implícitas de git/GitHub en vez de una validación en código.
  Dado tu modelo de amenaza (mayoría de skills propias, terceros revisados a
  mano antes de importarse), el riesgo real es bajo. Lo dejo como parche
  **opcional** de defensa en profundidad en 3.3, no como algo forzoso.

### 2.3 Semántica destructiva de `remove`

- **Confirmado, y más específico de lo que el runbook suponía.**
  `cli/cmd/skills-registry/remove.go:77`:
  `runRemoveCmd(cmd.Context(), args[0], yes || shouldAutoYes())`.
- `shouldAutoYes()` (`cli/cmd/skills-registry/list.go:250`) devuelve `true`
  cuando **`--json` Y stdin no es una TTY** se cumplen a la vez — no basta con
  `--json` solo. Si corres `skills-registry --json remove foo` desde una
  terminal interactiva, sigue mostrando el prompt de confirmación.
- El caso real que salta la confirmación es exactamente el de un agente
  automatizando el binario con stdin en pipe (`--json` + no-TTY) — el mismo
  patrón que usarían tus propios agentes que tocan automatizaciones sensibles.
  La misma función también controla `add` y `sync`.
- **Veredicto: dispara el parche condicional 3.2. Recomendado dado tu contexto
  de agentes automatizados.**

### 2.4 Uso de `gh` y scopes del token

Comandos `gh` invocados por el binario:
- `gh auth status` (registry.go:63) — solo lectura.
- `gh auth setup-git --hostname github.com` (registry.go:783) — solo en el
  bootstrap/wizard (`PushTreeViaGit`), configura el credential helper.
- `gh repo create <name> --<visibility> --description ...` (registry.go:559) —
  solo en el wizard, creación única del repo de registro.
- `gh api <endpoint>` genérico (registry.go:1099) usado para:
  - `GET repos/{repo}/contents/...` — lectura de archivos (get/list/sync)
  - `GET repos/{repo}/git/ref/heads/{branch}`, `GET .../git/commits/{sha}` — lectura de refs
  - `POST repos/{repo}/git/trees`, `POST .../git/commits`, `POST .../git/blobs` — escritura atómica (publish)
  - `PATCH repos/{repo}/git/refs/heads/{branch}` — mueve el puntero de rama
  - `PUT repos/{repo}/contents/{path}` — escritura de un solo archivo
  - `GET repos/{repo}` — metadata del repo

**Permisos implicados:** lectura y escritura completas de contenido y datos git
sobre el repo objetivo, más creación de repos. Equivale al scope OAuth `repo`
clásico. Tu token actual (`gh auth status`) ya tiene `repo` — más `workflow`,
`read:org`, `gist`, que el binario **nunca usa**.

**Veredicto: confirma la recomendación de la Fase 6.1** — vale la pena un
token acotado solo al repo de registro (fine-grained PAT con permisos de
Contents + Administration sobre ese único repo, o una cuenta dedicada) en vez
de tu `gh` personal amplio. Acción gateada al punto de parada 3, no se toca
sin tu confirmación.

### 2.5 Endpoints de red

Todos los hosts referenciados en el código Go de `cli/`:

| Host | Dónde | ¿Llamada real o solo texto? |
|---|---|---|
| `api.github.com` | `update.go` (`latestReleaseTag`), y transitivamente vía `gh api` | Real (update manual, y todo el tráfico `gh`) |
| `github.com` | descarga de tarball de release (`update.go`), `git clone`/`git push` (mirror.go, registry.go, add.go) | Real |
| `cli.github.com` | registry.go:57 | Solo texto — hint de instalación cuando falta `gh` |
| `git-scm.com` | bootstrap.go, registry.go | Solo texto — hint de instalación cuando falta `git` |
| `raw.githubusercontent.com/nikships/skills-registry/...` | `skillmd.go:44`, dentro del `SKILL.md` generado | Solo texto — un one-liner sugerido *dentro del contenido que se le muestra a un agente*, el binario nunca lo descarga |
| `mcp.skills-registry.dev` | `bootstrap/install.go` (constante `HostedMCPURL`), `skillmd.go`, `wizard_steps.go` | **Solo texto** — se imprime como snippet para que el usuario lo pegue en su propio cliente MCP; el binario nunca se conecta a este host |

**Veredicto:** coincide con lo esperado (`github.com` / `api.github.com` para
tráfico real). No se encontró telemetría oculta ni llamadas a terceros. La
regla "no configurar el MCP hosted" se cumple automáticamente mientras no
pegues ese snippet en tu config — el CLI no lo hace por ti.

### 2.6 Dependencias

Directas (`cli/go.mod`, Go 1.24.5):

- `github.com/atotto/clipboard v0.1.4`
- `github.com/charmbracelet/bubbles v0.21.0`
- `github.com/charmbracelet/bubbletea v1.3.10`
- `github.com/charmbracelet/lipgloss v1.1.0`
- `github.com/mattn/go-runewidth v0.0.16`
- `github.com/spf13/cobra v1.10.1`
- `gopkg.in/yaml.v3 v3.0.1`

Todas mainstream y activamente mantenidas (el stack Charmbracelet, cobra, y
yaml.v3 — las mismas librerías que usa el propio `gh` de GitHub). Transitivas
son el árbol habitual de Charmbracelet/cobra (ansi, termenv, x/sys, x/text,
sahilm/fuzzy, etc.) — nada exótico ni sin mantenimiento visible a simple vista.
No se hizo auditoría exhaustiva de transitivas (fuera de alcance del runbook).

## Resumen de hallazgos condicionales

| # | Hallazgo | ¿Dispara parche? |
|---|---|---|
| 2.1 | `update` hardcodeado a `nikships/skills-registry`, sin env var, con `--repo` como override manual ya funcional | Sí — Fase 3.1 |
| 2.2 | Escritura (Publish) validada; lectura (Get/download) sin guard explícito pero protegida implícitamente por semántica git | Opcional — Fase 3.3, defensa en profundidad |
| 2.3 | `remove`/`add`/`sync` saltan confirmación solo cuando `--json` + stdin no-TTY coinciden (no con `--json` solo) | Sí — Fase 3.2 |
| 2.4 | Token `gh` personal con scope `repo` (+ workflow/read:org/gist no usados) | Acción en Fase 6.1, no un parche de código |
| 2.5 | Sin hosts de terceros ocultos; `mcp.skills-registry.dev` solo aparece como texto, nunca se contacta | Sin acción |
| 2.6 | Dependencias directas todas mainstream y mantenidas | Sin acción |

**PUNTO DE PARADA 1 — resuelto, aprobado para pasar a Fase 3.**

## Corrección a un hallazgo de la Fase 2

Al implementar el parche 3.2 encontré que mi hallazgo 2.3 original era
**incompleto** — lo corrijo aquí para que el registro quede preciso:

Había afirmado que `remove` solo salta la confirmación cuando `--json` Y
stdin no-TTY coinciden (vía `shouldAutoYes()`). Eso es cierto para
`add`/`sync`, pero **no** para `remove`: al leer `runRemove` con más cuidado,
la puerta real es `!yes && !quietMode`, donde `quietMode` es literalmente
`jsonout.Enabled()` — **sin ningún chequeo de TTY**. Confirmé además que
`jsonout.Enabled()` (`cli/internal/jsonout/jsonout.go:55`) es puro estado de
flag, no depende de la terminal. Es decir: la afirmación original del
runbook era correcta — `--json` solo, en cualquier contexto (interactivo o
no), saltaba la confirmación de `remove` y borraba de inmediato. Mi lectura
inicial fue demasiado optimista; quedó corregida antes de decidir el parche,
así que no cambia la recomendación (3.2 seguía siendo necesario), pero sí el
nivel de riesgo real que tenías.

## Fase 3 — Parches aplicados

Rama de trabajo: `claude/skills-registry-hardening-40b6a2` (worktree
dedicado, ver nota de Fase 1). Todos los parches verificados con
`gofmt -l`, `go vet`, `staticcheck`, `deadcode -test`, `gocyclo -over 15`, y
`go test ./...` — todo en verde.

### 3.1 — Pin de `update` a este fork

**Qué:** `cli/cmd/skills-registry/update.go`
- `defaultUpdateRepo`: `"nikships/skills-registry"` → `"angelcontreras/skills-registry"`.
- Nueva función `resolveDefaultUpdateRepo()`: lee `SKILLS_REGISTRY_REPO`
  (trim + no-vacío) antes de caer al valor hardcodeado. Se usa tanto para el
  valor por defecto del flag `--repo` (`newUpdateCmd`) como para el fallback
  dentro de `performUpdate` cuando `opts.repo == ""` — este segundo punto es
  el que usa `runAutoUpdate` (llama a `performUpdate` con `updateOpts{}`
  vacío), así que la variable de entorno cubre ambos caminos de entrada con
  un solo cambio.
- Precedencia: flag `--repo` explícito > `SKILLS_REGISTRY_REPO` > constante.
- Texto de ayuda (`Long`) y `README.md`/`docs/registry.md` actualizados para
  documentar el nuevo default y la variable de entorno.

**Por qué:** hallazgo 2.1 — el repo estaba hardcodeado a upstream sin
mecanismo de env var. Ahora un `skills-registry update` en blanco jamás baja
un binario compilado de código que no revisaste tú, y sigues pudiendo
apuntar a upstream explícitamente con `--repo nikships/skills-registry` si
alguna vez lo necesitas.

**Tests añadidos** (`update_test.go`): `TestDefaultUpdateRepoPinnedToFork`,
`TestResolveDefaultUpdateRepoPrefersEnv`, `TestPerformUpdateFallsBackToEnvRepo`.

**No se tocó:** `SKILLS_REGISTRY_AUTO_UPDATE` sigue apagado por defecto
(`main.go:167`), ninguna lógica ahí cambió.

### 3.2 — Contener `remove` destructivo

**Qué:** `cli/cmd/skills-registry/remove.go`
- `newRemoveCmd`'s `RunE`: `yes || shouldAutoYes()` → `yes` (se quita la
  auto-promoción; `shouldAutoYes()` sigue existiendo y sigue siendo usada
  por `add`/`sync`, que no estaban en el alcance de este parche).
- `runRemove`: la rama `if !yes && !quietMode { confirmRemove(...) }` pasa a:
  `if !yes { if quietMode { return error } else { confirmRemove(...) } }`.
  Es decir, `--json` sin `--yes` ahora **falla con un error explícito**
  (`"remove is destructive and requires confirmation: pass --yes..."`) en
  vez de borrar en silencio o intentar (y fallar) renderizar un prompt TUI.
- Texto de ayuda, `README.md` y `docs/registry.md` actualizados para
  reflejar que `--json` ya NO implica `--yes` en `remove` (a diferencia de
  `sync`, que sigue auto-promoviendo bajo `--json` + stdin no-TTY).

**Por qué:** hallazgo 2.3 (corregido arriba) — cualquier invocación con
`--json` borraba sin confirmación, sin importar TTY. Dado tu contexto de
agentes automatizando tareas sensibles, un `--json` mal encadenado (o un
agente que añade `--json` por costumbre a todos sus comandos) ya no puede
borrar un skill del registro sin que alguien haya pasado `--yes` a
propósito.

**Tests:** reemplacé `TestRunRemoveSkipsConfirmWhenQuietMode` (afirmaba el
comportamiento viejo) por `TestRunRemoveRefusesWithoutYesInQuietMode`
(confirma el error, y que `client.Delete` nunca se invoca — el stub de `gh`
solo tiene scriptado el `Resolve`, así que cualquier llamada extra haría
fallar el test) y `TestRunRemoveProceedsWithYesInQuietMode` (caso positivo:
`--json --yes` sigue funcionando sin prompt, para no romper a quien ya pasa
`--yes` explícito).

### 3.3 — Validación de rutas en el camino de lectura

**No aplicado.** Como se documentó en el hallazgo 2.2, el camino de lectura
(`Get`/`downloadRecursive`/`getViaMirror`) depende de garantías implícitas
de git (no se pueden crear entradas de árbol `..` o con `/`) en vez de un
guard explícito como `validateRelPath`. Quedó como opcional en el runbook y
el riesgo real es bajo dado tu flujo de revisión manual para skills de
terceros — lo dejo pendiente a tu criterio en vez de tocar código que ya
funciona de forma segura, aunque implícita.

## Fase 4 — Compilación desde el código de este fork

- Fecha: 2026-07-13.
- Commit compilado: `86ee28e947d4696d974fc60cf59c6ec318b6c8c1` (HEAD de
  `claude/skills-registry-hardening-40b6a2`, incluye los 4 commits de Fase 3
  sobre el punto auditado `cc5995c`).
- Comando (paquete `main` en `cli/cmd/skills-registry`, módulo Go separado
  bajo `cli/`, corrido con cwd en `cli/`):
  ```
  go build -trimpath -ldflags "-s -w -X main.version=local-86ee28e" \
    -o ./dist/skills-registry ./cmd/skills-registry
  ```
  (mismo comando que usa `.github/workflows/release.yml`, salvo el valor de
  `-X main.version=...`, que aquí marca explícitamente el build como local
  y no un tag de release real — así `skills-registry --version` nunca se
  puede confundir con un binario descargado de GitHub Releases.)
- `go test ./...` (los 9 paquetes del módulo `cli/`): **todos `ok`**.
- Hash del binario:
  ```
  f3912e73a33e554a8947a4954f7f1c1fd3b0e0db4ccd55fb51ee1d6c395c0a50  dist/skills-registry
  ```
- Verificación de versión: `./dist/skills-registry --version` →
  `skills-registry version local-86ee28e`.

## Fase 5 — Instalación desde el build local

- Fecha: 2026-07-13.
- No se usó ningún instalador (`install.sh`, `npx skills-registry`, etc.):
  copia directa del binario compilado en Fase 4.
  ```
  mkdir -p ~/.local/bin
  cp ./dist/skills-registry ~/.local/bin/skills-registry
  chmod +x ~/.local/bin/skills-registry
  ```
- No había instalación previa en `~/.local/bin/skills-registry` (verificado
  antes de copiar — nada que sobrescribir).
- `~/.local/bin` ya estaba en tu `PATH`; no hizo falta tocar tu shell rc.
- `which skills-registry` → `/Users/angelcontreras/.local/bin/skills-registry`
  (sin otra instalación compitiendo antes en el `PATH`).
- Hash instalado == hash de Fase 4:
  `f3912e73a33e554a8947a4954f7f1c1fd3b0e0db4ccd55fb51ee1d6c395c0a50`.
- `skills-registry --version` → `skills-registry version local-86ee28e`.

## Fase 6 — Endurecimiento de runtime

### 6.3 Sin servidor hosted — verificado, limpio

Escaneé (solo lectura) las configuraciones de clientes MCP conocidas:
`~/.claude.json`, `~/.claude/settings.json`, `~/.claude/settings.local.json`,
`~/Library/Application Support/Claude/claude_desktop_config.json`, y
`~/.codex/config.toml`. **Ninguna contiene `mcp.skills-registry.dev`.** Un
grep más amplio sobre `~/.claude`, `~/.codex`, `~/.cursor`, `~/.config`
encontró la cadena únicamente dentro de transcripts de sesiones pasadas
(`.jsonl` de Claude Code / Codex — texto de conversación, no configuración
activa), lo cual es esperado y no representa un servidor MCP configurado.
Sin acción necesaria.

### 6.4 Bootstrap/wizard

No se ejecutó. Queda pendiente para cuando lo pidas explícitamente,
revisando juntos qué dot-folders recibirán el gateway skill antes de
confirmar — tal como pide el runbook.

### 6.1 — Token de GitHub acotado (aplicado)

Se creó un fine-grained personal access token de GitHub, nombre
`skills-registry`, expira 2027-07-01, guardado en
`~/.config/skills-mcp/gh_token` (`chmod 600`, nunca impreso en el chat).

**Repository access:** únicamente `angelcontreras/skills-registry`.
**Repository permissions:** `Contents: Read/Write`, `Administration:
Read/Write`, `Metadata: Read`. Sin `User permissions`.

Se agregó una función wrapper en `~/.bash_profile` (tu shell rc activo, no
`~/.zshrc` — este sistema usa bash) que solo intercepta el comando
`skills-registry`, inyectando `GH_TOKEN` desde el archivo. El `gh` global
sigue con tu auth personal amplia para todo lo demás (PRs, otros repos,
etc.) — no se tocó `gh auth login`.

```bash
skills-registry() {
  GH_TOKEN="$(cat "$HOME/.config/skills-mcp/gh_token")" command skills-registry "$@"
}
```

**Verificación (llamadas de solo lectura, sin exponer el token):**
- `GH_TOKEN` inválido → `401 Bad credentials` (confirma que el wrapper
  realmente usa el token del archivo, no cae de vuelta al `gh auth` amplio).
- `repos/angelcontreras/skills-registry` → accesible, como se espera.
- `repos/angelcontreras/personal-skills` (repo privado, fuera del scope) →
  `404 Not Found`. Esta es la prueba real de aislamiento.
- `repos/angelcontreras/redirect-tab-closer` → accesible en lectura, **pero
  es un repo público** (`"private": false`). Comportamiento esperado e
  ineludible de los fine-grained PAT de GitHub: siempre conceden lectura a
  todos los repos públicos del dueño, sin importar qué se seleccione en
  "Repository access" — no es un fallo de configuración ni una fuga real
  (ese contenido ya es público en internet sin login). El campo que sí
  importa (`Repository access` en la config del token) confirma un único
  repo: `angelcontreras/skills-registry`.

### 6.2 — Fijar versión / auto-update

Sin cambios. `SKILLS_REGISTRY_AUTO_UPDATE` nunca se exportó, y el pin al
fork ya vive en el binario vía el parche 3.1 (no depende de una env var) —
agregar `SKILLS_REGISTRY_REPO` al rc sería redundante.

## Verificación general

`gofmt -l`, `go vet ./...`, `staticcheck ./...`, `deadcode -test ./...`,
`gocyclo -over 15 -ignore "_test" .`, y `go test ./...` — **todos verdes**
sobre los dos parches, tanto antes como después de la compilación de Fase 4.

## Fase 7 — Flujo de actualización continua (referencia, no ejecutado hoy)

No hay nada que ejecutar ahora mismo — `main` local y `upstream/main` están
al día (mismo commit `cc5995c`, ver Fase 1). Esto queda como el
procedimiento a seguir la próxima vez que quieras traer cambios de
`nikships/skills-registry`:

1. `git fetch upstream`.
2. Diff contra el último commit auditado (hoy: `cc5995c`, ver Fase 1;
   actualiza esta referencia cada vez que repitas el ciclo):
   ```
   git log --oneline cc5995c..upstream/main
   git diff cc5995c..upstream/main
   ```
3. Revisar el diff conmigo antes de tocar nada, con atención especial a los
   mismos puntos de la Fase 2 de esta auditoría:
   - resolución del repo en `update` (¿upstream reintrodujo un hardcode que
     pise `defaultUpdateRepo`/`resolveDefaultUpdateRepo`?)
   - manejo de rutas de skills (¿upstream agregó una escritura nueva que
     necesite `validateRelPath` o equivalente?)
   - uso de `gh`/red (¿nuevos comandos `gh`, nuevos hosts?)
   - `go.mod`/`go.sum` (¿dependencias nuevas o sospechosas?)
   - de regalo, revisar si upstream tocó `remove.go` o `update.go` de forma
     que choque con los parches 3.1/3.2 de este fork (conflicto de merge
     esperable ahí primero).
4. Solo si apruebas: mergear/rebasar sobre una rama nueva, re-aplicar
   3.1/3.2 si el merge los tocó (deberían sobrevivir un merge limpio ya que
   viven en líneas que upstream no toca hoy, pero revisar si upstream
   cambió `remove.go`/`update.go` en el ínterin), `git push` a `origin`
   (con tu aprobación explícita — sigue siendo punto de parada 2), y
   actualizar la referencia del "commit auditado" en la Fase 1 de este
   archivo al nuevo SHA.
5. Recompilar (Fase 4) e instalar (Fase 5) desde este fork — nunca desde
   `upstream` ni vía `curl | sh`.

## Checklist de verificación final

- [x] Remotes: `origin` → `angelcontreras/skills-registry`, `upstream` →
      `nikships/skills-registry`. (ya estaban correctos, Fase 1)
- [x] Binario en `~/.local/bin/skills-registry` compilado desde este fork;
      hash `f3912e73a33e554a8947a4954f7f1c1fd3b0e0db4ccd55fb51ee1d6c395c0a50`
      registrado en Fase 4/5.
- [x] `update` apunta a este fork (`defaultUpdateRepo` parcheado, Fase 3.1)
      y auto-update desactivado (`SKILLS_REGISTRY_AUTO_UPDATE` nunca
      exportado).
- [x] `remove` no borra sin confirmación bajo `--json` sin `--yes` (Fase 3.2).
- [x] Validación de rutas revisada — existente y suficiente en el camino de
      escritura; el camino de lectura queda documentado como riesgo bajo
      aceptado, no parcheado (Fase 2.2 / 3.3).
- [x] Token de GitHub acotado al repo de registro (fine-grained PAT,
      `Repository access` = solo `angelcontreras/skills-registry`), aislado
      del `gh auth` personal vía wrapper en `~/.bash_profile` (Fase 6.1).
- [x] Config de cliente MCP sin `mcp.skills-registry.dev` (Fase 6.3).
- [x] `AUDIT-LOG.md` con commit auditado, parches, hallazgos y correcciones
      de la Fase 2 documentados.

## Qué reportarme al terminar

**Hallazgos de la Fase 2 que no estaban confirmados de antemano:**
1. `update` estaba hardcodeado a `nikships/skills-registry` sin variable de
   entorno de por medio — solo el flag `--repo` servía de escape hatch.
2. `remove` saltaba la confirmación con `--json` solo, sin chequeo de TTY —
   más amplio de lo que mi primera lectura del código sugería (corregido en
   el propio log tras revisar más a fondo antes de decidir el parche).
3. El token `gh` en uso era tu auth personal con scope `repo` completo, más
   `workflow`/`read:org`/`gist` que el binario nunca toca.

**Parches aplicados:** 3.1 (pin de `update` + `SKILLS_REGISTRY_REPO`) y 3.2
(contención de `remove` bajo `--json`). **No aplicado:** 3.3 (validación de
rutas en el camino de lectura) — riesgo bajo, dejado a tu criterio, no
forzoso según el propio runbook.

**Riesgo residual conocido, no cubierto por este runbook:**
- El camino de lectura (`Get`/`downloadRecursive`/`getViaMirror`) confía en
  que git nunca permite entradas de árbol `..` o con `/`, en vez de validar
  explícitamente en el código Go. Sigue siendo tu decisión si algún día
  quieres cerrarlo con una defensa explícita.
- Los fine-grained PAT de GitHub siempre exponen lectura de todos tus repos
  *públicos*, sin importar el `Repository access` configurado — no hay
  forma de evitarlo del lado del token; solo importa para repos privados
  fuera del scope (verificado que sí se bloquean correctamente).
- No se auditaron exhaustivamente las dependencias transitivas de
  `cli/go.sum` más allá de un vistazo de panorama (fuera de alcance
  explícito del runbook).
