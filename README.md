# Señal.IA — Sitio web sobre Inteligencia Artificial

Sitio web informativo de tres páginas sobre Inteligencia Artificial, desarrollado con HTML5 y CSS3 puro (sin frameworks).

## 📁 Estructura del proyecto

```
ia-website/
├── index.html          # Página de Inicio
├── informacion.html    # Página de Información (concepto, historia, aplicaciones)
├── contacto.html        # Página de Contactos y Redes Sociales
├── estilos.css          # Hoja de estilos CSS3 (único archivo de estilos)
├── imagenes/             # Carpeta para todas las imágenes del sitio
└── README.md             # Este archivo
```

## 📄 Páginas y secciones

| Página | Archivo | Contenido |
|---|---|---|
| Inicio | `index.html` | Portada con presentación del sitio, animación de "señal neuronal" y resumen de las secciones. |
| Información | `informacion.html` | Qué es la IA, tipos de IA, línea de tiempo histórica y áreas de aplicación. |
| Contactos y Redes Sociales | `contacto.html` | Datos de contacto, formulario de mensaje y enlaces a redes sociales. |

## 🖼️ Carpeta `imagenes/`

Todas las imágenes del sitio deben colocarse dentro de la carpeta `imagenes/`. Las páginas ya están enlazadas a las siguientes rutas; solo falta agregar los archivos con esos nombres (o cambiar la ruta en el HTML si usas otros nombres):

- `imagenes/concepto-ia.jpg` → usada en `informacion.html`
- `imagenes/contacto.jpg` → usada en `contacto.html`

Si una imagen no existe todavía, el espacio simplemente se oculta (no rompe el diseño), así que puedes ir agregando las imágenes cuando las tengas listas.

## 🎨 Diseño

- **Tipografías:** Fraunces (títulos), Inter (texto) e IBM Plex Mono (etiquetas y detalles), cargadas desde Google Fonts.
- **Paleta:** tinta nocturna (`#12172B`), papel crudo (`#F6F1E7`) y ámbar de señal (`#E8A33D`) como color de acento.
- **Motivo visual:** una línea de "señal neuronal" animada en el encabezado de Inicio, que representa el paso de información en una red.
- El diseño es responsivo (se adapta a celulares y tablets) y respeta la preferencia de "reducir movimiento" del sistema operativo.

## ▶️ Cómo verlo

No requiere instalación ni servidor. Basta con abrir `index.html` en cualquier navegador web moderno (Chrome, Firefox, Edge).

## 🛠️ Tecnologías

- HTML5
- CSS3 (variables CSS, Grid y Flexbox, animaciones con `@keyframes`)
- Sin JavaScript ni dependencias externas de código (solo tipografías de Google Fonts)

## ✍️ Autor

Proyecto académico — Carlos.
