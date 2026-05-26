# Registro de Bugs y Soluciones (Troubleshooting)

Este archivo consolida los errores críticos encontrados durante el proceso de clonación estática y sus resoluciones aplicadas para no repetir fallas.

## Bug 1: Clics Muertos y Elementos Bloqueadores (Pointer Events)
- **Error:** El sitio carga visualmente perfecto, pero ningún botón ni enlace responde a los clics del ratón.
- **Causa Raíz:** Modales invisibles inyectados por servicios de terceros (como el banner de CookieYes `.cky-overlay` o Trustpilot) cubren todo el DOM con un `z-index` altísimo, capturando los eventos de puntero.
- **Solución Aplicada:** Inyección de un parche CSS global usando BeautifulSoup:
  ```css
  [class*="overlay"], [class*="consent"] { display: none !important; pointer-events: none !important; }
  a, button { position: relative; z-index: 99999 !important; pointer-events: auto !important; }
  ```

## Bug 2: Enrutamiento Roto (Error 404 en Hostinger)
- **Error:** Al hacer clic en el juego "Destiny 2", la URL se va a `/games/d2` y el servidor devuelve 404 Not Found.
- **Causa Raíz:** El router de React / Next.js no requiere extensiones de archivo en el Frontend, pero un servidor estático requiere cargar el archivo físico `/games/d2/index.html`.
- **Solución Aplicada:** Creación de un interceptor JavaScript global que atrapa los clics en los enlaces `<a>`, lee la URL de destino y fuerza que termine en `/index.html` antes de redirigir usando `window.location.href`.

## Bug 3: Interfaz Reactiva Muerta (Buscador y Filtros)
- **Error:** Escribir en el buscador recarga la página o no hace nada. Los filtros de categoría (Action RPG, MMO) están inutilizables.
- **Causa Raíz:** Las Single Page Applications carecen de funcionalidad estática; todo es hidratado por Webpack.
- **Solución Aplicada:** Extracción de metadatos locales (parsing de todos los juegos renderizados) para crear un archivo/array JSON en memoria. Se inyectó código Vanilla JS para:
  1. Capturar el evento `input` del buscador para filtrar el JSON y dibujar un menú desplegable simulado.
  2. Activar los filtros mediante `display: none` / `display: block` visual sobre el grid original de las tarjetas de juegos.

## Bug 4: Parpadeos y CORS Masivos (Hidratación Fallida)
- **Error:** La página en Hostinger o localhost se queda en blanco repentinamente o lanza miles de errores de recursos en la consola de Chrome.
- **Causa Raíz:** El DOM se cargó como un documento estático, pero los fragmentos `<script>` de React intentaron reconstruir el Virtual DOM (Re-hidratación) fallando estrepitosamente por no tener el backend.
- **Solución Aplicada:** Destrucción preventiva total. Todo tag `<script>` del código fuente nativo de Overgear fue extraído y purgado (`script.decompose()`) antes de salvar el HTML principal. Solo los scripts inyectados manualmente sobrevivieron.
