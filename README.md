<div align="center">

<img src="resources/images/icono.png" width="96" alt="Ícono del proyecto Cambio Climático">

# Cambio Climático

**Un sitio educativo para comprender qué es el cambio climático, por qué ocurre y cómo podemos actuar.**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=1c1c1c)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

[Sitio estático](#-inicio-rápido) · [Contenido](#-contenido) · [Características](#-características) · [Tecnologías](#-tecnologías) · [Contribuir](#-contribuir)

</div>

---

## Acerca del proyecto

**Cambio Climático** es una experiencia web educativa diseñada para explicar una temática científica compleja de forma clara y visual. El proyecto reúne información sobre las causas, consecuencias, acuerdos internacionales, metodología científica y acciones posibles para enfrentar el calentamiento global.

El contenido está dirigido a estudiantes, docentes y público general. Las principales organizaciones científicas y ambientales se reúnen en la página de [Referencias](frontend/html/referencias.html).

> El proyecto usa datos de contexto con fines didácticos. Las cifras pueden cambiar con cada actualización de las fuentes oficiales; para información vigente, consulta las organizaciones enlazadas en el sitio.

## Vista general

El sitio cuenta con una navegación accesible, diseño adaptable y una identidad visual basada en **franjas de calentamiento**: una representación ilustrativa de 1850 a 2024 que pasa de tonos azules a rojos para comunicar visualmente la tendencia al calentamiento.

Las franjas mostradas en la interfaz son una serie didáctica generada con JavaScript y no representan una serie de datos meteorológicos oficiales.

## Contenido

| Página | Archivo | Contenido principal |
|---|---|---|
| Inicio | [`index.html`](index.html) | Presentación general, datos clave, carrusel de impactos y llamadas a la acción |
| ¿Qué es? | [`frontend/html/quees.html`](frontend/html/quees.html) | Definición del cambio climático, gases de efecto invernadero y causas |
| ¿Qué se ha hecho? | [`frontend/html/discusion.html`](frontend/html/discusion.html) | Acuerdos internacionales, acciones colectivas y avances históricos |
| ¿Qué debemos hacer? | [`frontend/html/debemoshacer.html`](frontend/html/debemoshacer.html) | Medidas individuales y propuestas de acción colectiva |
| Consecuencias | [`frontend/html/resultados.html`](frontend/html/resultados.html) | Impactos ambientales, sociales y económicos |
| Metodología | [`frontend/html/metodologia.html`](frontend/html/metodologia.html) | Mediciones, modelos climáticos y lectura de evidencia científica |
| Referencias | [`frontend/html/referencias.html`](frontend/html/referencias.html) | Fuentes oficiales, organizaciones e instituciones de referencia |

## Características

- **Tema claro y oscuro** con transición animada y preferencia guardada en `localStorage`.
- **Diseño adaptable** para teléfonos, tabletas y computadores.
- **Navegación optimizada** con menú completo en dispositivos móviles.
- **Accesibilidad progresiva**: etiquetas ARIA, textos alternativos y contenido visible si JavaScript no está disponible.
- **Animaciones respetuosas** mediante `prefers-reduced-motion`.
- **Contadores y revelados al hacer scroll** con `IntersectionObserver`.
- **Carrusel de impactos** desarrollado con Bootstrap.
- **Preguntas frecuentes** con componentes tipo acordeón.
- **Progreso de lectura** indicado por una barra superior.
- **Títulos y transiciones** con efectos visuales entre páginas.
- **Sonido de interacción opcional**, activable o silencable desde la barra de navegación.
- **Recursos locales** para tipografías e imágenes; solo Bootstrap se carga desde CDN.

## Inicio rápido

No se requiere instalación ni proceso de compilación. Solo necesitas un navegador moderno.

### Abrir directamente

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Sergio-Bustos/Cambio-Climatico.git
   cd Cambio-Climatico
   ```

2. Abre [`index.html`](index.html) en tu navegador.

### Ejecutar con servidor local

Se recomienda usar un servidor local para cargar correctamente las rutas y los recursos.

```bash
python -m http.server 8000
```

Después visita:

```text
http://localhost:8000/
```

En VS Code también puedes usar la extensión **Live Server**.

## Tecnologías

| Tecnología | Uso en el proyecto |
|---|---|
| [HTML5](https://developer.mozilla.org/docs/Web/HTML) | Estructura semántica de las siete páginas |
| [CSS3](https://developer.mozilla.org/docs/Web/CSS) | Sistema visual, temas, animaciones y diseño adaptable |
| [JavaScript](https://developer.mozilla.org/docs/Web/JavaScript) | Tema, navegación, efectos, carrusel y sonido |
| [Bootstrap 5.3](https://getbootstrap.com/) | Componentes, cuadrícula responsive y controles interactivos |
| [Bootstrap Icons](https://icons.getbootstrap.com/) | Iconografía de la interfaz |
| `localStorage` | Persistencia del tema y el estado del sonido |
| `IntersectionObserver` | Activación de animaciones al entrar en el viewport |

Bootstrap y Bootstrap Icons se obtienen desde `jsDelivr`, por lo que se necesita conexión a internet la primera vez que se cargan. El resto de recursos visuales y tipográficos está incluido dentro del repositorio.

## Estructura del proyecto

```text
Cambio-Climatico/
├── index.html
├── README.md
├── frontend/
│   ├── html/
│   │   ├── quees.html
│   │   ├── discusion.html
│   │   ├── debemoshacer.html
│   │   ├── resultados.html
│   │   ├── metodologia.html
│   │   └── referencias.html
│   ├── css/
│   │   ├── styles.css
│   │   ├── estilos-1-base.css
│   │   ├── estilos-2-menu-botones.css
│   │   ├── estilos-3-hero-tarjetas.css
│   │   ├── estilos-4-carrusel-bloques.css
│   │   ├── estilos-5-footer-animaciones.css
│   │   └── estilos-6-herencia.css
│   └── js/
│       └── script.js
└── resources/
    ├── fonts/
    ├── images/
    └── sounds/
```

## Organización de los estilos

El archivo [`frontend/css/styles.css`](frontend/css/styles.css) importa seis módulos temáticos:

1. Base y variables.
2. Menú y botones.
3. Cabecera y tarjetas.
4. Carrusel y bloques de contenido.
5. Pie de página y animaciones.
6. Tipografía y reglas compartidas.

## Referencias científicas

El proyecto incluye enlaces a instituciones como:

- [IPCC](https://www.ipcc.ch/)
- [NASA Climate](https://climate.nasa.gov/)
- [NOAA Climate.gov](https://www.climate.gov/)
- [UNFCCC](https://unfccc.int/es)
- [Naciones Unidas — Cambio Climático](https://www.un.org/es/climatechange)
- [Met Office Hadley Centre](https://weather.metoffice.gov.uk/climate/met-office-hadley-centre/index)
- [World Weather Attribution](https://www.worldweatherattribution.org/)
- [Carbon Brief](https://www.carbonbrief.org/)

La lista completa y la clasificación por tema están disponibles en [`referencias.html`](frontend/html/referencias.html).

## Contribuir

Las contribuciones son bienvenidas. Puedes ayudar mediante correcciones de contenido, mejoras de accesibilidad, ajustes responsive, optimización de recursos o actualización de referencias.

1. Haz un fork del repositorio.
2. Crea una rama descriptiva:

   ```bash
   git switch -c mejora/nueva-seccion
   ```

3. Realiza los cambios y verifica el sitio en un servidor local.
4. Confirma los cambios con un mensaje claro.
5. Abre un Pull Request explicando qué modificaste y por qué.

Antes de incorporar un dato científico nuevo, enlaza preferentemente una fuente oficial o una publicación revisada por pares.

## Autor

Desarrollado por **[Sergio Bustos](https://github.com/Sergio-Bustos)** como recurso educativo de acceso libre.
