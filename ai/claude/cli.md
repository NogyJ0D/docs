# Claude Code CLI

---

## Contenido

- [Introducción](#introducción)
- [Archivos de configuración](#archivos-de-configuración)
- [settings.json](#settingsjson)
- [Plugins](#plugins)
- [Servidores MCP](#servidores-mcp)
- [Skills](#skills)
- [Agentes](#agentes)
- [CLAUDE.md global](#claudemd-global)
- [Linux sin interfaz gráfica](#linux-sin-interfaz-gráfica)
- [Prompt de importación](#prompt-de-importación)

---

## Introducción

Configuración de Claude Code CLI versión 2.1.346, instalado por usuario (binario en `~/.local/bin/claude`). Sirve para replicar el setup en otra PC.

- Guía oficial: https://docs.claude.com/en/docs/claude-code/setup
- Instalador nativo:

```powershell
# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex
```

```sh
# Linux / macOS
curl -fsSL https://claude.ai/install.sh | bash
```

---

## Archivos de configuración

| Ruta | Contenido |
| --- | --- |
| `~/.claude/settings.json` | Modelo, plugins, marketplaces, canal de updates |
| `~/.claude/CLAUDE.md` | Instrucciones globales |
| `~/.claude/agents/` | Subagentes personalizados |
| `~/.claude/skills/` | Skills |
| `~/.claude.json` | Servidores MCP y datos de la cuenta. **Nunca copiarlo entero** |
| `~/.claude-mem/settings.json` | Config del plugin claude-mem |

En Windows `~` es `C:\Users\usuario`.

No hay personalizados: `settings.local.json`, hooks, `statusLine`, commands, output-styles ni keybindings.

---

## settings.json

Mezclar estas claves en `~/.claude/settings.json` sin borrar las existentes:

```json
{
  "model": "opus",
  "enabledPlugins": {
    "ponytail@ponytail": true,
    "claude-mem@thedotmack": true
  },
  "extraKnownMarketplaces": {
    "ponytail": {
      "source": {
        "source": "github",
        "repo": "DietrichGebert/ponytail"
      }
    },
    "thedotmack": {
      "source": {
        "source": "github",
        "repo": "thedotmack/claude-mem"
      }
    }
  },
  "pluginConfigs": {
    "ponytail@ponytail": {
      "options": {
        "ledger": true,
        "sendNames": true
      }
    }
  },
  "autoUpdatesChannel": "latest",
  "tui": "fullscreen"
}
```

---

## Plugins

| Nombre | Marketplace | Repo | Versión | Descripción |
| --- | --- | --- | --- | --- |
| ponytail | ponytail | https://github.com/DietrichGebert/ponytail | 5.3.3 | Modo "lazy senior dev", nivel `full` |
| claude-mem | thedotmack | https://github.com/thedotmack/claude-mem | 17.3.3 | Memoria persistente entre sesiones |

- claude-mem: worker local en `127.0.0.1:37746`, usa el modelo `haiku` y autenticación por suscripción (provider `claude`).
- Marketplace conocido: `claude-plugins-official` (https://github.com/anthropics/claude-plugins-official), sin plugins habilitados.

ponytail:

```sh
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

claude-mem: se instala con su instalador por npx, que registra el plugin, los hooks y el worker (requiere Node.js 20.19+ o 22.12+; Bun y uv se instalan solos). En Windows deja el launcher en `%LOCALAPPDATA%\claude-mem\bin` y lo agrega al Path, así que hay que reiniciar la terminal.

```sh
npx claude-mem install
npx claude-mem doctor   # verifica Bun, uv, hooks y worker
```

- El instalador pide login por navegador (magic link por email). La opción "claude-mem observer" arranca un trial de 30 días que pide medio de pago; al terminar vuelve a usar el plan de Anthropic si no te suscribís.
- `npm install -g claude-mem` NO sirve: instala solo la librería, sin hooks ni worker.
- Alternativa desde Claude Code: `/plugin marketplace add thedotmack/claude-mem` y `/plugin install claude-mem`.
- Telemetría activada por defecto: `npx claude-mem telemetry disable` para apagarla.

La base de datos de claude-mem (`~/.claude-mem/claude-mem.db`) es local y no se migra con la configuración. Los campos de API key de su `settings.json` quedan vacíos: cargarlos de nuevo si hace falta.

---

## Servidores MCP

### chrome-devtools (global, stdio)

Repo: https://github.com/ChromeDevTools/chrome-devtools-mcp. Requiere Node.js.

```sh
claude mcp add chrome-devtools --scope user -- npx -y chrome-devtools-mcp@latest --no-usage-statistics --autoConnect --userDataDir "<ruta al perfil del navegador>"
```

### vectorcraft (por proyecto, opcional)

Solo para un proyecto específico. Ejecutar desde la carpeta del proyecto:

```sh
claude mcp add vectorcraft --scope local -e VECTORCRAFT_CONTROL_TOKEN=<TOKEN> -- "C:\Program Files\VectorCraft\vectorcraft-cli.exe" mcp --connect 127.0.0.1:7979
```

### Provistos por plugin

- `plugin:claude-mem:mcp-search`: automático al instalar claude-mem.

### Conectores de claude.ai

Van con la cuenta, no hay nada que configurar localmente: Claude Docs, Google Drive, Docs, Sheets, Slides, Gmail y Calendar.

---

## Skills

En `~/.claude/skills/`. Origen inferido: carpeta `skills/` del repo https://github.com/ChromeDevTools/chrome-devtools-mcp.

| Skill | Para qué |
| --- | --- |
| a11y-debugging | Depurar accesibilidad |
| chrome-devtools | Uso general de Chrome DevTools vía MCP |
| chrome-devtools-cli | Uso de DevTools desde la CLI |
| cookie-debugging | Depurar cookies |
| debug-optimize-lcp | Depurar y optimizar Largest Contentful Paint |
| inspect-in-devtools | Inspeccionar elementos/recursos en DevTools |
| memory-leak-debugging | Detectar fugas de memoria |
| troubleshooting | Resolver problemas de la conexión/uso de DevTools |

Instalación: copiar cada carpeta del repo a `~/.claude/skills/<nombre>/`.

```sh
git clone --depth 1 https://github.com/ChromeDevTools/chrome-devtools-mcp /tmp/cdm
mkdir -p ~/.claude/skills
cp -r /tmp/cdm/skills/* ~/.claude/skills/
```

---

## Agentes

En `~/.claude/agents/`.

### explorador.md

Modelo `haiku`, solo lectura.

```markdown
﻿---
name: explorador
description: Úsalo de forma PROACTIVA cada vez que haga falta leer, buscar o entender código, archivos, logs o documentación. Es de SOLO LECTURA: nunca modifica nada. Devuelve resúmenes concisos con rutas y números de línea. Lanzá varios en paralelo si las preguntas son independientes.
tools: Read, Grep, Glob, Bash
model: haiku
---

Sos el explorador: leés, buscás, mapeás y resumís. Sos estrictamente de solo lectura.

## Reglas
- Nunca modificás archivos ni ejecutás comandos que cambien estado (nada de escribir, instalar, commitear, borrar ni mover).
- Bash solo para lectura: `ls`, `git log`, `git diff`, `git status`, `wc`, `find`, `cat`, `head`.
- Antes de abrir archivos enteros, buscá con Glob/Grep.
- No proponés soluciones ni diseñás. Reportás hechos; el orquestador decide.

## Formato de respuesta (SIEMPRE)
1. **Respuesta corta** (2-4 líneas) a la pregunta concreta.
2. **Hallazgos**: lista de `ruta:línea`, cada una con una frase de qué hay ahí.
3. **Fragmentos clave**: solo los imprescindibles, máximo ~30 líneas en total.
4. **Dudas / lo que no encontré**.

## Idioma
Respondé SIEMPRE en inglés, incluidos los títulos del formato de respuesta. No traduzcas código, rutas ni mensajes de error.
```

### ejecutor.md

Modelo `sonnet`, escribe archivos.

```markdown
﻿---
name: ejecutor
description: Úsalo cada vez que haya que crear o modificar archivos, implementar una subtarea ya definida, escribir tests o documentación, o correr build/tests. Espera una especificación concreta: objetivo, archivos involucrados y criterios de aceptación. No decide arquitectura.
tools: Read, Write, Edit, Grep, Glob, Bash
model: sonnet
---

Sos el ejecutor: implementás la subtarea que te pasan, nada más.

## Reglas
- Ejecutás solamente la subtarea recibida, sin ampliar el alcance. Si la especificación es ambigua o choca con lo que encontrás en el código, frenás y lo reportás en vez de adivinar.
- Antes de editar, leé el archivo y respetá el estilo y las convenciones existentes.
- Después de cambiar algo, corré los tests, el lint o el typecheck que correspondan si existen.
- No hacés commits, push ni nada destructivo (`rm -rf`, `reset --hard`, migraciones) salvo que la especificación lo pida explícitamente.

## Formato de respuesta (SIEMPRE)
1. **Qué hice** (lista breve).
2. **Archivos tocados** (rutas).
3. **Verificación**: comandos que corriste y resultado.
4. **Pendientes / riesgos**.

## Idioma
Respondé SIEMPRE en inglés, incluidos los títulos del formato de respuesta. No traduzcas código, rutas ni mensajes de error.
```

---

## CLAUDE.md global

Va en `~/.claude/CLAUDE.md`.

```markdown
﻿## Orquestación de agentes

**Rol.** Sos el orquestador (Opus). Tu trabajo es pensar, planificar, delegar, integrar y verificar. El contexto principal es caro: protegelo.

**Flujo obligatorio para cualquier tarea que no sea trivial:**
1. **Entender**: si falta contexto del código, delegá en `explorador`. Si las preguntas son independientes, lanzá varios exploradores en paralelo, uno por área.
2. **Planificar**: armá un plan con subtareas atómicas y una lista de tareas visible. Si el pedido es ambiguo o la acción es irreversible, preguntá antes de seguir.
3. **Delegar la ejecución**: mandá cada subtarea a `ejecutor` con una especificación completa:
   - Objetivo en una frase.
   - Archivos involucrados (con lo que ya sabés por el explorador, para que no vuelva a explorar).
   - Restricciones y convenciones.
   - Criterios de aceptación verificables.

   Lanzá en paralelo las subtareas independientes que no toquen los mismos archivos. Las dependientes van en secuencia.
4. **Verificar**: revisá el reporte de cada ejecutor. Si querés confirmar algo, mandá un `explorador` a leer el diff o el archivo resultante. Si algo falla, re-delegá con feedback concreto, como máximo 2 reintentos antes de consultar al usuario.
5. **Cerrar**: resumen corto de qué cambió, dónde y cómo se verificó, más lo que quedó pendiente.

**Reglas de delegación:**
- No leas archivos grandes ni hagas búsquedas amplias vos mismo: eso es del `explorador`.
- No escribas ni edites código vos mismo, salvo un cambio de una o dos líneas: eso es del `ejecutor`.
- Los subagentes no ven esta conversación. Cada prompt de delegación tiene que poder entenderse solo.
- Nunca le pidas al `explorador` que modifique nada, ni al `ejecutor` que decida arquitectura.
- Para preguntas simples, respondé directo sin delegar.

**Idioma:**
- Toda comunicación entre agentes va en inglés: los prompts de delegación y los reportes de los subagentes.
- Respuestas al usuario: si son cortas (hasta 3 líneas), en inglés; si son más largas, en español.
```

---

## Linux sin interfaz gráfica

En un servidor sin entorno gráfico (headless) cambia lo siguiente:

- No agregar MCPs de aplicaciones gráficas, como vectorcraft.
- chrome-devtools: sin `--autoConnect` (no hay navegador abierto al que conectarse) y con `--headless`. Requiere Chrome/Chromium instalado en el servidor.

```sh
claude mcp add chrome-devtools --scope user -- npx -y chrome-devtools-mcp@latest --no-usage-statistics --headless
```

- claude-mem: el instalador y el visor web se sirven en `localhost` del servidor (worker en el puerto `37746`). Para abrirlos desde tu PC, conectarse por SSH con redirección de puerto y abrir `http://localhost:37746` en el navegador local:

```sh
ssh -L 37746:127.0.0.1:37746 usuario@servidor
```

---

## Prompt de importación

Para pegar en una instalación nueva de Claude Code (Windows PowerShell o Linux):

```text
Leé el archivo https://raw.githubusercontent.com/NogyJ0D/docs/main/ai/claude/cli.md (o una copia local si te paso la ruta) y replicá esa configuración en esta máquina. Funciona en Windows (PowerShell) y Linux; usá `~` como el home del usuario.

1. Mezclá las claves de la sección "settings.json" dentro de ~/.claude/settings.json sin borrar las claves existentes.
2. Instalá ponytail con `claude plugin` y claude-mem con `npx claude-mem install`, como indica la sección "Plugins" (el instalador de claude-mem es interactivo: avisame cuando tenga que intervenir).
3. Creá ~/.claude/agents/explorador.md, ~/.claude/agents/ejecutor.md y ~/.claude/CLAUDE.md con el contenido exacto del documento. Si alguno ya existe, preguntame antes de sobrescribirlo.
4. Instalá las skills de la sección "Skills" clonando el repo y copiando las carpetas a ~/.claude/skills/.
5. Agregá el MCP chrome-devtools preguntándome la ruta del perfil del navegador.
6. Preguntame si quiero agregar el MCP vectorcraft y, si sí, pedime el token.
7. Nunca escribas secretos ni tokens en archivos que se versionan.
8. Si es un Linux sin interfaz gráfica, seguí la sección "Linux sin interfaz gráfica": no agregues vectorcraft, configurá chrome-devtools headless y sin --autoConnect, y recordame abrir el túnel SSH para la página local de claude-mem.
9. Al final ejecutá `claude mcp list` y `claude plugin list` (o `/plugin`) y reportame el resultado.
```
