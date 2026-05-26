# Clonación de Overgear: Reglas y Convenciones

## 🛠️ Stack Tecnológico
- **Extracción (Scraping):** Python 3 + `Scrapling` (Adaptive Web Scraping Framework) / `Playwright`.
- **Frontend Clonado:** HTML5 puro, CSS (nativo), JavaScript (Vanilla). 
- **Despliegue:** Servidor estático (Hostinger).

## 👁️ Fidelidad Visual (Pixel-Perfect)
1. **Regla de Oro:** El diseño debe sentirse idéntico (colores, espaciados, tipografías, hover states, micro-interacciones).
2. **Sin Placeholders:** Extraer y usar las imágenes originales de los servidores CDN de Overgear.
3. **Tipografía:** Conservar los archivos `.woff2` y las familias CSS originales, incluso lidiando con advertencias de CORS controladas.

## 🛡️ Protocolo Anti-Bot y Extracción
- Al usar Scrapling/Playwright para navegar Overgear (protegido por Cloudflare):
  - Inyectar headers humanos, rotación de User-Agents y evasiones de Turnstile.
  - El scraping de React (Single Page Application) requiere renderizado en vivo (Post-Hydration) y esperar a que el DOM se asiente (`networkidle`).

## ⚙️ Manejo de Single Page Applications (SPA)
- **Eliminar React:** Antes de guardar el HTML, **eliminar todas las etiquetas `<script>`** originales de Webpack/Next.js para evitar que intenten re-hidratar la página offline y la destruyan.
- **Resucitar Interactividad:** Crear scripts Vanilla JS manuales para simular componentes interactivos perdidos (ej. buscadores simulados con JSON, filtros, y navegación local con `.html`).
