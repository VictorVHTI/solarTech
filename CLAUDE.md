# Solar Tech — sitio web

Sitio estático (HTML + CSS + JS vanilla, sin build ni dependencias) de Solar Tech (ENERTIUM SOLARTECH SOLUTIONS S.A. DE C.V.), empresa de ingeniería fotovoltaica en Morelia, Mich. Todo el contenido está en español.

## Despliegue
- Firebase Hosting, proyecto `solar-tech-38f05` (`.firebaserc`). Carpeta publicada: `public/`.
- `firebase deploy --only hosting`. Para ver local: `firebase serve` o cualquier servidor estático en `public/`.
- `firebase.json` reescribe toda ruta desconocida a `/index.html`.

## Estructura
```
public/
  index.html            Home (hero con video, rail de proyectos, soluciones, cotizador, contacto)
  about.html, terms.html
  pages/                Páginas internas (rutas relativas con ../)
    productos.html, nuestros-proyectos.html (metodología EPC),
    proyectos-realizados.html (portafolio), ingenierias-iniciales.html,
    supervision-ingenieria.html (Royalton, Planet), mantenimientos-correctivos.html,
    termografia-drones.html, servicios-adicionales.html
  css/
    styles.css          Estilos base heredados (header/nav, footer, etc.)
    site.css            Sistema de diseño del rediseño v1; solo aplica en <body class="site">
                        Tokens: --ink, --sun, --leaf, --sky, --cream, --paper, fuentes Made Tommy / Inter
    home.css            Secciones exclusivas del home
  js/
    SiteHeader.js       <site-header variant="overlay">  (menú; detecta si está en /pages/)
    SiteFooter.js       <site-footer>
    site.js             <site-related current="slug"> + contadores [data-count] + animación scroll + .pnav
    ImageCarousel.js    <image-carousel images='["...","..."]' autoplay="4500"> (Shadow DOM, autónomo)
    main.js, home.js    Solo en index.html
    carousel.js         Legado, no se usa
  assets/img/           Fotos por proyecto: Proyecto_Talayote, Proyecto_Woolworth,
                        Proyecto_Universidad_Marista, Proyecto_Seguros_Alamo, Proyecto_Royalton,
                        Proyecto_Planet, Mantenimientos_correctivos, mantenimiento_preventivo,
                        inspeccion, Due_Diligence, new/ (fotos sueltas del cliente)
  assets/video/         hero.mp4 + hero-poster.jpg
```

## Convenciones
- Clases del rediseño con prefijo `h-` (h-section, h-wrap, h-title, h-eyebrow, h-btn, h-cta…) y bloques tipo BEM (`proj__head`, `pcard__body`, `p-hero__img`).
- Fondos de sección alternados: `h-section--paper` / `h-section--cream`.
- Imágenes en `.webp` numeradas (`1.webp`, `2.webp`…), con `loading="lazy"` y `alt` descriptivo en español.
- Las páginas internas usan rutas `../assets/...`; el home usa `assets/...`.
- Cada página termina con `<site-related>`, `<site-footer>` y los scripts SiteHeader/SiteFooter/site.js.

## Tareas frecuentes
- **Agregar fotos a un proyecto**: copiar a `assets/img/Proyecto_X/` y añadir la ruta al arreglo `images` del `<image-carousel>` en `pages/proyectos-realizados.html`.
- **Agregar un proyecto nuevo**: nueva `<section class="h-section proj" id="...">` en `proyectos-realizados.html` (copiar una existente: encabezado, `proj__specs`, carrusel), enlace en `.pnav`, actualizar stats del hero si aplica, y tarjeta `.pcard` en el rail `#proj-rail` de `index.html`.
- **Cambiar imagen de tarjetas "Otras soluciones"**: arreglo `ST_SERVICES` en `js/site.js`.
- **Agregar página al menú**: `js/SiteHeader.js` (dropdown) y `ST_SERVICES` en `js/site.js`.

## Historial de cambios del cliente
- 2026-12: Fotos nuevas `assets/img/new/roof.jpeg` (técnicos en azotea con paneles) como hero de `proyectos-realizados.html`, y `assets/img/new/barco.jpeg` (técnicos en muelle frente al barco "Don Fili") como fondo del CTA final de esa misma página. Ese CTA usa la variante `.h-cta--tall` (site.css) para que se vea más alto y la foto sea visible. Petición de Said Marin.
- Contacto del cliente: Said Marin (manda cambios por WhatsApp).

## Notas
- Ignorar cambios en archivos `.DS_Store`; no commitearlos.
