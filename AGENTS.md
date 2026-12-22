# Instrucciones para agentes de IA (`migueltomasamat/materiales-daweb`)

Este repositorio contiene los apuntes públicos del módulo **Despliegue de Aplicaciones Web** construidos con **Zensical** y desplegados en **GitHub Pages** (`.github/workflows/docs.yml`).

## Reglas editoriales y técnicas del proyecto

1. **Mantenimiento curso a curso:** antes de actualizar versiones de lenguajes, frameworks, imágenes Docker o repositorios de clase, consulta siempre [`MANTENIMIENTO_CURSOS.md`](./MANTENIMIENTO_CURSOS.md).
2. **Estructura de páginas:**
   - La **Guía del módulo** (`docs/guia/index.md`), cada **Unidad Didáctica** (`docs/temario/udXX/index.md`) y cada **Boletín** (`docs/ejercicios/udXX.md`) se consolidan en **una sola página** con `hide: [navigation]` en el frontmatter (sin barra lateral izquierda; la tabla de contenidos derecha es ocultable desde el botón del header).
   - No crear apartados específicos de grupo (*Temporalización*, *Recuperación*, *Proyecto de evaluación*, horarios concretos) salvo indicación expresa del docente (esos aspectos se gestionan en **Aules**).
   - En `Recursos`, **Bibliografía del módulo** y **Manuales adicionales** tienen una única entrada en el aside izquierdo y enlazan desde su índice a las fichas/manuales individuales.
3. **Estilos globales (`docs/stylesheets/extra.css`):**
   - Todas las tablas ocupan el **100 % del ancho** y llevan encabezado diferenciado en azul marino (adaptado a modo claro y oscuro).
4. **Figuras interactivas (`docs/assets/udXX/*.html`):**
   - Archivos HTML **100 % autocontenidos** (sin CDN externas).
   - Incrustados con `<iframe class="anatomy-embed" src="../../assets/udXX/..." loading="lazy"></iframe>`.
   - Deben implementar sincronización de tema (`anatomy-theme`), autoaltura (`anatomy-resize` + `ResizeObserver`), controles por clic (sin animar solo con *hover*), botón **`▶ Play`** a la izquierda con **2 s de pausa** entre pasos, soporte de `prefers-reduced-motion` y contraste verificado en modo claro y oscuro (`--ok-fg: #052e16` en oscuro).
5. **Recursos locales:** no enlazar imágenes a servidores externos ni a `notion-file-block://`; guardar portadas/logos en `docs/assets/` o sustituir diagramas por figuras interactivas propias.
6. **Exportación a PDF:** el header incluye botón de impresión/PDF (`docs/javascripts/pdf-export.js`) con reglas `@media print` en `docs/stylesheets/extra.css`.
7. **Compilación y despliegue:** antes de hacer `commit` y `push` a `main`, verificar siempre con `uvx zensical build --clean` (`No issues found`).
