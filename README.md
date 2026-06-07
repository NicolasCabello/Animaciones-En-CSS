# Apple Store

Página web estática desarrollada como práctica de **CSS Grid**, **Flexbox**, **media queries** y **animaciones en CSS**. Simula una tienda de productos Apple con estética blanco y negro, galería interactiva y diseño responsivo para mobile y escritorio.

## Demo en vivo

**[Ver proyecto en GitHub Pages](https://nicolascabello.github.io/Animaciones-En-CSS/)**

## Características

- Layout general con `grid-template-areas` (sidebar, contenido principal y footer)
- Menú lateral con logo y enlaces a secciones (Inicio, Productos, Destacados y Contacto)
- Menú superior en dispositivos pequeños (`max-width: 768px`)
- Galería de productos con CSS Grid (3 columnas en escritorio, adaptable en tablet y mobile)
- Efecto visual en imágenes: blanco y negro por defecto, color original al pasar el cursor (`filter` + `transform`)
- Overlay deslizante con nombre y precio en cada producto
- Sección de destacados con animación de brillo y elevación al hover
- Hero con animación `@keyframes fadeInUp` al cargar la página
- Footer con información de contacto y enlaces a redes sociales (Flexbox + media queries)
- Breakpoints responsivos en `1024px`, `768px` y `480px`

## Tecnologías

- HTML5
- CSS3 (Grid + Flexbox + Media Queries + Transiciones y Animaciones)
- Imágenes locales en formato JPEG

## Estructura del proyecto

```
Animaciones-En-CSS/
├── index.html
├── css/
│   ├── styles.css
│   └── imgs/
│       ├── iphone.jpg
│       ├── macbook.jpg
│       ├── ipad.jpg
│       ├── apple-watch.jpg
│       ├── airpods.jpg
│       └── imac.jpg
└── README.md
```

## Cómo verlo en local

1. Clona el repositorio:
   ```bash
   git clone https://github.com/NicolasCabello/Animaciones-En-CSS.git
   ```
2. Abre `index.html` en tu navegador.

## Autor

[Nicolás Cabello](https://github.com/nicolascabello)
