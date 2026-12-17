# 7. Ejercicios con Quizzo

Cuatro ejercicios sobre la app de clase (<https://github.com/MiguelCarrascoB/quiz-en-vivo>). Haz **cada uno con el pipeline** del [capítulo 4](04-pipeline-grill-spec-tickets-tdd.md): grill, spec, tickets, TDD, revisión. Ve de menor a mayor dificultad, o elige el que te guste.

## Preparación (una vez)

```bash
git clone https://github.com/MiguelCarrascoB/quiz-en-vivo
cd quiz-en-vivo
git checkout 00-esqueleto        # la versión básica de la que partimos en clase
npm install
npm test                         # debe pasar antes de tocar nada
npm start                        # abre http://localhost:3000 (pantalla del profesor)
```

Para jugar con el móvil, conéctalo **a la misma wifi** que el ordenador. `npm start` detecta la IP de tu ordenador en la red local, así que el QR de la pantalla del profesor ya apunta a `http://<tu-ip>:3000/play`. Si el móvil no carga la página:

- Revisa que el cortafuegos del ordenador deje entrar conexiones al puerto 3000.
- Ten en cuenta que algunas redes (de invitados, de centros) aíslan los dispositivos entre sí.

Para que entren móviles desde fuera de tu red necesitas un túnel: cualquier servicio que dé una URL pública HTTPS a `localhost:3000`. Arranca entonces con `PUBLIC_URL=https://tu-url npm start` (en PowerShell: `$env:PUBLIC_URL="https://tu-url"; npm start`) para que el QR use esa URL.

`docs/mejoras-posibles.md` trae el menú de mejoras de clase. La etiqueta `99-final` es una versión terminada por agentes: úsala para comparar, no para copiar.

Cómo se juega: el profesor abre `/` (código de sala y QR) y cada móvil entra en `/play` con un nombre de hasta 16 caracteres. Si recargas la página o se corta la conexión, vuelves con el mismo nombre y los mismos puntos: el móvil guarda un `playerToken` en `localStorage` y solo ese navegador puede recuperar el nombre (desde otro sale «Ese nombre ya está en uso»). Si un móvil se bloquea sin cerrar la conexión, el servidor lo detecta con un ping cada 10 s y libera el nombre en unos 20 s. En la sala de espera, el profesor puede hacer clic en un nombre para **expulsar** a ese jugador (pide confirmación): su móvil muestra «Has sido expulsado» y ese nombre ya no puede volver a esa sala.

Reglas del juego: trabaja en **una rama** (`git switch -c ejercicio-1`), commits pequeños, `npm test` en verde antes de dar algo por terminado, y **lee cada diff** antes de aceptarlo. Anota qué falló del agente: es lo más valioso del ejercicio.

---

## Ejercicio 1: categorías de preguntas (fácil)

**Objetivo.** Cada pregunta del archivo `data/preguntas.json` tiene una categoría («Git», «Java», «IA»...). La pantalla del profesor la muestra encima de la pregunta y el móvil también. (Ampliación opcional: al final, decir en qué categoría ha acertado más cada jugador.)

- **Qué practicas:** contrato primero (la categoría viaja en `question`, así que cambia `src/shared/protocol.ts`), un ticket de servidor y otro de interfaz.
- **Hecho cuando:** hay un test que comprueba que `question` incluye la categoría; la pantalla la muestra; las preguntas antiguas sin categoría siguen funcionando.
- **Pista para el grill:** ¿qué pasa si una pregunta no tiene categoría? ¿es opcional?

## Ejercicio 2: modo equipos (medio)

**Objetivo.** Al unirse, el jugador elige un equipo (por ejemplo, rojo o azul, con nombres originales y sin copiar marcas ajenas). El ranking muestra también la **puntuación por equipo**.

- **Qué practicas:** un cambio de protocolo con varios mensajes (`join` con equipo, `reveal` y `end` con ranking por equipos), y repartir en paralelo servidor e interfaz con worktrees ([capítulo 5](05-agentes-en-paralelo.md)).
- **Hecho cuando:** tests de la suma por equipo, incluidos casos límite (equipo vacío, un solo jugador, 40 jugadores); dos terminales de móvil distintas juegan en equipos distintos.
- **Pista para el grill:** ¿cuántos equipos? ¿cómo se reparten los que no eligen? ¿cuenta la media o la suma (y qué pasa si un equipo tiene más gente)?

## Ejercicio 3: exportar resultados a CSV (medio)

**Objetivo.** Al terminar, el profesor puede descargar un archivo `.csv` con `apodo,puntos,posicion` desde la pantalla final.

- **Qué practicas:** una función **pura** con TDD (genera el texto CSV a partir del ranking), añadir una ruta HTTP al servidor y un botón en la UI.
- **Hecho cuando:** test con apodos que incluyen comas, comillas y saltos de línea (hay que escaparlos); el archivo abre bien en una hoja de cálculo; no se guarda nada en disco del servidor (sigue sin haber base de datos).
- **Pista para el revisor:** ¿se puede inyectar una fórmula si el apodo empieza por `=`? Pídele a un agente revisor que lo piense y comprueba si tiene razón.

## Ejercicio 4: versión Android con WebView (difícil, para quien sepa Kotlin)

**Objetivo.** Una app Android en Kotlin que muestre la pantalla del jugador de Quizzo dentro de un `WebView`, con un campo para escribir la dirección del servidor y recordarla.

- **Qué practicas:** que un agente trabaje en un lenguaje y entorno que ya conoces, y que **tú puedas juzgar su código**. El servidor es el de Quizzo y no hace falta tocarlo.
- **Hecho cuando:** la app entra en una sala, responde a una pregunta y funciona al girar la pantalla sin perder la sesión; la configuración del WebView no habilita más de lo necesario; no hay URLs ni claves en el código.
- **Cuidado:** el emulador no ve `localhost` del ordenador (es `10.0.2.2`), y desde Android 9 el HTTP sin cifrar está bloqueado por defecto: prepara el túnel HTTPS. Pregúntale al agente por qué y comprueba la respuesta en la documentación oficial de Android.
- **Pista para el grill:** ¿WebView o reescribir la pantalla en Kotlin nativo? Que el agente te haga el análisis de pros y contras y tú decides.

---

## Al terminar cada ejercicio

1. `npm test` en verde y el juego probado con dos móviles o dos pestañas.
2. Una revisión con un agente revisor ([capítulo 6](06-revision-de-codigo.md)) y, aparte, tu propia lectura del diff.
3. Escribe cinco líneas: qué decidiste tú, qué hizo el agente, qué se equivocó y cómo lo detectaste. Si lo entregas en algún módulo, di que lo hiciste con agentes.

## Si te atascas

- Vuelve al último punto que funcionaba en tu rama (`git reset --hard <commit o etiqueta>`, p. ej. `git reset --hard 02-contrato`) y reintenta con un ticket más pequeño.
- Abre la conversación con el agente en una sesión nueva y pásale solo el ticket, no el historial.
- Pega el error completo, y pregunta «¿qué hipótesis hay y cómo la compruebo?», no «arréglalo».
