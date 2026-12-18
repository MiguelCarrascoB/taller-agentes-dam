# Taller: programar con agentes de IA

Guía para seguir en casa después del taller de 60 minutos para 2º de DAM. Aquí está por escrito, y con más detalle, lo que vimos en clase. No hace falta haber estado: puedes empezar desde cero.

- Diapositivas de la clase: <https://miguelcarrascob.github.io/taller-agentes-dam/slides/>
- App de ejemplo (la que construyeron los agentes en clase): <https://github.com/MiguelCarrascoB/quiz-en-vivo> (Quizzo, un quiz en directo con Node y TypeScript). Las etiquetas `00-esqueleto`, `01-spec`, `02-contrato` y `99-final` marcan cada paso.

## Qué vas a aprender

1. Qué es un agente de programación («harness») y por qué Claude Code, opencode y opencode con un modelo local son el mismo patrón.
2. Cómo instalarlo, **empezando por lo gratis**.
3. Cómo darle contexto (`AGENTS.md`, skills) y trabajar con tareas pequeñas.
4. El pipeline: grill, spec, tickets, TDD, revisión.
5. Cómo repartir trabajo entre varios agentes sin que se pisen.
6. Cómo revisar lo que hacen, porque **tú sigues siendo el responsable del código**.

## Orden de lectura

| # | Archivo | Para qué |
|---|---|---|
| 1 | [guia/01-que-es-un-harness.md](guia/01-que-es-un-harness.md) | Los conceptos base: LLM, tokens, contexto, harness |
| 2 | [guia/02-instalacion.md](guia/02-instalacion.md) | Instalar opencode, LM Studio o Claude Code (Windows, macOS, Linux) |
| 3 | [guia/03-contexto-agents-md-y-skills.md](guia/03-contexto-agents-md-y-skills.md) | `AGENTS.md`, skills y tareas pequeñas |
| 4 | [guia/04-pipeline-grill-spec-tickets-tdd.md](guia/04-pipeline-grill-spec-tickets-tdd.md) | El pipeline completo con ejemplos |
| 5 | [guia/05-agentes-en-paralelo.md](guia/05-agentes-en-paralelo.md) | Worktrees, herdr/tmux y cómo repartir a mano (y el script `orquestar`) |
| 6 | [guia/06-revision-de-codigo.md](guia/06-revision-de-codigo.md) | Agentes que revisan, y cómo revisar tú |
| 7 | [guia/07-ejercicios.md](guia/07-ejercicios.md) | 4 ejercicios con Quizzo |
| - | [glosario.md](glosario.md) | Todos los términos, en una línea |
| - | [plantillas/AGENTS.md](plantillas/AGENTS.md) | Plantilla de `AGENTS.md` para tus proyectos |

Si te pierdes con una palabra, búscala en el [glosario](glosario.md).

## Antes de empezar: tus datos

Cuando usas un modelo en la nube (Claude Code, opencode con modelos remotos), **el código y los archivos que el agente lee salen de tu ordenador** hacia el servidor del proveedor. Algunos modelos gratuitos además pueden usar tus datos para mejorar el modelo. No les des claves, datos personales ni trabajos de clase que no puedas compartir. Con **LM Studio** el modelo corre en tu máquina y no sale nada, a cambio de ser más lento y menos listo.

## Honestidad académica

Úsalo para aprender: que te explique un error, que te pregunte, que revise tu código. No entregues como tuyo lo que no entiendes, y pregunta en cada módulo qué está permitido. Si lo usas, dilo.

## Licencia y créditos

Las skills `grill-me`, `to-spec`, `to-tickets`, `tdd` y `code-review` son de Matt Pocock (<https://github.com/mattpocock/skills>). La revisión «thermo-nuclear» es de Cursor (<https://github.com/cursor/plugins>). goodcodereview es de n0nuser (<https://goodcodereview.com>). Cada una tiene su propia licencia.
