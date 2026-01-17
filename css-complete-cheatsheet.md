# CSS Complete Cheat Sheet: De Principiante a Avanzado

## 📋 Tabla de Contenidos

1. [Inicialización y Reset](#-inicialización-y-reset)
2. [Selectores](#-selectores)
3. [Box Model](#-box-model)
4. [Posicionamiento](#-posicionamiento)
5. [Flexbox](#-flexbox)
6. [CSS Grid](#-css-grid)
7. [Tipografía](#-tipografía)
8. [Colores y Fondos](#-colores-y-fondos)
9. [Transiciones y Animaciones](#-transiciones-y-animaciones)
10. [Responsive Design](#-responsive-design)
11. [Variables CSS](#-variables-css-custom-properties)
12. [Pseudo-clases y Pseudo-elementos](#-pseudo-clases-y-pseudo-elementos)
13. [Mejores Prácticas](#-mejores-prácticas)
14. [Arquitectura CSS](#-arquitectura-css)

---

## 🚀 Inicialización y Reset

### CSS Reset Moderno (Recomendado)

```css
/* ===== CSS RESET MODERNO ===== */

/* Box sizing universal */
*,
*::before,
*::after {
  box-sizing: border-box;
}

/* Reset de márgenes y paddings */
* {
  margin: 0;
  padding: 0;
}

/* Configuración del documento */
html {
  font-size: 62.5%; /* 1rem = 10px para cálculos fáciles */
  scroll-behavior: smooth;
}

/* Body base */
body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    Oxygen, Ubuntu, sans-serif;
  font-size: 1.6rem; /* 16px */
  line-height: 1.6;
  min-height: 100vh;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Imágenes responsivas */
img,
picture,
video,
canvas,
svg {
  display: block;
  max-width: 100%;
  height: auto;
}

/* Herencia de fuentes en formularios */
input,
button,
textarea,
select {
  font: inherit;
}

/* Evitar overflow de texto */
p,
h1,
h2,
h3,
h4,
h5,
h6 {
  overflow-wrap: break-word;
}

/* Reset de listas */
ul,
ol {
  list-style: none;
}

/* Reset de enlaces */
a {
  text-decoration: none;
  color: inherit;
}

/* Root para stacking context */
#root,
#__next {
  isolation: isolate;
}
```

### Normalize.css vs Reset CSS

| Aspecto   | Reset CSS                 | Normalize.css                         |
| --------- | ------------------------- | ------------------------------------- |
| Enfoque   | Elimina TODOS los estilos | Normaliza estilos entre navegadores   |
| Resultado | Página en blanco total    | Estilos consistentes y útiles         |
| Uso       | Proyectos desde cero      | Mantener estilos útiles del navegador |

---

## 🎯 Selectores

### Selectores Básicos

```css
/* Selector de elemento */
p {
}

/* Selector de clase */
.clase {
}

/* Selector de ID */
#id {
}

/* Selector universal */
* {
}

/* Selector de atributo */
[type="text"] {
}
```

### Selectores Combinadores

```css
/* Descendiente (cualquier nivel) */
div p {
}

/* Hijo directo */
div > p {
}

/* Hermano adyacente (siguiente inmediato) */
h1 + p {
}

/* Hermanos generales (todos los siguientes) */
h1 ~ p {
}
```

### Selectores de Atributo

```css
/* Tiene el atributo */
[disabled] {
}

/* Valor exacto */
[type="submit"] {
}

/* Contiene la palabra */
[class~="btn"] {
}

/* Empieza con */
[href^="https"] {
}

/* Termina con */
[href$=".pdf"] {
}

/* Contiene */
[href*="google"] {
}
```

### Especificidad (De menor a mayor)

```
Elemento/Pseudo-elemento    → 0,0,0,1
Clase/Pseudo-clase/Atributo → 0,0,1,0
ID                          → 0,1,0,0
Inline styles               → 1,0,0,0
!important                  → Sobrescribe todo (evitar)
```

**Ejemplo de cálculo:**

```css
/* Especificidad: 0,0,1,1 */
div.container {
}

/* Especificidad: 0,1,1,1 */
#header nav.main {
}

/* Especificidad: 0,0,2,2 */
div.container p.text {
}
```

---

## 📦 Box Model

### Diagrama del Box Model

```
┌─────────────────────────────────────┐
│             MARGIN                  │
│   ┌─────────────────────────────┐   │
│   │         BORDER              │   │
│   │   ┌─────────────────────┐   │   │
│   │   │      PADDING        │   │   │
│   │   │   ┌─────────────┐   │   │   │
│   │   │   │   CONTENT   │   │   │   │
│   │   │   └─────────────┘   │   │   │
│   │   └─────────────────────┘   │   │
│   └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

### Propiedades del Box Model

```css
.box {
  /* Content */
  width: 300px;
  height: 200px;

  /* Padding (interno) */
  padding: 20px; /* Todos los lados */
  padding: 10px 20px; /* Vertical | Horizontal */
  padding: 10px 20px 15px; /* Top | Horizontal | Bottom */
  padding: 10px 20px 15px 25px; /* Top | Right | Bottom | Left */

  /* Border */
  border: 1px solid #000;
  border-width: 1px;
  border-style: solid; /* solid, dashed, dotted, double, none */
  border-color: #000;
  border-radius: 8px; /* Esquinas redondeadas */

  /* Margin (externo) */
  margin: 20px;
  margin: 0 auto; /* Centrar horizontalmente */

  /* Box Sizing */
  box-sizing: content-box; /* Default: width/height = solo content */
  box-sizing: border-box; /* width/height incluye padding + border */
}
```

### Box Sizing Explicado

```css
/* content-box (default) */
.content-box {
  width: 300px;
  padding: 20px;
  border: 5px solid;
  /* Ancho total = 300 + 40 + 10 = 350px */
}

/* border-box (recomendado) */
.border-box {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 5px solid;
  /* Ancho total = 300px (content se ajusta) */
}
```

---

## 📍 Posicionamiento

### Tipos de Position

```css
/* Static (default) - flujo normal */
.static {
  position: static;
}

/* Relative - relativo a su posición original */
.relative {
  position: relative;
  top: 10px;
  left: 20px;
  /* El espacio original se mantiene */
}

/* Absolute - relativo al ancestro posicionado más cercano */
.absolute {
  position: absolute;
  top: 0;
  right: 0;
  /* Sale del flujo normal */
}

/* Fixed - relativo al viewport */
.fixed {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  /* Se mantiene fijo al hacer scroll */
}

/* Sticky - híbrido entre relative y fixed */
.sticky {
  position: sticky;
  top: 0;
  /* Se comporta como relative hasta llegar al threshold */
}
```

### Z-Index y Stacking Context

```css
.elemento {
  position: relative; /* Necesario para z-index */
  z-index: 10; /* Mayor número = más arriba */
}

/* Crear nuevo stacking context */
.nuevo-contexto {
  position: relative;
  z-index: 1;
  /* O también: */
  isolation: isolate;
}
```

### Centrado con Position

```css
/* Centrado absoluto */
.centrado-absoluto {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

/* Centrado con inset */
.centrado-inset {
  position: absolute;
  inset: 0;
  margin: auto;
  width: fit-content;
  height: fit-content;
}
```

---

## 💪 Flexbox

### Container (Padre)

```css
.flex-container {
  display: flex;
  /* o display: inline-flex; */

  /* Dirección principal */
  flex-direction: row; /* default: horizontal */
  flex-direction: row-reverse;
  flex-direction: column; /* vertical */
  flex-direction: column-reverse;

  /* Wrap */
  flex-wrap: nowrap; /* default: una línea */
  flex-wrap: wrap; /* múltiples líneas */
  flex-wrap: wrap-reverse;

  /* Shorthand */
  flex-flow: row wrap;

  /* Alineación eje principal */
  justify-content: flex-start; /* default */
  justify-content: flex-end;
  justify-content: center;
  justify-content: space-between; /* espacio entre items */
  justify-content: space-around; /* espacio alrededor */
  justify-content: space-evenly; /* espacio igual */

  /* Alineación eje cruzado */
  align-items: stretch; /* default: estirar */
  align-items: flex-start;
  align-items: flex-end;
  align-items: center;
  align-items: baseline; /* alinear por texto */

  /* Alineación de múltiples líneas */
  align-content: flex-start;
  align-content: flex-end;
  align-content: center;
  align-content: space-between;
  align-content: space-around;
  align-content: stretch;

  /* Gap entre items */
  gap: 20px; /* row-gap y column-gap */
  row-gap: 20px;
  column-gap: 10px;
}
```

### Items (Hijos)

```css
.flex-item {
  /* Orden de aparición */
  order: 0; /* default */
  order: -1; /* primero */
  order: 1; /* después */

  /* Crecimiento */
  flex-grow: 0; /* default: no crecer */
  flex-grow: 1; /* crecer proporcionalmente */

  /* Encogimiento */
  flex-shrink: 1; /* default: puede encogerse */
  flex-shrink: 0; /* no encogerse */

  /* Tamaño base */
  flex-basis: auto; /* default */
  flex-basis: 200px;
  flex-basis: 25%;

  /* Shorthand */
  flex: 0 1 auto; /* grow shrink basis (default) */
  flex: 1; /* flex: 1 1 0% */
  flex: auto; /* flex: 1 1 auto */
  flex: none; /* flex: 0 0 auto */

  /* Alineación individual */
  align-self: auto;
  align-self: flex-start;
  align-self: flex-end;
  align-self: center;
  align-self: stretch;
}
```

### Patrones Comunes con Flexbox

```css
/* Centrado perfecto */
.centrado {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Navbar espaciada */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Cards iguales */
.cards-container {
  display: flex;
  gap: 20px;
}
.card {
  flex: 1; /* Todas iguales */
}

/* Footer al fondo */
.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}
.main-content {
  flex: 1; /* Ocupa espacio disponible */
}

/* Sidebar fija + contenido flexible */
.layout {
  display: flex;
}
.sidebar {
  flex: 0 0 250px; /* Ancho fijo */
}
.content {
  flex: 1; /* Resto del espacio */
}
```

---

## 🔲 CSS Grid

### Container (Grid)

```css
.grid-container {
  display: grid;
  /* o display: inline-grid; */

  /* Definir columnas */
  grid-template-columns: 200px 200px 200px;
  grid-template-columns: 1fr 1fr 1fr; /* Fracciones iguales */
  grid-template-columns: repeat(3, 1fr); /* Repetir */
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); /* Responsive */
  grid-template-columns: 200px 1fr 2fr; /* Mixto */

  /* Definir filas */
  grid-template-rows: 100px auto 100px;
  grid-template-rows: repeat(3, 1fr);

  /* Filas/columnas implícitas (automáticas) */
  grid-auto-rows: minmax(100px, auto);
  grid-auto-columns: 1fr;
  grid-auto-flow: row; /* default */
  grid-auto-flow: column;
  grid-auto-flow: dense; /* Rellenar huecos */

  /* Gap */
  gap: 20px;
  row-gap: 20px;
  column-gap: 10px;

  /* Alineación de items */
  justify-items: stretch; /* Horizontal */
  align-items: stretch; /* Vertical */
  place-items: center; /* Shorthand */

  /* Alineación del grid completo */
  justify-content: start; /* Horizontal */
  align-content: start; /* Vertical */
  place-content: center; /* Shorthand */
}
```

### Items (Grid Items)

```css
.grid-item {
  /* Posición por líneas */
  grid-column-start: 1;
  grid-column-end: 3;
  grid-row-start: 1;
  grid-row-end: 2;

  /* Shorthand */
  grid-column: 1 / 3; /* start / end */
  grid-row: 1 / 2;
  grid-area: 1 / 1 / 2 / 3; /* row-start / col-start / row-end / col-end */

  /* Span (ocupar celdas) */
  grid-column: span 2; /* Ocupar 2 columnas */
  grid-row: span 3; /* Ocupar 3 filas */

  /* Alineación individual */
  justify-self: start;
  align-self: center;
  place-self: center;
}
```

### Grid Template Areas

```css
.grid-container {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header header"
    "sidebar main aside"
    "footer footer footer";
  min-height: 100vh;
}

.header {
  grid-area: header;
}
.sidebar {
  grid-area: sidebar;
}
.main {
  grid-area: main;
}
.aside {
  grid-area: aside;
}
.footer {
  grid-area: footer;
}
```

### Patrones Comunes con Grid

```css
/* Grid responsivo automático */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

/* Layout Holy Grail */
.holy-grail {
  display: grid;
  grid-template:
    "header header header" auto
    "nav main aside" 1fr
    "footer footer footer" auto
    / 200px 1fr 200px;
  min-height: 100vh;
}

/* Galería de imágenes */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  grid-auto-rows: 200px;
  gap: 10px;
}
.gallery-item.featured {
  grid-column: span 2;
  grid-row: span 2;
}

/* Centrado con Grid */
.centrado-grid {
  display: grid;
  place-items: center;
}
```

---

## ✍️ Tipografía

### Propiedades de Fuente

```css
.texto {
  /* Familia de fuente */
  font-family: "Roboto", Arial, sans-serif;

  /* Tamaño */
  font-size: 16px;
  font-size: 1rem;
  font-size: 1.2em;
  font-size: clamp(1rem, 2.5vw, 2rem); /* Responsive */

  /* Peso */
  font-weight: normal; /* 400 */
  font-weight: bold; /* 700 */
  font-weight: 100 - 900;

  /* Estilo */
  font-style: normal;
  font-style: italic;
  font-style: oblique;

  /* Variante */
  font-variant: small-caps;

  /* Shorthand */
  font: italic small-caps bold 16px/1.5 Arial, sans-serif;
  /* style variant weight size/line-height family */
}
```

### Propiedades de Texto

```css
.texto {
  /* Alineación */
  text-align: left;
  text-align: center;
  text-align: right;
  text-align: justify;

  /* Decoración */
  text-decoration: none;
  text-decoration: underline;
  text-decoration: line-through;
  text-decoration: underline wavy red;

  /* Transformación */
  text-transform: none;
  text-transform: uppercase;
  text-transform: lowercase;
  text-transform: capitalize;

  /* Espaciado */
  letter-spacing: 2px; /* Entre letras */
  word-spacing: 5px; /* Entre palabras */
  line-height: 1.6; /* Altura de línea */

  /* Indentación */
  text-indent: 2em;

  /* Sombra */
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);

  /* Overflow */
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis; /* ... al final */

  /* Selección */
  user-select: none; /* No seleccionable */
}
```

### Sistema Tipográfico

```css
:root {
  /* Escala tipográfica */
  --font-size-xs: 0.75rem; /* 12px */
  --font-size-sm: 0.875rem; /* 14px */
  --font-size-base: 1rem; /* 16px */
  --font-size-lg: 1.125rem; /* 18px */
  --font-size-xl: 1.25rem; /* 20px */
  --font-size-2xl: 1.5rem; /* 24px */
  --font-size-3xl: 1.875rem; /* 30px */
  --font-size-4xl: 2.25rem; /* 36px */
  --font-size-5xl: 3rem; /* 48px */

  /* Pesos */
  --font-light: 300;
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;

  /* Line heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
}

/* Headings */
h1 {
  font-size: var(--font-size-5xl);
  font-weight: var(--font-bold);
}
h2 {
  font-size: var(--font-size-4xl);
  font-weight: var(--font-bold);
}
h3 {
  font-size: var(--font-size-3xl);
  font-weight: var(--font-semibold);
}
h4 {
  font-size: var(--font-size-2xl);
  font-weight: var(--font-semibold);
}
h5 {
  font-size: var(--font-size-xl);
  font-weight: var(--font-medium);
}
h6 {
  font-size: var(--font-size-lg);
  font-weight: var(--font-medium);
}
```

---

## 🎨 Colores y Fondos

### Formatos de Color

```css
.colores {
  /* Nombres */
  color: red;
  color: transparent;

  /* Hexadecimal */
  color: #ff0000;
  color: #f00; /* Shorthand */
  color: #ff000080; /* Con alpha */

  /* RGB / RGBA */
  color: rgb(255, 0, 0);
  color: rgba(255, 0, 0, 0.5);
  color: rgb(255 0 0 / 50%); /* Sintaxis moderna */

  /* HSL / HSLA */
  color: hsl(0, 100%, 50%); /* Hue, Saturation, Lightness */
  color: hsla(0, 100%, 50%, 0.5);
  color: hsl(0 100% 50% / 50%); /* Sintaxis moderna */

  /* Valores especiales */
  color: currentColor; /* Hereda color actual */
  color: inherit;
}
```

### Fondos

```css
.fondos {
  /* Color de fondo */
  background-color: #f0f0f0;

  /* Imagen de fondo */
  background-image: url("imagen.jpg");
  background-image: linear-gradient(to right, #ff0000, #0000ff);
  background-image: radial-gradient(circle, #ff0000, #0000ff);

  /* Repetición */
  background-repeat: repeat; /* default */
  background-repeat: no-repeat;
  background-repeat: repeat-x;
  background-repeat: repeat-y;

  /* Posición */
  background-position: center;
  background-position: top right;
  background-position: 50% 50%;
  background-position: 10px 20px;

  /* Tamaño */
  background-size: auto; /* default */
  background-size: cover; /* Cubrir todo */
  background-size: contain; /* Contener */
  background-size: 100px 200px;

  /* Attachment */
  background-attachment: scroll; /* default */
  background-attachment: fixed; /* Parallax */
  background-attachment: local;

  /* Origin y Clip */
  background-origin: padding-box; /* default */
  background-origin: border-box;
  background-origin: content-box;

  background-clip: border-box; /* default */
  background-clip: padding-box;
  background-clip: content-box;
  background-clip: text; /* Texto con fondo */

  /* Shorthand */
  background: #f0f0f0 url("img.jpg") no-repeat center/cover fixed;

  /* Múltiples fondos */
  background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)),
    url("imagen.jpg") center/cover no-repeat;
}
```

### Gradientes

```css
.gradientes {
  /* Linear */
  background: linear-gradient(#ff0000, #0000ff);
  background: linear-gradient(to right, #ff0000, #0000ff);
  background: linear-gradient(45deg, #ff0000, #0000ff);
  background: linear-gradient(to right, #ff0000 0%, #00ff00 50%, #0000ff 100%);

  /* Radial */
  background: radial-gradient(#ff0000, #0000ff);
  background: radial-gradient(circle, #ff0000, #0000ff);
  background: radial-gradient(ellipse at top left, #ff0000, #0000ff);

  /* Conic */
  background: conic-gradient(#ff0000, #00ff00, #0000ff, #ff0000);
  background: conic-gradient(from 45deg, #ff0000, #0000ff);

  /* Repeating */
  background: repeating-linear-gradient(
    45deg,
    #ff0000 0px,
    #ff0000 10px,
    #0000ff 10px,
    #0000ff 20px
  );
}
```

---

## ✨ Transiciones y Animaciones

### Transiciones

```css
.transicion {
  /* Propiedades individuales */
  transition-property: all;
  transition-property: transform, opacity;
  transition-duration: 0.3s;
  transition-timing-function: ease;
  transition-delay: 0s;

  /* Shorthand */
  transition: all 0.3s ease;
  transition: transform 0.3s ease, opacity 0.2s ease 0.1s;

  /* Timing functions */
  transition-timing-function: ease; /* default */
  transition-timing-function: ease-in;
  transition-timing-function: ease-out;
  transition-timing-function: ease-in-out;
  transition-timing-function: linear;
  transition-timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

/* Ejemplo de uso */
.boton {
  background: blue;
  transform: scale(1);
  transition: all 0.3s ease;
}
.boton:hover {
  background: darkblue;
  transform: scale(1.05);
}
```

### Transform

```css
.transform {
  /* Translate (mover) */
  transform: translateX(100px);
  transform: translateY(50px);
  transform: translate(100px, 50px);
  transform: translate3d(100px, 50px, 20px);

  /* Scale (escalar) */
  transform: scaleX(1.5);
  transform: scaleY(0.5);
  transform: scale(1.5);
  transform: scale(1.5, 0.5);

  /* Rotate (rotar) */
  transform: rotate(45deg);
  transform: rotateX(45deg);
  transform: rotateY(45deg);
  transform: rotateZ(45deg);
  transform: rotate3d(1, 1, 1, 45deg);

  /* Skew (inclinar) */
  transform: skewX(20deg);
  transform: skewY(20deg);
  transform: skew(20deg, 10deg);

  /* Múltiples transformaciones */
  transform: translateX(100px) rotate(45deg) scale(1.2);

  /* Origin */
  transform-origin: center; /* default */
  transform-origin: top left;
  transform-origin: 50% 50%;
}
```

### Animaciones

```css
/* Definir keyframes */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
  100% {
    transform: scale(1);
  }
}

@keyframes slideIn {
  0% {
    opacity: 0;
    transform: translateX(-100%);
  }
  100% {
    opacity: 1;
    transform: translateX(0);
  }
}

/* Aplicar animación */
.animado {
  /* Propiedades individuales */
  animation-name: fadeIn;
  animation-duration: 1s;
  animation-timing-function: ease;
  animation-delay: 0s;
  animation-iteration-count: 1; /* infinite */
  animation-direction: normal; /* reverse, alternate */
  animation-fill-mode: forwards; /* backwards, both */
  animation-play-state: running; /* paused */

  /* Shorthand */
  animation: fadeIn 1s ease 0s 1 normal forwards;

  /* Múltiples animaciones */
  animation: fadeIn 1s ease, pulse 2s ease-in-out infinite;
}
```

### Animaciones Útiles

```css
/* Fade In */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* Slide Up */
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Bounce */
@keyframes bounce {
  0%,
  20%,
  50%,
  80%,
  100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-30px);
  }
  60% {
    transform: translateY(-15px);
  }
}

/* Shake */
@keyframes shake {
  0%,
  100% {
    transform: translateX(0);
  }
  10%,
  30%,
  50%,
  70%,
  90% {
    transform: translateX(-10px);
  }
  20%,
  40%,
  60%,
  80% {
    transform: translateX(10px);
  }
}

/* Spin */
@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

/* Pulse */
@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}
```

---

## 📱 Responsive Design

### Media Queries

```css
/* Breakpoints comunes */
/* Mobile First (recomendado) */
/* Base: Mobile (< 576px) */

/* Small devices (landscape phones, 576px and up) */
@media (min-width: 576px) {
}

/* Medium devices (tablets, 768px and up) */
@media (min-width: 768px) {
}

/* Large devices (desktops, 992px and up) */
@media (min-width: 992px) {
}

/* Extra large devices (large desktops, 1200px and up) */
@media (min-width: 1200px) {
}

/* Extra extra large devices (1400px and up) */
@media (min-width: 1400px) {
}

/* Desktop First */
@media (max-width: 1199px) {
}
@media (max-width: 991px) {
}
@media (max-width: 767px) {
}
@media (max-width: 575px) {
}
```

### Tipos de Media Queries

```css
/* Por ancho */
@media (min-width: 768px) {
}
@media (max-width: 767px) {
}
@media (min-width: 768px) and (max-width: 991px) {
}

/* Por orientación */
@media (orientation: portrait) {
}
@media (orientation: landscape) {
}

/* Por tipo de dispositivo */
@media screen {
}
@media print {
}

/* Por características */
@media (hover: hover) {
} /* Dispositivos con hover */
@media (hover: none) {
} /* Touch devices */
@media (prefers-color-scheme: dark) {
} /* Dark mode */
@media (prefers-reduced-motion: reduce) {
} /* Reducir animaciones */

/* Combinaciones */
@media screen and (min-width: 768px) and (orientation: landscape) {
}
```

### Unidades Responsivas

```css
.responsive {
  /* Viewport units */
  width: 100vw; /* 100% viewport width */
  height: 100vh; /* 100% viewport height */
  font-size: 5vmin; /* 5% del lado menor */
  padding: 2vmax; /* 2% del lado mayor */

  /* Porcentajes */
  width: 50%;
  max-width: 1200px;

  /* Clamp (responsive sin media queries) */
  font-size: clamp(1rem, 2.5vw, 2rem); /* min, preferred, max */
  width: clamp(300px, 50%, 600px);

  /* Min/Max */
  width: min(100%, 600px);
  width: max(300px, 50%);

  /* Calc */
  width: calc(100% - 40px);
  padding: calc(1rem + 2vw);
}
```

### Container Queries (Moderno)

```css
/* Definir container */
.card-container {
  container-type: inline-size;
  container-name: card;
}

/* Query basada en el container */
@container card (min-width: 400px) {
  .card {
    display: flex;
    flex-direction: row;
  }
}

@container card (max-width: 399px) {
  .card {
    display: block;
  }
}
```

### Ejemplo Responsive Completo

```css
/* Mobile First */
.container {
  width: 100%;
  padding: 0 15px;
  margin: 0 auto;
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

.nav {
  display: none;
}

.menu-toggle {
  display: block;
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    max-width: 720px;
  }

  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop */
@media (min-width: 992px) {
  .container {
    max-width: 960px;
  }

  .grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .nav {
    display: flex;
  }

  .menu-toggle {
    display: none;
  }
}

/* Large Desktop */
@media (min-width: 1200px) {
  .container {
    max-width: 1140px;
  }

  .grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

---

## 🔧 Variables CSS (Custom Properties)

### Definición y Uso

```css
/* Definir variables (scope global) */
:root {
  /* Colores */
  --color-primary: #007bff;
  --color-secondary: #6c757d;
  --color-success: #28a745;
  --color-danger: #dc3545;
  --color-warning: #ffc107;
  --color-info: #17a2b8;

  --color-text: #333333;
  --color-text-light: #666666;
  --color-background: #ffffff;
  --color-border: #e0e0e0;

  /* Espaciado */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;
  --spacing-2xl: 3rem;

  /* Tipografía */
  --font-family-base: "Inter", system-ui, sans-serif;
  --font-family-heading: "Poppins", sans-serif;
  --font-size-base: 1rem;
  --line-height-base: 1.6;

  /* Bordes */
  --border-radius-sm: 4px;
  --border-radius-md: 8px;
  --border-radius-lg: 16px;
  --border-radius-full: 9999px;

  /* Sombras */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
  --shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);

  /* Transiciones */
  --transition-fast: 150ms ease;
  --transition-base: 300ms ease;
  --transition-slow: 500ms ease;

  /* Z-index */
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-fixed: 300;
  --z-modal-backdrop: 400;
  --z-modal: 500;
  --z-tooltip: 600;
}

/* Usar variables */
.button {
  background-color: var(--color-primary);
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--border-radius-md);
  transition: all var(--transition-base);
  box-shadow: var(--shadow-sm);
}

.button:hover {
  box-shadow: var(--shadow-md);
}
```

### Variables con Fallback

```css
.elemento {
  /* Si --color-custom no existe, usa blue */
  color: var(--color-custom, blue);

  /* Fallback encadenado */
  color: var(--color-custom, var(--color-primary, blue));
}
```

### Variables Locales (Scope)

```css
/* Variables globales */
:root {
  --button-bg: blue;
  --button-color: white;
}

/* Variables locales (sobrescriben) */
.button-danger {
  --button-bg: red;
}

.button-success {
  --button-bg: green;
}

/* Uso */
.button {
  background: var(--button-bg);
  color: var(--button-color);
}
```

### Dark Mode con Variables

```css
:root {
  /* Light mode (default) */
  --color-bg: #ffffff;
  --color-text: #333333;
  --color-primary: #007bff;
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #1a1a1a;
    --color-text: #f0f0f0;
    --color-primary: #4dabf7;
  }
}

/* O con clase toggle */
.dark-mode {
  --color-bg: #1a1a1a;
  --color-text: #f0f0f0;
  --color-primary: #4dabf7;
}

/* Uso */
body {
  background-color: var(--color-bg);
  color: var(--color-text);
}
```

---

## 🎭 Pseudo-clases y Pseudo-elementos

### Pseudo-clases de Estado

```css
/* Interacción */
a:link {
} /* Link no visitado */
a:visited {
} /* Link visitado */
a:hover {
} /* Mouse encima */
a:active {
} /* Click activo */
a:focus {
} /* Enfocado (teclado) */
a:focus-visible {
} /* Enfocado visible */
a:focus-within {
} /* Hijo enfocado */

/* Formularios */
input:enabled {
}
input:disabled {
}
input:checked {
}
input:indeterminate {
}
input:valid {
}
input:invalid {
}
input:required {
}
input:optional {
}
input:read-only {
}
input:read-write {
}
input:placeholder-shown {
}
input:in-range {
}
input:out-of-range {
}

/* Target */
:target {
} /* Elemento con ID en URL */
```

### Pseudo-clases Estructurales

```css
/* Posición */
:first-child {
}
:last-child {
}
:only-child {
}
:nth-child(n) {
}
:nth-child(2n) {
} /* Pares */
:nth-child(2n + 1) {
} /* Impares */
:nth-child(odd) {
}
:nth-child(even) {
}
:nth-last-child(n) {
}

/* Por tipo */
:first-of-type {
}
:last-of-type {
}
:only-of-type {
}
:nth-of-type(n) {
}
:nth-last-of-type(n) {
}

/* Vacío */
:empty {
}

/* Negación */
:not(.clase) {
}
:not(:first-child) {
}

/* Otros */
:root {
} /* Elemento raíz (html) */
:is(h1, h2, h3) {
} /* Matches any */
:where(h1, h2, h3) {
} /* Como :is pero sin especificidad */
:has(.child) {
} /* Parent selector (moderno) */
```

### Pseudo-elementos

```css
/* Contenido generado */
.elemento::before {
  content: ""; /* Requerido */
  display: block;
}

.elemento::after {
  content: "texto";
  content: attr(data-label); /* Valor de atributo */
  content: url("icon.svg");
  content: counter(item);
}

/* Primera letra/línea */
p::first-letter {
  font-size: 2em;
  float: left;
}

p::first-line {
  font-weight: bold;
}

/* Selección */
::selection {
  background: #007bff;
  color: white;
}

/* Placeholder */
input::placeholder {
  color: #999;
  font-style: italic;
}

/* Scrollbar (webkit) */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f1f1f1;
}
::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb:hover {
  background: #555;
}

/* Marker (listas) */
li::marker {
  color: red;
  font-size: 1.2em;
}
```

### Ejemplos Prácticos

```css
/* Tooltip con pseudo-elemento */
.tooltip {
  position: relative;
}
.tooltip::after {
  content: attr(data-tooltip);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  padding: 5px 10px;
  background: #333;
  color: white;
  border-radius: 4px;
  font-size: 12px;
  white-space: nowrap;
  opacity: 0;
  visibility: hidden;
  transition: all 0.3s;
}
.tooltip:hover::after {
  opacity: 1;
  visibility: visible;
}

/* Línea decorativa */
.titulo::after {
  content: "";
  display: block;
  width: 50px;
  height: 3px;
  background: var(--color-primary);
  margin-top: 10px;
}

/* Checkbox custom */
.checkbox-custom {
  display: none;
}
.checkbox-custom + label::before {
  content: "";
  display: inline-block;
  width: 20px;
  height: 20px;
  border: 2px solid #ccc;
  border-radius: 4px;
  margin-right: 10px;
  vertical-align: middle;
}
.checkbox-custom:checked + label::before {
  background: var(--color-primary);
  border-color: var(--color-primary);
}
.checkbox-custom:checked + label::after {
  content: "✓";
  position: absolute;
  color: white;
}
```

---

## ✅ Mejores Prácticas

### Organización del CSS

```css
/* 1. Variables y configuración */
:root {
  --color-primary: #007bff;
}

/* 2. Reset/Normalize */
*,
*::before,
*::after {
  box-sizing: border-box;
}

/* 3. Elementos base (sin clases) */
body {
}
h1,
h2,
h3 {
}
a {
}
img {
}

/* 4. Layout */
.container {
}
.grid {
}
.flex {
}

/* 5. Componentes */
.button {
}
.card {
}
.navbar {
}

/* 6. Utilidades */
.text-center {
}
.mt-1 {
}
.hidden {
}

/* 7. Media queries al final o junto a cada componente */
@media (min-width: 768px) {
}
```

### Nomenclatura BEM

```css
/* Block */
.card {
}

/* Element (parte del block) */
.card__header {
}
.card__body {
}
.card__footer {
}
.card__title {
}
.card__image {
}

/* Modifier (variación) */
.card--featured {
}
.card--horizontal {
}
.card__title--large {
}

/* Ejemplo completo */
.button {
}
.button--primary {
}
.button--secondary {
}
.button--large {
}
.button--small {
}
.button__icon {
}
.button__text {
}
```

### Performance

```css
/* ✅ Bueno: Selectores simples */
.button {
}
.nav-link {
}

/* ❌ Evitar: Selectores muy específicos */
div.container > ul.nav > li.nav-item > a.nav-link {
}

/* ✅ Bueno: Propiedades que no causan reflow */
transform: translateX(100px);
opacity: 0.5;

/* ❌ Evitar en animaciones: Propiedades que causan reflow */
width: 100px;
height: 100px;
margin: 10px;
padding: 10px;

/* ✅ Usar will-change con moderación */
.animado {
  will-change: transform, opacity;
}

/* ✅ Usar contain para aislar */
.componente {
  contain: layout style paint;
}
```

### Accesibilidad

```css
/* Focus visible */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* No remover outline sin alternativa */
/* ❌ Malo */
*:focus {
  outline: none;
}

/* ✅ Bueno */
*:focus:not(:focus-visible) {
  outline: none;
}

/* Respetar preferencias del usuario */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Contraste suficiente */
.texto {
  /* Ratio mínimo 4.5:1 para texto normal */
  /* Ratio mínimo 3:1 para texto grande */
  color: #333;
  background: #fff;
}

/* Tamaño de touch target */
.boton-touch {
  min-width: 44px;
  min-height: 44px;
}
```

---

## 🏗️ Arquitectura CSS

### ITCSS (Inverted Triangle CSS)

```
1. Settings    → Variables, configuración
2. Tools       → Mixins, funciones (si usas preprocesador)
3. Generic     → Reset, normalize
4. Elements    → Estilos de elementos HTML
5. Objects     → Patrones de diseño (OOCSS)
6. Components  → Componentes UI específicos
7. Utilities   → Clases de utilidad (!important)
```

### Estructura de Archivos

```
styles/
├── base/
│   ├── _reset.css
│   ├── _typography.css
│   └── _variables.css
├── components/
│   ├── _buttons.css
│   ├── _cards.css
│   ├── _forms.css
│   └── _navbar.css
├── layout/
│   ├── _grid.css
│   ├── _header.css
│   └── _footer.css
├── pages/
│   ├── _home.css
│   └── _about.css
├── utilities/
│   ├── _spacing.css
│   └── _display.css
└── main.css
```

### main.css (Imports)

```css
/* Settings */
@import "base/variables";

/* Generic */
@import "base/reset";

/* Elements */
@import "base/typography";

/* Layout */
@import "layout/grid";
@import "layout/header";
@import "layout/footer";

/* Components */
@import "components/buttons";
@import "components/cards";
@import "components/forms";
@import "components/navbar";

/* Pages */
@import "pages/home";
@import "pages/about";

/* Utilities */
@import "utilities/spacing";
@import "utilities/display";
```

### Clases de Utilidad Comunes

```css
/* Display */
.d-none {
  display: none;
}
.d-block {
  display: block;
}
.d-flex {
  display: flex;
}
.d-grid {
  display: grid;
}

/* Flexbox */
.flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}
.flex-between {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Text */
.text-center {
  text-align: center;
}
.text-left {
  text-align: left;
}
.text-right {
  text-align: right;
}

/* Spacing (margin) */
.m-0 {
  margin: 0;
}
.m-1 {
  margin: 0.25rem;
}
.m-2 {
  margin: 0.5rem;
}
.m-3 {
  margin: 1rem;
}
.m-4 {
  margin: 1.5rem;
}
.m-5 {
  margin: 2rem;
}

.mt-1 {
  margin-top: 0.25rem;
}
.mb-1 {
  margin-bottom: 0.25rem;
}
.ml-1 {
  margin-left: 0.25rem;
}
.mr-1 {
  margin-right: 0.25rem;
}
.mx-1 {
  margin-left: 0.25rem;
  margin-right: 0.25rem;
}
.my-1 {
  margin-top: 0.25rem;
  margin-bottom: 0.25rem;
}

/* Spacing (padding) */
.p-0 {
  padding: 0;
}
.p-1 {
  padding: 0.25rem;
}
.p-2 {
  padding: 0.5rem;
}
.p-3 {
  padding: 1rem;
}
.p-4 {
  padding: 1.5rem;
}
.p-5 {
  padding: 2rem;
}

/* Width */
.w-25 {
  width: 25%;
}
.w-50 {
  width: 50%;
}
.w-75 {
  width: 75%;
}
.w-100 {
  width: 100%;
}
.w-auto {
  width: auto;
}

/* Visibility */
.visible {
  visibility: visible;
}
.invisible {
  visibility: hidden;
}

/* Overflow */
.overflow-hidden {
  overflow: hidden;
}
.overflow-auto {
  overflow: auto;
}
.overflow-scroll {
  overflow: scroll;
}
```

---

## 📚 Quick Reference Cards

### Flexbox Quick Reference

```
Container:
┌─────────────────────────────────────────────┐
│ display: flex                               │
│ flex-direction: row | column                │
│ justify-content: flex-start | center | ...  │
│ align-items: stretch | center | ...         │
│ flex-wrap: nowrap | wrap                    │
│ gap: 20px                                   │
└─────────────────────────────────────────────┘

Items:
┌─────────────────────────────────────────────┐
│ flex: grow shrink basis                     │
│ flex: 1          → flex: 1 1 0%             │
│ align-self: auto | flex-start | center      │
│ order: 0                                    │
└─────────────────────────────────────────────┘
```

### Grid Quick Reference

```
Container:
┌─────────────────────────────────────────────┐
│ display: grid                               │
│ grid-template-columns: 1fr 1fr 1fr          │
│ grid-template-rows: auto                    │
│ gap: 20px                                   │
│ place-items: center                         │
└─────────────────────────────────────────────┘

Items:
┌─────────────────────────────────────────────┐
│ grid-column: 1 / 3                          │
│ grid-row: span 2                            │
│ grid-area: header                           │
│ place-self: center                          │
└─────────────────────────────────────────────┘
```

### Box Model Quick Reference

```
┌─────────────────────────────────────────────┐
│ box-sizing: border-box (recomendado)        │
│                                             │
│ width / height                              │
│ padding: top right bottom left              │
│ border: width style color                   │
│ margin: top right bottom left               │
│ margin: 0 auto (centrar)                    │
└─────────────────────────────────────────────┘
```

---

## 🔗 Recursos Adicionales

- [MDN CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [CSS Tricks](https://css-tricks.com/)
- [Can I Use](https://caniuse.com/) - Compatibilidad de navegadores
- [Flexbox Froggy](https://flexboxfroggy.com/) - Juego para aprender Flexbox
- [Grid Garden](https://cssgridgarden.com/) - Juego para aprender Grid
- [CSS Gradient Generator](https://cssgradient.io/)
- [Cubic Bezier Generator](https://cubic-bezier.com/)
- [Google Fonts](https://fonts.google.com/)
