# 1. Qué es un harness

Un «agente de programación» no es magia: es un programa (el **harness**) que une tres piezas. Esta página explica cada una con palabras sencillas. Son las mismas ideas de la parte de Fundamentos de las diapositivas.

## LLM: el modelo

Un **LLM** (modelo de lenguaje grande) es como el autocompletar del teclado del móvil, entrenado con una parte enorme de internet y de código. Predice el siguiente trozo de texto, una y otra vez.

```text
Entrada:  public static void
Predice:  main  ->  (  ->  String  ->  []  -> ...
```

No «sabe» cosas: calcula lo más probable. Por eso a veces **se inventa cosas con total seguridad** (nombres de funciones que no existen, librerías falsas). De ahí la regla de oro de todo el taller: lo que produce, se comprueba.

## Tokens

El modelo no lee letras ni palabras sino **tokens**, trozos de texto parecidos a sílabas. Orden de magnitud: unos 4 caracteres por token en inglés, algo más caro en español. Una clase Java de 200 líneas ronda los 2.000 tokens. Importan por dos motivos: **se paga por token** en la nube, y **el contexto tiene un tope** (siguiente apartado).

## Ventana de contexto

Es la «mesa de trabajo» del modelo: solo ve lo que cabe encima. Ahí entran tus mensajes, los archivos que ha leído, los resultados de los comandos y sus propias respuestas. Si la mesa se llena, lo más viejo se pierde o se resume. Dos consecuencias prácticas:

- Más contexto **útil** da mejores respuestas; contexto basura las empeora.
- Las tareas grandes y vagas acaban desbordando la mesa. Por eso trabajamos con **tareas pequeñas** (ver [capítulo 3](03-contexto-agents-md-y-skills.md)).

## Harness = modelo + herramientas + bucle

Un modelo por sí solo solo devuelve texto. El harness le da:

1. **Herramientas**: leer un archivo, editar código, ejecutar un comando, buscar en el repositorio.
2. **Un bucle**: el modelo decide el siguiente paso, el harness lo ejecuta, el resultado vuelve al contexto, y vuelta a empezar hasta que el modelo da la tarea por terminada.

Ejemplo real de un bucle («arregla el test que falla»):

```text
modelo   -> quiero ejecutar: npm test
harness  -> 1 fallo en game.test.ts: score = 0
modelo   -> quiero leer: src/server/game.ts
modelo   -> quiero editar la línea 42
harness  -> todos los tests pasan
modelo   -> Listo: faltaba sumar los puntos.
```

Fíjate en que **el modelo nunca toca tu ordenador directamente**: pide acciones y el harness las ejecuta, normalmente pidiéndote permiso para lo delicado. Por eso es importante leer lo que te pide aprobar.

## Tres formas de tener un agente

Es el mismo patrón con distinto «cerebro»:

| | Claude Code | opencode + modelos de la nube | opencode + LM Studio |
|---|---|---|---|
| Dónde corre el modelo | Nube | Nube | Tu ordenador |
| Coste | Suscripción de pago | Hay modelos gratis; suscripción barata opcional | Gratis |
| Privacidad | El código sale | El código sale | No sale nada |
| Calidad | Muy alta | Alta | Depende de tu RAM y GPU |

Empieza por lo gratis (opencode con modelos gratuitos, o LM Studio) y sube a lo de pago solo si lo necesitas. Cómo instalar cada uno: [capítulo 2](02-instalacion.md).

## Lo que un agente NO hace por ti

- No entiende tu intención si no se la cuentas bien: hay que dársela (contexto, spec).
- No garantiza que el código sea correcto: hay que probarlo (tests) y leerlo (revisión).
- No es responsable de lo que falle en producción: lo eres tú.

Siguiente: [2. Instalación](02-instalacion.md).
