# Arquitectura de Clonación (Overgear)

## 📂 Estructura del Frontend Estático

```text
/overgear_clone
│
├── index.html               # Página principal del proyecto
├── /css
│   └── styles.css           # Estilos inyectados y utilidades nativas
├── /js
│   ├── interceptor.js       # Interceptor global para ruteo local (href -> .html)
│   ├── search_engine.js     # Buscador JSON simulado y lógica de filtros visuales
│   └── fix_blockers.js      # Removedor dinámico de modales fantasma
│
├── /games                   # Sub-carpetas de cada juego y categoría clonada
│   ├── /wow
│   │   └── index.html
│   ├── /d2
│   │   └── index.html
│   └── ...
│
└── /docs                    # Memoria persistente del proyecto (este directorio)
```

## 🕸️ Arquitectura de Extracción
La extracción se realiza mediante un flujo de doble fase:
1. **Scraping Inicial (Playwright/Scrapling):** Carga la página real para ejecutar el ciclo de vida de React, capturar el DOM completamente hidratado y extraer los elementos interactivos.
2. **Sanitización del DOM (BeautifulSoup):** Se descarga el HTML resultante y un script en Python (offline) purga elementos nocivos (scripts nativos, web-vitals, tracking) y reescribe los enlaces relativos o absolutos rotos.

## 🖼️ Flujo de Descarga de Assets
- **Imágenes:** Descargadas usando sus URLs originales (`<img>`, `<source>`, `style="background-image"`), guardadas localmente o consumidas directamente del CDN si son estables. Se da preferencia a WebP.
- **Fuentes (Fonts):** Los enlaces `@font-face` en CSS y `<link rel="preload">` se respetan o se re-descargan localmente para evadir errores 404/CORS que rompen la tipografía principal del sitio.
