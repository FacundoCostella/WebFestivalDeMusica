# TechnoFestivalMDZ - Techno & House Festival

Link de la página: https://technofestivalmdz.netlify.app/

Landing page estática para el **Techno & House Festival** de Godoy Cruz, Mendoza, Argentina. Evento programado para Octubre 2026 con dos escenarios (Techno y House) y más de 24 artistas internacionales.

---

## Características Principales

- Diseño 100% responsive (mobile-first)
- Video de fondo con overlay interactivo
- Galería de imágenes con modal
- Navegación fija (sticky header)
- Scroll suave entre secciones
- Efecto de enlace activo según sección visible
- Tarjetas de boletos con efecto hover
- Animaciones CSS personalizadas

---

## Estructura del Proyecto

```
deployFestivalMusica/
├── index.html                    # Archivo principal HTML
├── README.md                     # Este archivo
│
├── src/                          # Código fuente
│   ├── js/
│   │   └── app.js                # JavaScript vanilla
│   │
│   ├── scss/
│   │   ├── app.scss              # Entry point SCSS
│   │   │
│   │   ├── base/                 # Estilos base
│   │   │   ├── _index.scss       # Barrel export
│   │   │   ├── _normalize.scss   # Normalize.css v8.0.1
│   │   │   ├── _variables.scss   # Variables globales
│   │   │   ├── _mixins.scss      # Mixins reutilizables
│   │   │   └── _globales.scss    # Estilos globales
│   │   │
│   │   └── layout/               # Estilos por sección
│   │       ├── _index.scss       # Barrel export
│   │       ├── _header.scss
│   │       ├── _video.scss
│   │       ├── _festival.scss
│   │       ├── _lineup.scss
│   │       ├── _galeria.scss
│   │       ├── _boletos.scss
│   │       └── _footer.scss
│   │
│   └── img/
│       ├── imagen_dj.jpg         # Imagen del DJ principal
│       └── gallery/
│           └── full/             # 16 imágenes de galería (1.jpg - 16.jpg)
│
├── build/                        # Archivos compilados
│   ├── css/
│   │   └── app.css               # CSS compilado
│   └── js/
│       └── app.js                # JS compilado
│
├── video/                        # Videos del hero
│   ├── dj.mp4
│   ├── dj.ogv
│   └── dj.webm
│
└── .vscode/
    └── settings.json             # Configuración VS Code
```

---

## Tecnologías Utilizadas

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **HTML5** | - | Estructura semántica de la página |
| **JavaScript** | ES6+ | Vanilla JS sin frameworks |
| **SCSS/Sass** | - | Preprocesador de CSS con modularización |
| **Normalize.css** | 8.0.1 | Reset de estilos cross-browser |
| **Google Fonts** | - | Tipografía Montserrat |

### Características SCSS

- **Modularización**: Uso de `@use` y `@forward` para imports
- **Variables**: Colores, fuentes y breakpoints personalizados
- **Mixins**: Funciones reutilizables para grid, contenedor y media queries
- **Organización**: Separación en carpetas `base/` y `layout/`

---

## Secciones de la Página

### 1. Header
- Logo/nombre del festival
- Navegación principal (LineUp, Galería, Tickets)
- Comportamiento sticky al hacer scroll

### 2. Video Hero
- Video de fondo con reproducción automática
- Overlay con gradiente púrpura
- Título y fecha del evento

### 3. Sobre el Festival
- Imagen del DJ principal
- Descripción del evento
- Fecha destacada en color verde

### 4. LineUp
- **Viernes 23**: 12 artistas (6 Techno + 6 House)
- **Sábado 24**: 12 artistas (6 Techno + 6 House)
- Escenarios con colores diferenciados (amarillo/verde)

### 5. Galería
- 16 imágenes en grid responsive
- Modal interactivo al hacer clic
- Animaciones de entrada/salida

### 6. Boletos
- **Pase 1 Día**: $10.000 - Acceso básico + bebida + merchandising
- **Pase 2 Días**: $18.000 - Incluye acceso VIP
- Efecto hover con escala

### 7. Footer
- Copyright del evento
- Fondo rosa con texto blanco

---

## Funcionalidades JavaScript

### `navegacionFija()`
Agrega la clase `fixed` al header cuando el usuario hace scroll más allá de la sección "Sobre el Festival".

### `crearGaleria()`
Genera dinámicamente las 16 imágenes de la galería usando un bucle for y `document.createElement()`.

### `mostrarImagen(i)`
Crea un modal con la imagen seleccionada y un botón de cerrar. Agrega la clase `overflow-hidden` al body.

### `cerrarModal()`
Cierra el modal con una animación de fade-out antes de eliminarlo del DOM.

### `resaltarEnlace()`
Detecta la sección visible y agrega la clase `active` al enlace de navegación correspondiente.

### `scrollNav()`
Implementa scroll suave usando `scrollIntoView({behavior: 'smooth'})` al hacer clic en los enlaces de navegación.

---

## Variables SCSS

### Colores
```scss
$verde: #4CB8B3;      // Header, sección boletos
$rosa: #F53756;       // LineUp, footer
$amarillo: #fdda00;   // Escenario Techno
$morado: #752F97;     // Overlay video, botón precio
$negro: #000000;      // Texto principal
$blanco: #FFFFFF;     // Texto en fondos oscuros
```

### Breakpoints
```scss
$telefono: 480px;
$tablet: 768px;
$desktop: 1200px;
$desktopXL: 1400px;
```

### Tipografía
```scss
$fuente_principal: "Montserrat", sans-serif;
```

---

## Mixins Disponibles

```scss
// Media queries por dispositivo
@mixin telefono { @media (min-width: $telefono) { @content; } }
@mixin tablet { @media (min-width: $tablet) { @content; } }
@mixin desktop { @media (min-width: $desktop) { @content; } }
@mixin desktopXL { @media (min-width: $desktopXL) { @content; } }

// Layout
@mixin contenedor { width: 95%; max-width: 120rem; margin: 0 auto; }
@mixin grid($columnas: 1, $gap: 5rem) { display: grid; ... }

// Utilidades
@mixin resetear-lista { margin: 0; padding: 0; list-style: none; }
```

---

## Cómo Ejecutar

### Opción 1: Abrir directamente
Simplemente abre el archivo `index.html` en tu navegador.

### Opción 2: Acceder al Link sin ejecutar
Haz click en el siguiente link: https://technofestivalmdz.netlify.app/

### Opción 3: Compilar SCSS (opcional)
Si necesitas modificar estilos SCSS y recompilar:

```bash
# Instala Sass globalmente
npm install -g sass

# Compila y observa cambios
sass --watch src/scss/app.scss:build/css/app.css
```

---
## Consideraciones
---

Proyecto creado con fines educativos (Curso Udemy).

---

**Desarrollado con HTML5, JavaScript vanilla y SCSS**
