# Piazza · Scuola di italiano online
## Entrega 9 · SEO on-page y accesibilidad

Sitio de una escuela virtual de italiano (ficticia) con clases en vivo por Google Meet o Microsoft Teams.
Proyecto del curso de Desarrollo Web (Coderhouse). Autora: Graciela Barberi.

**Sitio publicado:** https://gibarberi.github.io/piazza-entrega-9/

## SEO on-page

Cada página tiene su propio `<title>`, su `meta description` y sus keywords integradas en el `<h1>`, los `<h2>` y el texto, sin repetirlas de más. No se usa `meta keywords` porque Google no la tiene en cuenta. Además se sumaron etiquetas Open Graph (para compartir en redes), `meta robots` y el favicon.

| Página | Keyword principal | `<title>` | `<h1>` |
|---|---|---|---|
| `index.html` | escuela de italiano online, clases en vivo | Escuela de italiano online con clases en vivo \| Piazza | Aprendé italiano online con clases en vivo |
| `pages/cursos.html` | cursos de italiano online, niveles A1 a C2 | Cursos de italiano online del A1 al C2 \| Piazza | Cursos de italiano online |
| `pages/clases-en-vivo.html` | clases de italiano en vivo, Google Meet, Teams | Clases de italiano en vivo por Google Meet o Teams \| Piazza | Clases de italiano en vivo por Meet o Teams |
| `pages/docentes.html` | profesores de italiano, método comunicativo | Profesores de italiano y método comunicativo \| Piazza | Profesores de italiano y método |
| `pages/inscripcion.html` | inscripción curso de italiano, prueba de nivel gratis | Inscripción a cursos de italiano y prueba de nivel gratis \| Piazza | Inscripción a los cursos de italiano |

## HTML semántico

- Un solo `<h1>` por página y jerarquía de títulos sin saltos (h1 → h2 → h3).
- El bloque de texto de cada presentación pasó de `<div>` a `<header>` de su sección.
- Las tarjetas de plataformas pasaron de un `<div>` a una lista `<ul>` / `<li>`, igual que el resto de los grupos de tarjetas.
- Los `<div>` que quedan son los que exige Bootstrap (navbar, carousel, modal, acordeón) o el contenedor con scroll de la tabla.

## Nombres de archivos

Las imágenes se renombraron con nombres descriptivos que incluyen keywords:

| Antes | Después |
|---|---|
| `portada-piazza.svg` | `escuela-italiano-online-plaza.svg` |
| `cursos-niveles.svg` | `niveles-cursos-italiano-a1-c2.svg` |
| `clases-en-vivo.svg` | `clases-italiano-en-vivo-videollamada.svg` |
| `docentes-dialogo.svg` | `dialogo-en-italiano-buongiorno.svg` |
| `inscripcion-ticket.svg` | `inscripcion-cursos-italiano.svg` |
| `fondo-azulejo.svg` | `patron-azulejos-italianos.svg` |

## Accesibilidad

- Todas las imágenes tienen `alt` descriptivo (qué muestra la imagen, no "imagen" ni "foto").
- **Contraste:** se auditaron las 5 páginas con [axe-core](https://github.com/dequelabs/axe-core) según WCAG 2 AA, en celular y escritorio: **0 errores**, incluido el contraste de texto y fondo.
- La tabla de horarios, que en celular se desliza de costado, ahora se puede enfocar con el teclado (`tabindex="0"`, `role="region"` y `aria-label`) y muestra un contorno visible al enfocarla.
- Se mantienen los estados `:focus-visible`, los `aria-label` de la navbar, el carousel y el modal, y el respeto a "reducir movimiento" en las animaciones.

## Estructura SCSS

```
scss/
├── main.scss              # único punto de entrada (con @use)
├── utilities/
│   ├── _variables.scss    # paleta, tipografía, sombras, radios, breakpoints
│   └── _mixins.scss       # desde(), padding-lateral(), transicion, foco-visible, lista-limpia, caja(), elevar-al-hover
├── base/
│   ├── _base.scss         # reseteo del box model y body
│   └── _tipografia.scss   # títulos, textos y enlaces
├── layout/
│   ├── _header.scss       # encabezado fijo y barra superior
│   ├── _nav.scss          # navbar de Bootstrap personalizada
│   ├── _secciones.scss    # bandas, presentación con grid y banda final
│   └── _footer.scss       # pie de página
└── components/
    ├── _buttons.scss
    ├── _cards.scss        # tarjetas, grillas de tarjetas y pasos
    ├── _figuras.scss
    ├── _listas.scss
    ├── _tabla.scss
    ├── _carousel.scss     # carousel de Bootstrap
    ├── _insignias.scss    # badges de Bootstrap
    ├── _acordeon.scss     # acordeón de Bootstrap
    └── _modal.scss        # modal de Bootstrap
css/
└── style.css              # generado por la compilación: no se edita a mano
```

- **Variables:** ningún partial de `layout/` o `components/` tiene colores escritos a mano; todos usan `utilities/_variables.scss`.
- **Nesting y `&`:** estados (`&:hover`, `&:focus-visible`, `&:active`), modificadores (`&-principal`, `&-logo`) y media queries anidados en cada componente.
- **Mobile-first:** los breakpoints se aplican con el mixin `desde($bp-tablet)` y `desde($bp-escritorio)`.

## Cómo compilar

Con [Dart Sass](https://sass-lang.com/install) instalado:

```bash
sass scss/main.scss css/style.css --no-source-map
```

O en modo watch mientras se trabaja:

```bash
sass --watch scss/main.scss:css/style.css
```

En VS Code también funciona la extensión **Live Sass Compiler** apuntando la salida a `css/style.css`.
