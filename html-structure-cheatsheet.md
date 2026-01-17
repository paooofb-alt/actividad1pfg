# HTML Structure Cheat Sheet: Header to Hero

## 📋 Basic Document Structure

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Título de la Página</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <!-- Header -->
    <!-- Hero Section -->
  </body>
</html>
```

---

## 🏷️ Header Structure

### Basic Header

```html
<header>
  <nav>
    <!-- Navigation content -->
  </nav>
</header>
```

### Complete Header with Navigation

```html
<header class="header">
  <!-- Logo -->
  <div class="logo">
    <a href="/">
      <img src="img/logo.png" alt="Logo de la empresa" />
    </a>
  </div>

  <!-- Navigation -->
  <nav class="nav">
    <ul class="nav-list">
      <li class="nav-item"><a href="#home" class="nav-link">Inicio</a></li>
      <li class="nav-item"><a href="#about" class="nav-link">Nosotros</a></li>
      <li class="nav-item">
        <a href="#services" class="nav-link">Servicios</a>
      </li>
      <li class="nav-item"><a href="#contact" class="nav-link">Contacto</a></li>
    </ul>
  </nav>

  <!-- CTA Button (optional) -->
  <div class="header-cta">
    <a href="#contact" class="btn btn-primary">Contáctanos</a>
  </div>

  <!-- Mobile Menu Button (for responsive) -->
  <button class="menu-toggle" aria-label="Abrir menú">
    <span class="hamburger"></span>
  </button>
</header>
```

### Header Elements Breakdown

| Element    | Purpose                            | Example                         |
| ---------- | ---------------------------------- | ------------------------------- |
| `<header>` | Container semántico del encabezado | `<header class="header">`       |
| `<nav>`    | Contenedor de navegación           | `<nav class="nav">`             |
| `<ul>`     | Lista de enlaces                   | `<ul class="nav-list">`         |
| `<li>`     | Item de navegación                 | `<li class="nav-item">`         |
| `<a>`      | Enlace de navegación               | `<a href="#" class="nav-link">` |

---

## 🦸 Hero Section Structure

### Basic Hero

```html
<section class="hero">
  <h1>Título Principal</h1>
  <p>Subtítulo o descripción</p>
  <a href="#" class="btn">Call to Action</a>
</section>
```

### Complete Hero Section

```html
<section class="hero" id="home">
  <!-- Background Image (via CSS) or Video -->
  <div class="hero-background">
    <!-- Optional: Video background -->
    <video autoplay muted loop>
      <source src="video/hero-bg.mp4" type="video/mp4" />
    </video>
  </div>

  <!-- Overlay (for better text readability) -->
  <div class="hero-overlay"></div>

  <!-- Hero Content -->
  <div class="hero-content">
    <!-- Tagline (optional) -->
    <span class="hero-tagline">Bienvenido a nuestra empresa</span>

    <!-- Main Heading -->
    <h1 class="hero-title">
      Título Principal <br />
      <span class="highlight">Destacado</span>
    </h1>

    <!-- Description -->
    <p class="hero-description">
      Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod
      tempor incididunt ut labore et dolore magna aliqua.
    </p>

    <!-- CTA Buttons -->
    <div class="hero-buttons">
      <a href="#services" class="btn btn-primary">Ver Servicios</a>
      <a href="#contact" class="btn btn-secondary">Contactar</a>
    </div>
  </div>

  <!-- Scroll Indicator (optional) -->
  <div class="scroll-indicator">
    <a href="#next-section">
      <span class="scroll-arrow"></span>
    </a>
  </div>
</section>
```

### Hero Variations

#### Hero with Image Side-by-Side

```html
<section class="hero hero-split">
  <div class="hero-content">
    <h1>Título Principal</h1>
    <p>Descripción del hero</p>
    <a href="#" class="btn">CTA Button</a>
  </div>
  <div class="hero-image">
    <img src="img/hero-image.png" alt="Hero image" />
  </div>
</section>
```

#### Hero with Form

```html
<section class="hero hero-form">
  <div class="hero-content">
    <h1>Título Principal</h1>
    <p>Descripción del hero</p>
  </div>
  <div class="hero-form-container">
    <form action="#" method="POST">
      <input type="text" placeholder="Nombre" required />
      <input type="email" placeholder="Email" required />
      <button type="submit" class="btn">Enviar</button>
    </form>
  </div>
</section>
```

---

## 🎯 Complete Example: Header + Hero

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mi Sitio Web</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <!-- ========== HEADER ========== -->
    <header class="header">
      <div class="container">
        <!-- Logo -->
        <div class="logo">
          <a href="/">
            <img src="img/logo.png" alt="Logo" />
          </a>
        </div>

        <!-- Navigation -->
        <nav class="nav">
          <ul class="nav-list">
            <li><a href="#home">Inicio</a></li>
            <li><a href="#about">Nosotros</a></li>
            <li><a href="#services">Servicios</a></li>
            <li><a href="#contact">Contacto</a></li>
          </ul>
        </nav>

        <!-- CTA -->
        <a href="#contact" class="btn btn-primary">Contáctanos</a>
      </div>
    </header>

    <!-- ========== HERO ========== -->
    <section class="hero" id="home">
      <div class="container">
        <div class="hero-content">
          <span class="tagline">Bienvenido</span>
          <h1 class="hero-title">
            Creamos Experiencias
            <span class="highlight">Digitales</span>
          </h1>
          <p class="hero-description">
            Transformamos ideas en soluciones digitales que impulsan tu negocio
            al siguiente nivel.
          </p>
          <div class="hero-buttons">
            <a href="#services" class="btn btn-primary">Explorar</a>
            <a href="#contact" class="btn btn-outline">Contactar</a>
          </div>
        </div>
      </div>
    </section>

    <script src="script.js"></script>
  </body>
</html>
```

---

## 📝 Quick Reference

### Semantic Tags

| Tag         | Use                            |
| ----------- | ------------------------------ |
| `<header>`  | Encabezado de página o sección |
| `<nav>`     | Navegación principal           |
| `<section>` | Sección temática de contenido  |
| `<main>`    | Contenido principal único      |
| `<article>` | Contenido independiente        |
| `<aside>`   | Contenido relacionado/sidebar  |
| `<footer>`  | Pie de página                  |

### Common Classes Pattern

```
.header          → Contenedor del header
.header-logo     → Logo del header
.nav             → Navegación
.nav-list        → Lista de navegación
.nav-item        → Item de navegación
.nav-link        → Enlace de navegación

.hero            → Sección hero
.hero-content    → Contenido del hero
.hero-title      → Título principal
.hero-description → Descripción
.hero-buttons    → Contenedor de botones

.btn             → Botón base
.btn-primary     → Botón principal
.btn-secondary   → Botón secundario
.btn-outline     → Botón con borde
```

### Accessibility Tips

- Use `alt` attributes on all images
- Use `aria-label` for icon buttons
- Ensure proper heading hierarchy (h1 → h2 → h3)
- Use semantic HTML elements
- Ensure sufficient color contrast

---

## 🔗 Resources

- [MDN HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [HTML5 Semantic Elements](https://www.w3schools.com/html/html5_semantic_elements.asp)
- [Web Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
