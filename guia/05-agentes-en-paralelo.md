# 5. Agentes en paralelo

Con tareas pequeñas e independientes ([capítulo 4](04-pipeline-grill-spec-tickets-tdd.md)), varios agentes pueden trabajar a la vez. En clase: un **orquestador**, dos **ejecutores** y un **revisor**. Aquí está cómo se monta y cómo hacerlo a mano.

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

# cada agente trabaja en SU carpeta y hace commits pequeños
cd ../quiz-server && claude
cd ../quiz-ui     && opencode

# al terminar, desde la carpeta principal, en main:
git merge feat/server
git merge feat/ui
npm test

# limpieza
git worktree remove ../quiz-server
git worktree remove ../quiz-ui
git branch -d feat/server feat/ui
```

Un worktree con cambios sin guardar no se borra sin `--force`; eso protege tu trabajo. En Windows, pon las carpetas hermanas (`..\quiz-server`) y, si usas WSL, hazlo todo **dentro** del sistema de archivos de WSL (`~/proyectos`), no en `/mnt/c`: va mucho más rápido.

Si el merge da conflicto, es la señal de que dos tickets tocaban el mismo archivo. Resuélvelo leyendo ambos cambios; no se lo delegues a ciegas al agente.

## Ver los agentes a la vez: herdr o tmux

Necesitas varias terminales visibles a la vez, una por agente.

**herdr** (<https://herdr.dev>) es un gestor de terminales pensado para agentes. Las sesiones viven en un servidor y siguen aunque cierres la ventana; además, un agente puede abrir paneles y lanzar a otros agentes, que es lo que hace el orquestador. Instalación en el [capítulo 2](02-instalacion.md#herramientas-para-el-capítulo-5). Para explorar su CLI: `herdr --help`, `herdr pane --help`.

**tmux** es la alternativa clásica y gratuita (<https://github.com/tmux/tmux/wiki/Installing>):

```bash
tmux new -s taller            # sesión nueva
# Ctrl-b %   divide en vertical     Ctrl-b "   divide en horizontal
# Ctrl-b flechas   cambia de panel   Ctrl-b d   se desengancha (sigue vivo)
tmux attach -t taller         # volver
```

Distribución de clase: orquestador a la izquierda, servidor arriba a la derecha, interfaz abajo a la derecha, y un cuarto panel para el revisor.

## El script `orquestar`

En el repositorio `quiz-en-vivo` el orquestador no teclea todo esto a mano: usa la skill `orquestar` (`.claude/skills/orquestar`), que ejecuta `scripts/orquestar.sh`. Lo que hace, en orden:

1. Comprueba que estás dentro de herdr y que existen los tickets `docs/tickets/server-*.md` y `docs/tickets/ui-*.md`, y que el contrato está commiteado.
2. Crea los worktrees `../quiz-server` (rama `feat/server`) y `../quiz-ui` (rama `feat/ui`) desde `main`.
3. Abre los paneles y arranca **Claude Code** en el worktree del servidor y **opencode** (con un modelo de opencode-go) en el de la interfaz, cada uno con el mismo encargo: «lee `AGENTS.md` y resuelve tus tickets con TDD; haz commit en tu rama».
4. Cuando ambos terminan, abre un cuarto panel con un **revisor** (ver [capítulo 6](06-revision-de-codigo.md)) que critica las dos ramas contra la spec.
5. `scripts/fusionar.sh` junta `feat/server` y `feat/ui` en `main`, ejecuta `npm test` y escribe **PASS** o **FAIL**.

Puedes leer los scripts antes de ejecutarlos: son cortos y, como con las skills, es lo que debes hacer con cualquier script ajeno. Si no estás en herdr, el **modo manual** es exactamente la secuencia de `git worktree` de arriba, con tus agentes en terminales distintas y, para cada uno, un prompt como:

```text
Lee AGENTS.md y resuelve docs/tickets/server-*.md con TDD.
No toques public/ ni src/shared/protocol.ts. Haz commits pequeños en esta rama.
```

> Nota para quien lea esto antes de que el repo esté público: el script y la skill se añaden al repo de la demo en la parte final de la preparación. Si tu copia no los trae, usa el modo manual.

## Cuando falla (y pasa)

En clase llevamos un plan B: etiquetas en git (`00-esqueleto`, `01-spec`, `02-contrato`, `99-final`) para saltar a cualquier fase con `git checkout <etiqueta>`. En tu proyecto, haz lo mismo: un commit o una etiqueta antes de repartir te permite volver atrás si algo sale mal.

Qué suele fallar: dos agentes tocan el mismo archivo; un agente «arregla» el contrato por su cuenta; un ticket era ambiguo y cada lado lo interpretó distinto. La solución casi siempre está **antes** de lanzar a los agentes, en el contrato y los tickets.

Siguiente: [6. Revisión de código](06-revision-de-codigo.md).
