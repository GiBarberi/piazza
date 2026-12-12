# Piazza · Scuola di italiano online

Proyecto final del curso de Desarrollo Web (Coderhouse). Autora: Graciela Barberi.

Sitio web estático de 5 páginas para una escuela virtual de italiano (ficticia) con clases en vivo por Google Meet o Microsoft Teams.

**🌐 Sitio desplegado en Vercel:** https://piazza-chi.vercel.app/

## Páginas

| Archivo | Contenido |
|---|---|
| `index.html` | Inicio: presentación, por qué Piazza, cómo funcionan los cursos, galería (carousel) y llamado a la acción |
| `pages/cursos.html` | Niveles del A1 al C2 y cursos especiales |
| `pages/clases-en-vivo.html` | Plataformas, horarios, pasos para la primera clase, modal y acordeón de dudas técnicas |
| `pages/docentes.html` | Profesores y método comunicativo |
| `pages/inscripcion.html` | Pasos para inscribirse, qué incluye cada curso y preguntas frecuentes |

## Tecnologías

- **HTML5 semántico:** `header`, `nav`, `main`, `section`, `article`, `footer`, `figure`; un solo `h1` por página.
- **SCSS** con arquitectura de partials, compilado a `styles/style.css`.
- **Bootstrap 5.3** por CDN: navbar responsiva con menú hamburguesa en las 5 páginas, carousel, modal, acordeón e insignias, todo estilado desde SCSS con la paleta propia.
- **AOS 2.3.4** por CDN: animaciones al hacer scroll.
- **Google Fonts:** Plus Jakarta Sans.

## Estructura de archivos

```
index.html
pages/
  cursos.html
  clases-en-vivo.html
  docentes.html
  inscripcion.html
assets/
  img/                     ilustraciones propias en SVG, con nombres descriptivos
scss/
├── main.scss              único punto de entrada: solo @use
├── utilities/
│   ├── _variables.scss    paleta, tipografía, sombras, radios, espaciado, breakpoints
│   └── _mixins.scss       mixins con parámetros, placeholders para @extend y función rem()
├── base/
│   ├── _base.scss         reseteo, body y @keyframes
│   └── _tipografia.scss   títulos, textos y enlaces
├── layout/
│   ├── _header.scss
│   ├── _nav.scss          navbar de Bootstrap personalizada
│   ├── _secciones.scss
│   └── _footer.scss
└── components/
    ├── _buttons.scss
    ├── _cards.scss
    ├── _figuras.scss
    ├── _listas.scss
    ├── _tabla.scss
    ├── _carousel.scss
    ├── _insignias.scss
    ├── _acordeon.scss
    └── _modal.scss
styles/
  style.css                CSS compilado (no se edita a mano)
```

## SCSS aplicado

- **Variables:** todos los colores, sombras, radios, espaciados y breakpoints viven en `_variables.scss`; ningún componente tiene valores escritos a mano.
- **Nesting y `&`:** estados (`&:hover`, `&:focus-visible`, `&:active`), modificadores (`&-principal`, `&-logo`) y media queries anidados.
- **Mixins con parámetros:** `desde($ancho)`, `boton-variante($fondo, $texto, $fondo-hover, $texto-hover, $borde)`, `animar-entrada($nombre, $duracion, $retraso)`, `escalonar($cantidad, $paso)`, `caja($padding)`, `padding-lateral($vertical)`.
- **@extend:** placeholders `%superficie` (tarjetas y pasos) y `%titulo` (títulos).
- **Operadores:** escala de espaciado (`$espacio * 3`), función `rem()` con `math.div`, demoras calculadas en un bucle `@for`.

## Responsive

Mobile-first con media queries en `768px` (tablet) y `1024px` (escritorio). Las 5 páginas se probaron en 12 anchos entre 375px y 1400px: sin scroll horizontal ni elementos comprimidos o cortados.

## Animaciones

- **Nativas (SCSS):** `@keyframes aparecer-arriba` y `aparecer-zoom` en la presentación de cada página, y `transition` en botones, tarjetas, links y navbar.
- **Librería (AOS):** títulos, tarjetas, pasos, galería, tabla y acordeón aparecen al hacer scroll.
- Todo respeta la preferencia "reducir movimiento" del sistema.

## SEO y accesibilidad

- Cada página tiene `<title>`, `meta description` y `meta keywords` propios, más Open Graph y favicon.
- Todas las imágenes tienen `alt` descriptivo.
- Las fotos (docentes y clase en vivo) están en formato WebP, con ancho y alto declarados y carga diferida (`loading="lazy"`) fuera de la primera pantalla.
- Auditoría con axe-core (WCAG 2 AA) en celular y escritorio: 0 errores, incluido el contraste.

## Cómo compilar el SCSS

```bash
sass scss/main.scss styles/style.css --no-source-map
# o en modo watch
sass --watch scss/main.scss:styles/style.css
```

## Entregas anteriores

| Entrega | Repositorio |
|---|---|
| 1 · Estructura HTML | https://github.com/GiBarberi/piazza-entrega-1 |
| 2 · Estilos | https://github.com/GiBarberi/piazza-entrega-2 |
| 3 · Flexbox | https://github.com/GiBarberi/piazza-entrega-3 |
| 4 · Grid y responsive | https://github.com/GiBarberi/piazza-entrega-4 |
| 5 · Bootstrap | https://github.com/GiBarberi/piazza-entrega-5 |
| 6 · Git y GitHub Pages | https://github.com/GiBarberi/piazza-entrega-6 |
| 7 · Arquitectura SCSS | https://github.com/GiBarberi/piazza-entrega-7 |
| 8 · Animaciones y responsive | https://github.com/GiBarberi/piazza-entrega-8 |
| 9 · SEO y accesibilidad | https://github.com/GiBarberi/piazza-entrega-9 |
