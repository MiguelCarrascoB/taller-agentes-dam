# Diapositivas · Programar con agentes de IA

Diapositivas del taller para 2º de DAM. Es un único archivo, `index.html`, con el CSS, el JavaScript y los SVG dentro. No necesita internet ni compilar nada.

- Publicadas en: https://miguelcarrascob.github.io/taller-agentes-dam/slides/
- Guía del taller: https://github.com/MiguelCarrascoB/taller-agentes-dam

## Cómo abrirlas

Abre `slides/index.html` en cualquier navegador moderno (doble clic vale). Funcionan sin conexión.

## Teclas

| Tecla | Acción |
|---|---|
| → · espacio · AvPág · Intro | Siguiente diapositiva |
| ← · RePág · Retroceso | Diapositiva anterior |
| Inicio / Fin | Primera / última |
| `N` | Mostrar u ocultar las notas del ponente (panel en la propia ventana) |
| `P` | Abrir la ventana del presentador (notas, siguiente diapositiva, número y reloj) |
| `R` | Reiniciar el reloj (en la ventana del presentador) |
| `F` | Pantalla completa |

El número de diapositiva va en la URL (`index.html#12`), así que se puede enlazar o recargar sin perder la posición. Un clic en el tercio izquierdo retrocede y en el resto avanza.

Con `N` las notas aparecen en un panel abajo **y se proyectan**: úsalo solo mientras ensayas. Para proyectar sin que se vean, pulsa `P`: se abre una ventana de presentador (`index.html?presenter#n`) con las notas, el título de la siguiente diapositiva, el número y un reloj que arranca al abrirla (`R` lo reinicia). Arrastra esa ventana a tu pantalla y proyecta la otra. Ambas ventanas se sincronizan en los dos sentidos (BroadcastChannel, con `localStorage` como respaldo), funcionan sin conexión y también desde `file://`; las dos deben abrirse en el mismo navegador. Si el navegador bloquea la ventana emergente, permítela. Las diapositivas con la etiqueta ámbar «mientras trabajan los agentes» (minutos 30–45) son para hablar mientras los agentes trabajan.

## QR

- Los QR de la diapositiva final (guía y diapositivas) son SVG generados una vez y pegados en el HTML. Para regenerarlos si cambian las URL:

  ```bash
  cd "$(mktemp -d)" && npm init -y >/dev/null && npm i qrcode
  node -e "require('qrcode').toString(process.argv[1],{type:'svg',margin:2}).then(console.log)" "https://github.com/MiguelCarrascoB/taller-agentes-dam"
  ```

- El QR para **jugar** no está en las diapositivas: lo muestra la propia app Quizzo, porque la dirección depende de cómo se arranque la app: `PUBLIC_URL` si se indica o, si no, la IP del ordenador en la red local.
