# Guía práctica de CSS · Programación Web 1

Material de estudio de CSS del curso **Programación Web 1** de la Facultad de Ingenierías de la **Unidad Central del Valle del Cauca (UCEVA)**.

Aquí encontrarás los módulos que se trabajan en clase, con el CSS comentado para que puedas repasarlos a tu ritmo, y el taller que debes entregar.

## Contenido

```
CSS-Practica/
├── index.html                          Página de inicio de la guía
├── Modules/
│   ├── 01-selectores/
│   ├── 02-pseudo-clases/
│   ├── 03-cascada-especificidad/
│   ├── 04-colores-fondos/
│   ├── 05-tipografia/
│   ├── 06-modelo-de-caja/
│   ├── 07-display-position/
│   ├── 08-flexbox/
│   ├── 09-grid/
│   └── 10-responsive/
└── Tasks/
    └── taller.html                     Taller evaluable con su rúbrica
```

Cada carpeta de módulo tiene dos archivos:

- `index.html`: la página de ejemplo.
- `styles.css`: los estilos, con toda la explicación en comentarios.

## Módulos

| #   | Módulo                                                                           | Lo esencial                                                                     |
| --- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1   | [Selectores](Modules/01-selectores/index.html)                                   | Tipo, clase, id, agrupación, combinados y de atributo                           |
| 2   | [Pseudo-clases y pseudo-elementos](Modules/02-pseudo-clases/index.html)          | `:hover`, `:focus`, `:nth-child`, `::before`, `::after`                         |
| 3   | [Cascada, herencia y especificidad](Modules/03-cascada-especificidad/index.html) | Qué regla gana y por qué                                                        |
| 4   | [Colores, fondos y variables](Modules/04-colores-fondos/index.html)              | Hex, RGB, HSL, `rgba`, degradados, variables CSS                                |
| 5   | [Tipografía y texto](Modules/05-tipografia/index.html)                           | `font-family`, Google Fonts, tamaños en `rem`, interlineado                     |
| 6   | [Modelo de caja y medidas](Modules/06-modelo-de-caja/index.html)                 | `padding`, `border`, `margin`, `box-sizing`, `px`, `%`, `rem`                   |
| 7   | [Display y position](Modules/07-display-position/index.html)                     | `block`, `inline`, `none`, `relative`, `absolute`, `fixed`, `sticky`, `z-index` |
| 8   | [Flexbox](Modules/08-flexbox/index.html)                                         | `justify-content`, `align-items`, `gap`, `flex-wrap`, barra de navegación       |
| 9   | [CSS Grid](Modules/09-grid/index.html)                                           | Columnas con `fr`, `span`, galería adaptable, áreas                             |
| 10  | [Diseño responsive](Modules/10-responsive/index.html)                            | `viewport`, mobile first, media queries, imágenes fluidas                       |

Recorre los módulos en orden: cada uno se apoya en los anteriores.

## Cómo estudiar cada módulo

Abre la página del módulo en el navegador y su `styles.css` en VS Code. Los comentarios explican **por qué** se escribe cada regla, no solo qué escribir. El mejor ejercicio es cambiar un valor, guardar y observar qué pasa.

Al final de cada `styles.css` hay dos apartados:

- **⚠ Errores comunes:** lo que más falla al empezar.
- **🔎 Para profundizar:** recursos y temas para investigar por tu cuenta.

## Cómo usarlo

1. Clona el repositorio o descarga el ZIP.
2. Abre la carpeta `CSS-Practica` en [Visual Studio Code](https://code.visualstudio.com/).
3. Instala la extensión **Live Server**.
4. Abre el `index.html` de un módulo con clic derecho → _Open with Live Server_.
5. Pon VS Code y el navegador lado a lado: cada vez que guardes el CSS, el navegador se actualiza solo.
6. Usa las DevTools (F12) para ver qué reglas se aplican a cada elemento.

## Taller

En [`Tasks/taller.html`](Tasks/taller.html) está el taller **Sitio web de un emprendimiento**. Consiste en construir desde cero y diseñar, con una sola hoja de estilos externa, un sitio de 4 páginas para un emprendimiento real o inventado.

Allí encontrarás los requisitos por página, los estándares de ramas y commits, la publicación en GitHub Pages, la forma de entrega, la rúbrica de evaluación y un reto opcional.

## Requisitos de conexión

- El módulo 5 carga la fuente _Open Sans_ desde Google Fonts. Sin internet, la página usa la fuente de respaldo.
- `index.html` y el taller usan [Pico CSS](https://picocss.com/) desde un CDN solo para darles formato de lectura. Los módulos no lo usan: cada uno depende únicamente de su propio `styles.css`.

## Convenciones

- Nombres de archivos, carpetas y clases en minúsculas, sin espacios ni tildes.
- Código indentado con 4 espacios.
- Todas las páginas pasan el [validador de HTML](https://validator.w3.org/) y el [validador de CSS](https://jigsaw.w3.org/css-validator/) del W3C sin errores.

## Recursos

- [MDN Web Docs: CSS](https://developer.mozilla.org/es/docs/Web/CSS)
- [CSS Diner](https://flukeout.github.io/): juego de selectores
- [Flexbox Froggy](https://flexboxfroggy.com/#es) y [Grid Garden](https://cssgridgarden.com/#es)
- [Guía visual de Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) y [de Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [CSS Reference](https://cssreference.io/)
- [Validador de CSS del W3C](https://jigsaw.w3.org/css-validator/)

## Créditos

- Favicon: [logo oficial de CSS](https://github.com/CSS-Next/logo.css) creado por el CSS-Next Community Group, de dominio público (CC0 1.0).

## Autor

Jesus David Mejia Vergara · Docente de Programación Web 1 · Facultad de Ingenierías, UCEVA.
