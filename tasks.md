# Tareas y Estado de Clonación

## 🟢 Secciones Completadas
- [x] Extracción del DOM inicial con Playwright (bypassing Cloudflare).
- [x] Descarga de assets estáticos y estilos nativos (`style="background-image"`, `<link>`).
- [x] Extracción y replicación de las rutas de juegos (carpetas anidadas en `/games`).
- [x] Purga de etiquetas React y scripts nocivos de hidratación.
- [x] Corrección de Pointer Events (solución de bloqueos visuales tipo modal).
- [x] Implementación de Interceptor Global de Rutas (`index.html`).
- [x] Reconstrucción Estática del Motor de Búsqueda (Javascript JSON).
- [x] Funcionalidad del Carrusel de Filtros de Categorías (All Games, WoW, etc.).
- [x] Despliegue en Hostinger mediante automatización MCP y archivos Zip por Python (`shutil.make_archive`).

## 🟡 Tareas Pendientes (Clonación y Scraping Fino)
- [ ] Revisión exhaustiva de páginas secundarias (`/games/[juego]`) para verificar si heredan el buscador y el interceptor global.
- [ ] Optimización de imágenes (lazy loading manual) en caso de lentitud por renderizar todo el catálogo de Overgear.
- [ ] Scraping de páginas de producto individuales (Nivel 3) si el usuario requiere que las ofertas detalladas sean navegables.

## 🔴 Optimizaciones de Rendimiento y Mejoras (Backlog)
- [ ] Estandarizar la inyección de JS: Mover los scripts sueltos inyectados dinámicamente en el HTML a archivos `.js` externos en `/js` para mantener un DOM limpio.
- [ ] Manejo de Favicon y Web App Manifest para darle apariencia premium en Mobile y PWA.
