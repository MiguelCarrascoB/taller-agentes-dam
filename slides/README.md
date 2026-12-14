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
| `N` | Mostrar u ocultar las notas del ponente |
| `F` | Pantalla completa |

El número de diapositiva va en la URL (`index.html#12`), así que se puede enlazar o recargar sin perder la posición. Un clic en el tercio izquierdo retrocede y en el resto avanza.

Las notas aparecen en un panel en la parte de abajo **y se proyectan**: actívalas solo en tu pantalla o mientras ensayas. Las diapositivas con la etiqueta ámbar «mientras trabajan los agentes» (minutos 30–45) son para hablar mientras los agentes trabajan.

## QR

- Los QR de la diapositiva final (guía y diapositivas) son SVG generados una vez y pegados en el HTML. Para regenerarlos si cambian las URL:

  ```bash
  cd "$(mktemp -d)" && npm init -y >/dev/null && npm i qrcode
  node -e "require('qrcode').toString(process.argv[1],{type:'svg',margin:2}).then(console.log)" "https://github.com/MiguelCarrascoB/taller-agentes-dam"
  ```

- El QR para **jugar** no está en las diapositivas: lo muestra la propia app Quizzo, porque la URL del túnel de cloudflared (`PUBLIC_URL`) cambia en cada arranque.
