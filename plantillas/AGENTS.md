# <Nombre del proyecto>

<Una o dos frases: qué es y para quién.>

## Cómo ejecutar
- Instalar: `<comando, p. ej. npm install>`
- Arrancar: `<comando>`
- Tests: `<comando>`. Ejecútalo SIEMPRE antes de dar una tarea por terminada.

## Mapa de archivos
- `<carpeta/archivo>`: <qué contiene, en una línea>
- `<carpeta/archivo>`: <...>
- Contrato compartido entre partes (si lo hay): `<ruta>`

## Reglas para agentes
- Mínimo cambio que cumple la tarea; sigue el estilo del código existente.
- Primero un test que falle, después el código.
- Texto visible para el usuario en <idioma>; identificadores de código en inglés.
- No añadas dependencias nuevas sin avisar.
- Nunca escribas secretos (claves, contraseñas) en el código ni en el repositorio: van en `.env`, que está en `.gitignore`.
- Commits pequeños con mensajes convencionales (`feat:`, `fix:`, `docs:`, `chore:`). No hagas push a `main`.

## Reparto de trabajo (si hay varios agentes)
- <Agente/lado A> edita solo: `<rutas>`
- <Agente/lado B> edita solo: `<rutas>`
- Si necesitas tocar el área ajena o el contrato, avisa en vez de editar.

## Límites que no se rompen
- <p. ej. sin base de datos, sin login, sin paso de build>
- <p. ej. debe aguantar 40 usuarios a la vez>
