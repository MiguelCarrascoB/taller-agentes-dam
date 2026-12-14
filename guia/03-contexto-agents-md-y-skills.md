# 3. Contexto: AGENTS.md, skills y tareas pequeñas

El agente es tan bueno como lo que le pongas en la mesa (la ventana de contexto, [capítulo 1](01-que-es-un-harness.md)). Hay tres formas de controlar qué entra.

## AGENTS.md: el manual del repositorio

Un archivo en la raíz del proyecto que el agente **lee siempre al empezar**. Claude Code usa el nombre `CLAUDE.md`; opencode y otros usan `AGENTS.md`. La idea es la misma. Una forma habitual de no mantener dos copias es un `CLAUDE.md` que solo remite a `AGENTS.md`: Quizzo lo hace así.

Debe responder a lo que preguntaría un compañero nuevo el primer día:

1. **Cómo se arranca y se prueba** (`npm start`, `npm test`).
2. **Qué hay en cada carpeta** (mapa de archivos).
3. **Las reglas que no se rompen** (idioma de los textos, nada de base de datos, test antes que código).

Ejemplo real, el de Quizzo (recortado):

```markdown
# Quizzo: quiz en vivo para clase
## Cómo ejecutar
- `npm start`: servidor en el puerto 3000.
- `npm test`: vitest. Ejecútalo SIEMPRE antes de dar una tarea por terminada.
## Mapa de archivos
- `src/shared/protocol.ts`: tipos de los mensajes WebSocket (contrato).
- `src/server/game.ts`: lógica pura del juego (puntos, ranking).
- `public/`: pantalla del profesor y del móvil.
## Reglas para agentes
- Cada ejecutor edita solo su área.
- Mínimo cambio que cumple la tarea; sigue el estilo existente.
- Nunca subas secretos (`.env` está en .gitignore).
```

Consejos:

- **Corto y concreto.** Cada línea gasta contexto en todas las conversaciones. Si algo solo importa en una tarea concreta, va en el ticket, no aquí.
- **Datos, no deseos.** «Los tests se ejecutan con `npm test`» sirve; «escribe código limpio» no.
- **Ponlo al día.** Si el agente se equivoca dos veces en lo mismo, añade una regla.
- **Nunca secretos** (claves, contraseñas): el agente lee la carpeta y lo que lee viaja al modelo.

Tienes una [plantilla lista para copiar](../plantillas/AGENTS.md).

## Skills: recetas bajo demanda

Una **skill** es una carpeta con un archivo `SKILL.md`: un nombre, **cuándo usarla** y los pasos. Al empezar, el agente solo ve el nombre y la descripción (ocupan poco). La receta completa entra en el contexto **cuando toca**. Es lo contrario de `AGENTS.md`, que entra siempre.

```markdown
---
name: grill-me
description: Entrevista sin piedad sobre un plan antes de programar nada.
---
1. Haz UNA pregunta cada vez.
2. Propón tu respuesta recomendada.
3. Sigue hasta que no queden dudas.
```

Dónde viven: en `.claude/skills/` (proyecto) o en tu carpeta de usuario. opencode también las lee. Instalarlas: [capítulo 2](02-instalacion.md#instalar-las-skills-del-taller). En clase usamos las de Matt Pocock (<https://github.com/mattpocock/skills>):

| Skill | Para qué |
|---|---|
| `grill-me` | El agente te hace preguntas hasta aclarar la idea |
| `to-spec` | Convierte la conversación en una especificación |
| `to-tickets` | Parte la spec en tareas pequeñas con dependencias |
| `tdd` | Test que falla, código que lo arregla, mejora |
| `code-review` | Revisa un cambio contra las normas y contra la spec |

Cómo se llaman: en Claude Code con `/nombre` (por ejemplo `/grill-me`); en opencode se piden por su nombre en el mensaje («usa la skill grill-me»). Es una **receta en texto**: puedes abrir el `SKILL.md` y leer exactamente qué le va a decir al modelo. Hazlo antes de fiarte de una skill de otra persona (puede incluir instrucciones que no quieres; ver el riesgo de *prompt injection* en el [capítulo 6](06-revision-de-codigo.md)).

## La regla de oro: tareas pequeñas

| Así no | Así sí |
|---|---|
| «Hazme una app de quiz para clase con salas, ranking y que mole.» | «Añadir `timeLeft` al mensaje `question`.» |
| Mil decisiones las toma por ti. | «Puntos extra por responder rápido, con test.» |
| Mucho código que nadie ha revisado. | «Mostrar la cuenta atrás en el móvil.» |

Una tarea pequeña **cabe en la mesa**, se puede **comprobar** (un test, una pantalla) y, si sale mal, se tira sin perder mucho. Una buena tarea indica: objetivo, archivos que puede tocar, criterio de aceptación comprobable y qué **no** tocar. El [capítulo 4](04-pipeline-grill-spec-tickets-tdd.md) enseña a producirlas.

## Trucos de contexto

- Una conversación por tarea. Si el agente se enreda, empieza otra (`/clear` en Claude Code, sesión nueva en opencode) y dale el ticket otra vez.
- Dile **qué archivos mirar** en vez de dejar que explore todo el repo.
- Pega el error completo, no «no funciona».
- Pide un plan antes de ejecutar si la tarea no es trivial («explícame qué vas a cambiar y por qué»).

Siguiente: [4. Pipeline](04-pipeline-grill-spec-tickets-tdd.md).
