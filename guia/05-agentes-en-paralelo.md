# 5. Agentes en paralelo

Con tareas pequeñas e independientes ([capítulo 4](04-pipeline-grill-spec-tickets-tdd.md)), varios agentes pueden trabajar a la vez. En clase: el **orquestador** fue el profesor (repartió a mano), dos **ejecutores** (Claude Code y opencode) y, al final, un **revisor**. Aquí está cómo se monta.

## Patrones de orquestación (y modelos por niveles)

No todos los agentes tienen que usar el mismo modelo. Los modelos grandes (Opus, por ejemplo) razonan mejor pero son caros y lentos; los pequeños (Haiku, los modelos «flash» de opencode-go) son baratos y rápidos. Lo habitual es combinarlos. Cuatro formas de repartir el trabajo:

| Patrón | Cómo funciona | Modelos |
|---|---|---|
| **Orquestador + trabajadores** | Un agente entiende la tarea, la parte en tickets y los reparte; cada trabajador hace su trozo con el contexto limpio y devuelve un resumen. El orquestador nunca lee todo el código. | Orquestador grande; trabajadores pequeños |
| **Ejecutor + asesor** | Un agente hace todo el trabajo y, en los momentos clave (antes de empezar, cuando se atasca, antes de dar algo por terminado), consulta a otro que ve la conversación entera y le da consejo. El asesor no toca código. Claude Code lo trae como herramienta `advisor`. | Ejecutor medio; asesor grande, usado pocas veces |
| **Hacer y revisar** | Uno escribe, otro distinto lee el diff y comenta, en bucle hasta que tests y revisión están de acuerdo ([capítulo 6](06-revision-de-codigo.md)). | Mejor si el revisor es otro modelo, o al menos otra sesión |
| **Cadena de especialistas** | El pipeline del [capítulo 4](04-pipeline-grill-spec-tickets-tdd.md) con un agente nuevo en cada paso. Se pasan un archivo (`spec.md`, `tickets/*.md`), no la conversación. | Grande para pensar (grill, spec); barato para implementar un ticket concreto |

En clase usamos el primero con una persona de orquestador (el profesor) y, al final, el tercero con un agente revisor.

## Regla 1: el contrato primero

Los dos agentes (servidor y pantalla) se hablan con mensajes. Antes de repartir, **una sola persona o agente** (el orquestador) amplía `src/shared/protocol.ts` en `main` y lo sube. Después los ejecutores lo **leen y no lo editan**. Si un ejecutor necesita cambiarlo, avisa al orquestador. Sin esto, cada uno se inventa el formato y al juntar no encaja.

## Regla 2: repartir por archivos que no se toquen

Más agentes no es más rápido si se pisan. En Quizzo:

| Ejecutor | Edita solo | Herramienta en clase |
|---|---|---|
| Servidor | `src/server/` y `test/` | Claude Code |
| Interfaz | `public/` | opencode con un modelo de opencode-go |

Los tickets llevan el lado en el nombre (`server-01-...`, `ui-01-...`) y la lista de archivos prohibidos.

## Git: rama, worktree y merge

- **Rama**: una línea de trabajo aparte, como copiar un documento para probar cambios.
- **Worktree**: esa rama **en otra carpeta**. Dos agentes no pueden compartir carpeta (se pisarían los archivos), así que cada uno tiene la suya, pero comparten el mismo repositorio. Fuente: <https://git-scm.com/docs/git-worktree>
- **Merge**: juntar los cambios de una rama en otra.

```bash
# desde la carpeta del proyecto, en main, con el contrato ya commiteado
git worktree add -b feat/server ../quiz-server     # rama nueva + carpeta nueva
git worktree add -b feat/ui     ../quiz-ui
git worktree list                                   # ver todas

# cada worktree es una carpeta nueva sin node_modules: instala en cada una
(cd ../quiz-server && npm install)
(cd ../quiz-ui     && npm install)

# cada agente trabaja en SU carpeta y hace commits pequeños
cd ../quiz-server && claude
cd ../quiz-ui     && opencode

# al terminar, desde la carpeta principal, en main:
git merge feat/server
git merge feat/ui
npm test                    # en quiz-en-vivo, scripts/fusionar.sh hace estos tres pasos

# limpieza
git worktree remove ../quiz-server
git worktree remove ../quiz-ui
git branch -d feat/server feat/ui
```

Un worktree con cambios sin guardar no se borra sin `--force`; eso protege tu trabajo. En Windows, pon las carpetas hermanas (`..\quiz-server`) y, si usas WSL, hazlo todo **dentro** del sistema de archivos de WSL (`~/proyectos`), no en `/mnt/c`: va mucho más rápido.

Si el merge da conflicto, es la señal de que dos tickets tocaban el mismo archivo. Resuélvelo leyendo ambos cambios; no se lo delegues a ciegas al agente.

## Ver los agentes a la vez: herdr o tmux

Necesitas varias terminales visibles a la vez, una por agente.

**herdr** (<https://herdr.dev>) es un gestor de terminales pensado para agentes. Las sesiones viven en un servidor y siguen aunque cierres la ventana; además, un agente puede abrir paneles y lanzar a otros agentes (lo que hace el script `orquestar`, más abajo). Instalación en el [capítulo 2](02-instalacion.md#herramientas-para-el-capítulo-5). Para explorar su CLI: `herdr --help`, `herdr pane --help`.

**tmux** es la alternativa clásica y gratuita (<https://github.com/tmux/tmux/wiki/Installing>):

```bash
tmux new -s taller            # sesión nueva
# Ctrl-b %   divide en vertical     Ctrl-b "   divide en horizontal
# Ctrl-b flechas   cambia de panel   Ctrl-b d   se desengancha (sigue vivo)
tmux attach -t taller         # volver
```

En clase, una pestaña por cosa: Claude en `main` (grill, spec, tickets, contrato), Claude en `../quiz-server`, opencode en `../quiz-ui`, opencode con LM Studio para una pregunta de solo lectura, y una terminal normal para git.

## En clase: repartir a mano

En clase lo hicimos a mano, con los comandos de la sección de git: dos `git worktree add` (con `node_modules` enlazado al de `main`), `claude --permission-mode acceptEdits` en `../quiz-server` y `opencode` en `../quiz-ui`, el mismo encargo pegado en cada uno (leer `AGENTS.md` y `docs/spec.md`, resolver sus tickets, tocar solo su área, `npm test`, commits pequeños y terminar con **`LISTO`**) y, cuando los dos acabaron, `scripts/fusionar.sh`. Los comandos exactos están en `DEMO-RUNBOOK.md` de `quiz-en-vivo`.

## Extra: el script `orquestar`

El repositorio `quiz-en-vivo` trae también una versión automática, que no usamos en clase porque necesita el servidor clásico de herdr: la skill `orquestar` (`.claude/skills/orquestar/SKILL.md`), que ejecuta `scripts/orquestar.sh`. Hay que lanzarlo **dentro de un panel de herdr**, desde `main`, con el árbol limpio, `docs/spec.md` y los tickets ya con commit y `node_modules` instalado. Lo que hace, en orden:

1. Comprueba esos requisitos (herdr, `jq`, rama `main`, sin cambios sin commit, `docs/spec.md`, `node_modules`) y que hay tickets `docs/tickets/server-*.md` y/o `docs/tickets/ui-*.md`. Si solo hay de un lado, arranca solo ese ejecutor. Si ya existen `../quiz-server`, `../quiz-ui` o las ramas `feat/*` de una ejecución anterior, se niega a seguir.
2. Crea los worktrees `../quiz-server` (rama `feat/server`) y `../quiz-ui` (rama `feat/ui`) desde `main`, con `node_modules` enlazado al de `main`.
3. Abre los paneles: el orquestador queda a la izquierda, el agente **`server`** (Claude Code, con `--permission-mode acceptEdits`) arriba a la derecha y el agente **`ui`** (opencode, con el modelo de `opencode.json`) debajo. A cada uno le envía el mismo encargo: leer `AGENTS.md` y `docs/spec.md`, resolver sus tickets con TDD, tocar solo su área, pasar `npm test`, hacer commits pequeños en su rama y terminar con una línea que diga solo **`LISTO`**.
4. Espera a que los dos paren (máximo 30 minutos cada uno; se cambia con `ESPERA_MIN`). Si uno se bloquea porque pregunta o pide un permiso, avisa y espera a que **tú** le contestes en su panel. Si para sin decir `LISTO`, avisa de que mires su panel.
5. Abre un panel nuevo abajo a la izquierda con el agente **`revisor`** (Claude Code en modo `dontAsk`, sin poder editar ni hacer commits), que revisa `main...feat/server` y `main...feat/ui` contra la spec y los tickets con `/thermo-nuclear-code-quality-review`, y al final imprime las últimas líneas de su informe.
6. `scripts/fusionar.sh` (lo lanzas tú después) junta `feat/server` y luego `feat/ui` en `main` con `--no-ff`, ejecuta `npm test` y escribe **PASS** o **FAIL**. En un FAIL (conflicto o tests rotos) te recuerda cómo deshacer lo fusionado (`git reset --hard <commit>`) y el plan B: `git reset --hard 99-final` (en `main`; tecléalo tú, porque los agentes tienen denegado `git reset --hard`).
7. Para repetir desde cero, cierra los paneles de los agentes y ejecuta `scripts/limpiar.sh`: borra los dos worktrees y sus ramas. Se niega si alguna rama tiene commits que no están en `main`; con `scripts/limpiar.sh --force` borra igualmente y esos commits se pierden.

Con `scripts/orquestar.sh --dry-run` solo **imprime** los comandos que ejecutaría (worktrees, paneles, agentes), sin crear nada: úsalo para ver qué va a pasar antes de lanzarlo de verdad.

Puedes leer los scripts antes de ejecutarlos: son cortos y, como con las skills, es lo que debes hacer con cualquier script ajeno. Si no estás en herdr, el **modo manual** es exactamente la secuencia de `git worktree` de arriba, con tus agentes en terminales distintas y, para cada uno, un prompt como:

```text
Lee AGENTS.md y resuelve docs/tickets/server-*.md con TDD.
No toques public/ ni src/shared/protocol.ts. Haz commits pequeños en esta rama.
```

### Permisos de la demo

El `opencode.json` y el `.claude/settings.json` de `quiz-en-vivo` dejan pasar solo lo imprescindible (leer, editar, `npm test`, `git status/diff/log/add/commit`) y **deniegan** `git push` y `git reset --hard`; en opencode, todo lo demás se deniega por defecto. Las entradas que empiezan por `rtk ...` en `opencode.json` son específicas de la máquina del instructor: puedes borrarlas en tu copia.

## Cuando falla (y pasa)

En clase llevamos un plan B: etiquetas en git (`00-esqueleto`, `01-spec`, `02-contrato`, `99-final`) para saltar a cualquier fase sin salir de `main`: `git reset --hard 01-spec`, `git reset --hard 02-contrato` o `git reset --hard 99-final`. No uses `git checkout <etiqueta>`: deja HEAD suelto (fuera de una rama) y `orquestar.sh` y `fusionar.sh` se niegan a funcionar fuera de `main`. Ojo: `reset --hard` tira los commits y cambios de `main` posteriores a la etiqueta, que es justo lo que se quiere en el plan B. Lo tecleas tú en una terminal: los agentes de la demo lo tienen denegado. En tu proyecto, haz lo mismo: un commit o una etiqueta antes de repartir te permite volver atrás si algo sale mal.

Qué suele fallar: dos agentes tocan el mismo archivo; un agente «arregla» el contrato por su cuenta; un ticket era ambiguo y cada lado lo interpretó distinto. La solución casi siempre está **antes** de lanzar a los agentes, en el contrato y los tickets.

Siguiente: [6. Revisión de código](06-revision-de-codigo.md).
