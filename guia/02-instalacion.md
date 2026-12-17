# 2. Instalación (gratis primero)

Elige **un** camino para empezar. Los comandos vienen con la página oficial de donde salen: si algo ha cambiado, manda la documentación oficial (las herramientas se actualizan muy rápido; estos comandos se contrastaron con la documentación oficial en diciembre de 2026).

| Camino | Coste | El código sale de tu PC | Cuándo elegirlo |
|---|---|---|---|
| A. opencode + modelos gratuitos | 0 EUR | Sí | Quieres probar ya, sin instalar modelos |
| B. opencode + LM Studio | 0 EUR | **No** | Tienes 16 GB de RAM o más y te importa la privacidad |
| C. Claude Code | Cuenta de pago | Sí | Quieres la mayor calidad |

> Windows: todo funciona mejor desde **WSL** (Linux dentro de Windows). Es una recomendación de esta guía, no un requisito de las herramientas: opencode y Claude Code también tienen instalación nativa en Windows (abajo). Para el capítulo 5 (worktrees en paralelo, tmux) usa WSL.

## Requisitos previos

- **Git**: <https://git-scm.com/downloads>. Comprueba con `git --version`.
- **Node.js** (para `npx` y para Quizzo): <https://nodejs.org/en/download>. Comprueba con `node --version`.
- **Windows: WSL** (opcional, recomendado). En PowerShell **como administrador**, y reinicia después. Fuente: <https://learn.microsoft.com/en-us/windows/wsl/install>

```powershell
wsl --install
```

Dentro de WSL (Ubuntu) los comandos de Linux de esta guía funcionan tal cual.

## A. opencode con modelos gratuitos

opencode es el agente de código abierto que usamos en clase. Fuente de instalación: <https://opencode.ai/docs/>

**macOS y Linux (también dentro de WSL):**

```bash
curl -fsSL https://opencode.ai/v2/install | bash        # fuente: opencode.ai/docs
brew install anomalyco/tap/opencode-v2                  # solo macOS; fuente: opencode.ai/docs
npm install -g @opencode/cli                            # macOS y Linux; fuente: opencode.ai/docs
```

**Windows nativo:** la documentación indica que los gestores de paquetes de Windows no están soportados. Descarga el zip de la CLI (x64 o ARM64) o la app de escritorio desde <https://opencode.ai/docs/>, descomprime y añade la carpeta al `PATH`. Si te lía, usa WSL y el comando de Linux.

Comprueba que funciona y arráncalo dentro de una carpeta de proyecto:

```bash
opencode --version
cd mi-proyecto
opencode
```

**Modelos gratuitos.** En la interfaz de opencode escribe `/models` y elige uno (<https://opencode.ai/docs/models/>). Los modelos «Free» de la lista de OpenCode no cuestan nada, pero **la lista cambia con el tiempo** y las condiciones de datos varían por modelo. Según <https://opencode.ai/docs/zen/> (consultado en diciembre de 2026), unos tienen retención cero y no entrenan con tus datos (p. ej. DeepSeek V4.1 Flash Free) y otros sí pueden usar lo que envíes para mejorar el modelo o retenerlo. **Lee esa tabla antes de enviar código que no sea tuyo o sea privado.**

Si quieres una suscripción barata (opcional): OpenCode Go, <https://opencode.ai/docs/go/>. Se suscribe en <https://opencode.ai/console> y luego, en opencode, `/connect` y `/models`. En clase usamos modelos como `opencode-go/deepseek-v4.1-flash`, `opencode-go/gpt-5.6-luna` o `opencode-go/glm-5.3`.

## B. opencode + LM Studio (local, gratis, privado)

LM Studio descarga y ejecuta modelos **en tu ordenador**. Nada sale de tu máquina.

1. Instala LM Studio desde <https://lmstudio.ai/download> (Windows x64 y ARM, macOS Apple Silicon con macOS 14+, Linux AppImage).
2. Requisitos (<https://lmstudio.ai/docs/app/system-requirements>): macOS solo Apple Silicon, **16 GB de RAM o más recomendado**; Windows con CPU AVX2, 16 GB de RAM y 4 GB de VRAM de GPU recomendados. Los Mac Intel no están soportados.
3. Descarga un modelo (pestaña Discover; <https://lmstudio.ai/docs/app/basics/download-model>) o por terminal (`lms` viene con LM Studio; ábrelo una vez antes; <https://lmstudio.ai/docs/cli>):

```bash
lms get google/gemma-4-26b-a4b-qat   # busca y descarga; el modelo debe caber en tu RAM
lms ls                           # lista lo descargado
lms load google/gemma-4-26b-a4b-qat --context-length 32768   # opencode necesita ≥32k de contexto
lms server start                 # arranca el servidor local
```

(También se activa en la app: pestaña Developer, interruptor «Start server»; <https://lmstudio.ai/docs/developer/core/server>.)

**Qué modelo.** Para programar con un agente, el modelo debe saber **llamar herramientas** (tool calling) y tener un contexto largo. Como orientación, no como garantía:

| Tu RAM | Tamaño razonable | Ejemplos (nombres en LM Studio) |
|---|---|---|
| 16 GB | 7-12B, cuantizado a 4 bits | `google/gemma-4-12b-qat` (unos 7 GB) |
| 32 GB o más | 26-35B | `google/gemma-4-26b-a4b-qat` (unos 16 GB; probado con opencode: el más rápido y fiable de los que probamos) o `zai-org/glm-4.7-flash` (unos 25 GB, más lento). Carga con `--context-length 32768`. Evita `qwen/qwen4-35b-a3b` con opencode: a veces escribe `<tool_call>` en crudo en vez de usar la herramienta |

Reserva memoria para el sistema y para el contexto: si el ordenador se arrastra, baja de tamaño. Un modelo pequeño se equivoca más y tarda más: úsalo para tareas pequeñas. No hemos medido el tool calling de cada modelo de la tabla: prueba con una tarea sencilla (`lee README.md y resúmelo`) y, si falla en llamar herramientas, cambia de modelo.

4. Dile a opencode que use LM Studio. En el `opencode.json` del proyecto (formato de <https://opencode.ai/docs/providers/>, el mismo que usa `quiz-en-vivo`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "lmstudio": {
      "name": "LM Studio",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://localhost:1234/v1" },
      "models": { "google/gemma-4-26b-a4b-qat": { "name": "Gemma 4 26B A4B (LM Studio)" } }
    }
  }
}
```

5. Abre `opencode`, escribe `/models` y elige el modelo de LM Studio. Si no aparece: ¿está el servidor arrancado (`lms server status`)? ¿el nombre del modelo coincide exactamente con `lms ls`?

En WSL, `localhost` apunta a Linux, no a Windows. Si LM Studio está en Windows y opencode en WSL, activa la opción de servir en la red local en LM Studio y usa la IP de Windows en `baseURL`.

## C. Claude Code

Necesitas una cuenta de pago (Claude Pro, Max, Teams o Console con API); no hay un modo gratuito (<https://code.claude.com/docs/en/authentication>). Requisitos: macOS 13+, Windows 10 1809+ o una distro Linux reciente, 4 GB de RAM, internet (<https://code.claude.com/docs/en/setup>).

```bash
curl -fsSL https://claude.ai/install.sh | bash          # macOS, Linux, WSL
```
```powershell
irm https://claude.ai/install.ps1 | iex                 # Windows PowerShell
```
```bat
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd   :: Windows CMD
```
```bash
brew install --cask claude-code                         # macOS con Homebrew
```

(Todos de <https://code.claude.com/docs/en/setup>.) Si te sale `The token '&&' is not a valid statement separator`, estás en PowerShell y no en CMD. Cierra y abre la terminal y comprueba:

```bash
claude --version
cd mi-proyecto
claude          # la primera vez abre el navegador para iniciar sesión
```

En Windows nativo se recomienda Git for Windows para que Claude Code use Bash; en WSL no hace falta.

## Herramientas para el capítulo 5

Solo las necesitas si vas a lanzar varios agentes a la vez.

- **git worktree** viene con Git (<https://git-scm.com/docs/git-worktree>). No se instala aparte.
- **tmux** (alternativa gratis a herdr), fuente: <https://github.com/tmux/tmux/wiki/Installing>:

```bash
sudo apt install tmux        # Debian, Ubuntu y WSL
brew install tmux            # macOS
```

- **herdr** (el panel con varios agentes que usé en clase), fuente: <https://herdr.dev>:

```bash
curl -fsSL https://releases.herdr.dev/app/install.sh | sh     # macOS o Linux (también WSL)
```
```powershell
powershell -c "irm https://releases.herdr.dev/app/install.ps1 | iex"   # Windows
```

herdr tiene instalador para macOS (Apple silicon), Linux y Windows x86_64, según su web.

## Instalar las skills del taller

Dentro de tu proyecto (fuente: <https://github.com/mattpocock/skills>):

```bash
npx skills@latest add mattpocock/skills -a opencode        # para opencode
claude plugin install mattpocock-skills@claude-plugins-official   # para Claude Code
```

Instala las skills (incluye `setup-matt-pocock-skills` si el instalador te deja elegir) y, ya dentro del agente, ejecuta `/setup-matt-pocock-skills` una vez por repo. El repo `quiz-en-vivo` ya trae las skills dentro de `.claude/skills` y su configuración (sección «Agent skills» de `AGENTS.md` y `docs/agents/issue-tracker.md`: spec y tickets en `docs/`), así que ahí no hace falta `/setup-matt-pocock-skills`.

## Si algo no va

- `command not found`: cierra y abre la terminal; si sigue, el directorio de instalación no está en el `PATH`.
- Un instalador con `curl ... | bash` ejecuta lo que descarga: usa solo las URLs oficiales de esta página.
- El agente tarda mucho en local: modelo más pequeño, menos contexto, o vuelve al camino A.

Siguiente: [3. Contexto: AGENTS.md y skills](03-contexto-agents-md-y-skills.md).
