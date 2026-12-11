# Portfolio de Mario Paulo

Portfolio web de Mario Paulo, editor de vídeo (@mariopaulovfx). Web estática de una sola página.

## Ubicación y repositorio
- Carpeta: "/Volumes/MP-VFX/CLIENTES/MARIO PORU/PERSONAL/CLAUDE/PORTFOLIO"
  (SSD externo "MP-VFX"; la ruta tiene espacios: usarla siempre entre comillas).
- Trabajar siempre sobre estos archivos; no crear copias del proyecto en otras ubicaciones.
- Repo: https://github.com/mariopaulovfx/Portfolio (rama `main`). Los commits hasta el 7-oct-2026
  se subieron desde la web de GitHub; desde el 30-nov-2026 se trabaja con Git local en esta carpeta.

## Publicación
- Web pública: https://mariopaulovfx.github.io/Portfolio/ (GitHub Pages, desde la rama `main`).
- Repo: https://github.com/mariopaulovfx/Portfolio
- Cada push a `main` publica la web en vivo en uno o dos minutos. Por eso el push requiere siempre
  confirmación explícita: antes, revisar los cambios en local.
- La web vive en la subruta `/Portfolio/`: usar siempre rutas relativas, nunca rutas que empiecen por "/".
- GitHub Pages distingue mayúsculas y minúsculas aunque macOS no: los nombres de archivo en el HTML
  deben coincidir exactamente con los reales.
- Límites: GitHub rechaza archivos de más de 100 MB (avisa desde 50 MB) y el sitio no debe pasar de 1 GB.
- Tras un push, el despliegue se comprueba en la pestaña Actions del repo; si no se ve el cambio,
  recargar con Cmd + Shift + R.

## Estructura
- `index.html`: toda la web (HTML + Tailwind por CDN + un `<style>` + dos `<script>` en línea).
- `BACKGROUND/hero-bg.mp4` + `hero-bg.jpg` (poster): vídeo de fondo del hero.
- `videos/reel-N.mp4` + `reel-N.jpg` (poster): reels verticales 9:16 del carrusel.
- `videos/horizontal-<nombre>.mp4` + `.jpg` (poster): vídeos 16:9 de la vista horizontal.
- `videos/previews/<mismo nombre>.mp4`: vista previa de 4 s sin audio de cada vídeo.
- `CLIENTES/<Nombre>.jpg`: fotos de clientes (también se usa la de Manuel de Leon en el caso de éxito).
- `favicon.png`.

Secciones de `index.html`, en orden: menú flotante (`header`) → hero (vídeo desenfocado) →
`#trabajos` (carrusel de reels) → `#clientes` (tarjetas) → caso de éxito (Manuel de León) →
`#contacto` (CTA) → `footer`.

## Convenciones de código
- Tailwind CDN con `tailwind.config` en el `<head>`: colores `background`, `foreground`, `surface`,
  `surface-alt`, `accent` (#22c55e), `accent-light`, `muted`; fuente `sf`. Se usan mucho valores
  arbitrarios en px (`text-[14px]`, `mt-[30px]`); mantener ese estilo.
- Comentarios del código en inglés (como el existente).
- **Idiomas (ES/EN):** el texto fuente está en español en el HTML. Todo texto visible nuevo
  (y los atributos `title`, `aria-label`, `alt`) debe añadirse al diccionario `EN` del segundo
  `<script>`, con la clave exactamente igual al texto (sin espacios sobrantes).
- **Tema:** oscuro por defecto; el claro se aplica con `html.light` en el bloque "Light theme" del
  `<style>`. Si se usa una clase de color nueva, añadir su override para el tema claro.
- **Animaciones:** `data-reveal` (con `--reveal-delay` opcional) para la entrada de bloques;
  `data-reveal-stagger` en grids; `data-count` para contadores; `data-months-since="AAAA-MM-DD"`
  calcula meses automáticamente.
- **Reels:** para añadir uno, copiar un bloque `.reel-card` existente. El JS duplica las tarjetas
  para el bucle infinito: no duplicarlas a mano. Siempre con poster y `preload="metadata"`.
- **Formato de vídeos:** `#trabajos` tiene dos vistas, `data-view="horizontal"` (la
  predeterminada) y `data-view="vertical"`. Para añadir un horizontal, copiar una tarjeta de la
  cuadrícula horizontal. Ambas usan `.reel`/`.reel-card` y comparten la lógica de reproducción.
  La primera tarjeta de la cuadrícula horizontal es la destacada (`md:col-span-2`) y su orden en
  el HTML define cuál sale en grande al cargar. Al seleccionar otra, el JS las intercambia.
- **Hero:** la pastilla de avatares y las tarjetas de cifras (`.hero-stat`, con `data-count`) se
  actualizan a mano cuando cambien las métricas de clientes.
- **Contacto:** el correo aparece en `mailto:`, en `data-email` del botón `.copy-email` y en el
  footer: si cambia, cambiarlo en los tres sitios.
- **Nombres de archivo:** sin tildes ni caracteres especiales (las rutas en el HTML usan `%20`
  para los espacios). Las tildes dan problemas en Git sobre macOS.

## Multimedia
- Es una web con mucho vídeo: optimizar todo archivo nuevo antes de añadirlo (ffmpeg está instalado).
- Reels: MP4 H.264, máx. 1080×1920, `-movflags +faststart`, objetivo ≤ ~5 MB.
- Horizontales: 1920×1080 a 60 fps, H.264 CRF 23 desde el máster 4K, objetivo ≤ ~5 MB.
- Vídeos largos (más de 1 min): 1280×720, H.264 CRF 28, siempre por debajo de 50 MB.
- Al añadir un vídeo, crear también su vista previa: 4 s sin audio de un tramo con movimiento,
  verticales 360×640 y horizontales 854×480, H.264 CRF 28, y añadir en la tarjeta el
  `<video class="reel-preview">` después del principal.
- Vídeo de fondo: sin audio, lo más ligero posible (se ve desenfocado).
- Posters e imágenes: JPG ≤ ~150 KB; fotos de clientes de unos 300×300 px.
- No borrar ni sobrescribir assets existentes sin preguntar.

## Comprobar cambios
- Previsualizar con un servidor local (`python3 -m http.server` en la carpeta).
- En cambios visuales, hacer capturas con Puppeteer si está disponible, en móvil (390 px) y
  escritorio (1440 px), comprobando también inglés y tema claro.
- Puppeteer no está instalado por defecto. Para instalarlo: `npm install -g puppeteer`
  (fuera del proyecto: nunca crear `node_modules` ni `package.json` dentro de PORTFOLIO).

## Forma de trabajar
- Respetar el estilo visual, la estructura y las convenciones de código existentes.
- Antes de cambios grandes (reestructurar secciones, cambiar el diseño, mover o renombrar
  archivos): explicar el plan y esperar confirmación.
- Los cambios pequeños se pueden hacer directamente, indicando qué archivos se tocaron.
- Tras cambios importantes (nuevas secciones, cambios de estructura), proponer actualizar este
  CLAUDE.md. No sobrescribirlo sin aprobación.

## Git y GitHub
- Al empezar cada sesión, ejecutar `git status` y `git pull` antes de tocar nada.
- Commits pequeños y descriptivos, en español, después de cada cambio que funcione.
- No hacer `git push` sin confirmación explícita (cada push publica la web, ver "Publicación").
- Nunca `git push --force` ni reescribir el historial.
- Si hay cambios sin commitear al empezar una sesión, avisar antes de continuar.
- El disco crea archivos `._*` (ya están en `.gitignore`). Si `git rm`/`git add` no encuentra un
  archivo con tilde, usar `git add -u` / `git add -A <carpeta>`.

## Recrear un diseño desde una captura (solo si se da una imagen de referencia)
1. Implementarlo en `index.html` con las convenciones de arriba.
2. Hacer captura con Puppeteer y compararla con la referencia: espaciados, tamaños y pesos de
   fuente, colores exactos, alineación, radios, sombras, comportamiento responsive.
3. Corregir cada diferencia, ser específico ("título 32 px, referencia ~24 px") y repetir.
   Mínimo 2 rondas, hasta quedar a ~2–3 px de la referencia.
- No "mejorar" el diseño de la referencia; si se dan clases CSS o tokens, usarlos tal cual.
- Si no hay imágenes de origen, usar placeholders de https://placehold.co/ solo de forma temporal,
  y avisar antes de hacer commit si queda alguno.

## Pendientes conocidos
Al resolver un pendiente, quitarlo de esta lista en el mismo commit.
- `BACKGROUND/hero-bg.mp4` pesa 22 MB y carga con `preload="auto"`: candidato a optimizar.
- El diccionario `EN` tiene traducciones de clientes antiguos que ya no están en la web.
- `CLIENTES/Prime Editors.jpg` pesa 2,8 KB (posible baja resolución).
