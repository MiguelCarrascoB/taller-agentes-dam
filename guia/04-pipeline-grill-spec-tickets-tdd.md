# 4. El pipeline: grill, spec, tickets, TDD, revisión

```text
grill-me  ->  to-spec  ->  to-tickets  ->  tdd  ->  code-review
te pregunta   lo decidido     tareas pequeñas  test, luego   otro agente
              por escrito     e independientes código        busca fallos
```

Es la manera de pasar de «tengo una idea vaga» a «código pequeño y comprobado» sin que el agente decida por ti. Cada paso tiene una skill (ver [capítulo 3](03-contexto-agents-md-y-skills.md)). Los ejemplos son de Quizzo.

## 1. grill-me: que el agente te pregunte

Escribes `/grill-me` y una idea: «mejorar el quiz en vivo para clase». El agente hace **una pregunta cada vez**, propone una respuesta y no para hasta no tener dudas. En clase, la clase respondía a mano alzada.

```text
agente: ¿Qué pasa cuando se acaba el tiempo y alguien no ha respondido?
        Propongo: cuenta como fallo y se muestra la respuesta correcta.
tú:     Vale, pero que sume 0 y se vea «sin respuesta».
```

Qué ganas: te obliga a **decidir** lo que de otro modo habría decidido el agente a su aire. Qué hacer tú: responder con criterio. Si no sabes, di «no lo sé, ¿qué opciones hay?».

## 2. to-spec: lo decidido, por escrito

`/to-spec` convierte esa conversación en una **especificación**: qué se construye, qué no, y qué significa «hecho». Sin entrevistar de nuevo. Guárdala en el repositorio (en Quizzo, `docs/spec.md`) para que cualquier agente nuevo la lea y para tener algo contra lo que revisar.

Una spec útil responde: objetivo, comportamiento esperado, casos límite, lo que queda fuera. **Léela.** Si no refleja lo que acordasteis, corrígela antes de seguir: un error aquí se multiplica en todo lo demás.

## 3. to-tickets: tareas pequeñas

`/to-tickets` parte la spec en **tickets**: trozos pequeños, independientes y con un orden claro. En Quizzo cada ticket es un archivo `docs/tickets/<server|ui>-NN-<slug>.md`, con el formato que fija la sección «Tickets y spec» de `AGENTS.md` (y `docs/agents/issue-tracker.md`, que es lo que leen `to-spec` y `to-tickets` para saber dónde escribir, sin GitHub Issues ni `/setup-matt-pocock-skills`). Ejemplo:

```markdown
<!-- docs/tickets/server-01-puntos-por-rapidez.md -->
# server-01: Puntos por rapidez

**Qué construir:** responder antes da más puntos.
**Archivos:** src/server/game.ts, test/game.test.ts
**No toques:** public/, src/shared/protocol.ts
**Bloqueado por:** ninguno
**Estado:** ready-for-agent

- [ ] Acierto al instante: 200 puntos
- [ ] Acierto al final: 100 puntos
- [ ] Fallo: 0 puntos
```

Observa que el ticket dice los **archivos permitidos** y los **prohibidos**: es lo que permite que dos agentes trabajen a la vez sin pisarse ([capítulo 5](05-agentes-en-paralelo.md)). Al prefijo (`server-`, `ui-`) se le llama el «lado» del ticket, y cada ticket es de **un solo lado**. Esto contradice a propósito a `to-tickets`, que por defecto pide rebanadas verticales (todas las capas en un ticket): aquí trabajan dos ejecutores en paralelo, uno por lado, así que una mejora que toca los dos lados se parte en un ticket `server-` y otro `ui-`. Que se escriba el test primero lo pide el encargo del ejecutor (TDD), no hace falta repetirlo en cada ticket.

## Antes de repartir: el contrato

Si servidor y pantalla se comunican con mensajes, el **formato de los mensajes se decide primero** y se guarda en un archivo compartido. En Quizzo es `src/shared/protocol.ts`:

```ts
type ServerMsg =
  | { t: 'question'; question: Omit<Question,'correct'>;
      index: number; total: number; endsAt: number }  // campo nuevo: instante (ms) en que se cierra
  | { t: 'reveal'; correct: number; leaderboard: PlayerView[] } // ...
```

Si cada agente se inventa su formato, no encajará. Se cambia en `main` **antes** de repartir. Es como acordar el enchufe antes de fabricar el cargador.

## 4. tdd: primero el test

La skill `tdd` sigue el ciclo **rojo, verde, mejorar**:

1. **Rojo**: escribe un test que describe lo que quieres y falla.
2. **Verde**: el código mínimo para que pase.
3. **Mejorar**: limpia sin romper el test.

Un test real del esqueleto (`test/game.test.ts`; `qs` son dos preguntas de prueba, en `q1` la correcta es la opción 1, y `score()` lee la puntuación del ranking):

```ts
it('correct answer gives 100, wrong gives 0', () => {
  const g = new Game(qs);
  g.join('Ana');
  g.join('Bob');
  g.start();
  expect(g.answer('Ana', 'q1', 1)).toBe(true);
  expect(g.answer('Bob', 'q1', 0)).toBe(true);
  expect(score(g, 'Ana')).toBe(100);
  expect(score(g, 'Bob')).toBe(0);
  expect(g.answerCount()).toBe(2);
});
```

El test es la **red de seguridad del agente**: sin él, el agente puede afirmar que algo funciona sin que sea cierto. Con él, el propio bucle del harness ([capítulo 1](01-que-es-un-harness.md)) ejecuta `npm test`, ve el fallo y se corrige solo. Cuidado: pide que el test **falle primero**; un test que nunca ha fallado no demuestra nada. Y lee los tests: que pasen no sirve si comprueban lo equivocado.

## 5. code-review

Otro agente (no el que escribió el código) revisa el resultado contra la spec. Ver [capítulo 6](06-revision-de-codigo.md).

## Prompts de arranque (copia y adapta)

```text
/grill-me Quiero mejorar <tu proyecto>. Contexto: lee AGENTS.md.
/to-spec
/to-tickets
Resuelve docs/tickets/server-01-*.md con TDD. Haz commit en esta rama.
```

## Cuándo NO usarlo entero

Para un cambio de una línea, el pipeline es excesivo: pídelo directamente con un test. Úsalo cuando la idea es difusa, toca varios archivos o va a repartirse entre varios agentes.

## Si el agente se desvía

- No cumple el ticket: el ticket era ambiguo. Mejora el criterio de aceptación y reinicia la conversación.
- Toca archivos prohibidos: revierte (`git checkout -- <archivo>`) y repítelo recordándole la regla.
- «Todo pasa» sin ejecutar nada: pídele que ejecute `npm test` y pegue la salida.

Siguiente: [5. Agentes en paralelo](05-agentes-en-paralelo.md).
