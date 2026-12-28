# Suite Soho

Sitio de reservas de **Suite Soho**, un departamento de alquiler temporario en Palermo, Buenos Aires. Está publicado en **[suitesoho.com](https://suitesoho.com)**.

[![Suite Soho](img/og-image.jpg)](https://suitesoho.com)

- **Una sola página, en castellano e inglés**, con galería, ubicación y reseñas.
- **Consulta de fechas por WhatsApp**, sin formularios ni servidor.
- **HTML, CSS y JavaScript sin frameworks ni compilación:** lo que está en `main` es lo que se publica.

## Estructura

```
index.html          Página completa (estilos dentro del mismo archivo)
img/                Fotos, logo, íconos e imagen para compartir
robots.txt
wrangler.jsonc      Configuración de Cloudflare
.assetsignore       Archivos que no se publican
```

## Publicación automática

El repositorio está conectado a **Cloudflare Workers** (Workers Builds), sin paso de compilación:

- **`main`:** cada cambio que se sube se publica solo en suitesoho.com.
- **Otras ramas:** cada una genera una vista previa con su propia URL, que es pública.

La configuración está en `wrangler.jsonc`; la línea `"previews": {}` es necesaria para las vistas previas. `.assetsignore` lista los archivos del repositorio que no se publican.

## Cómo hacer cambios

- **Textos:** editar `index.html`. Cada sección tiene su `id`: `inicio`, `depto`, `edificio`, `ubicacion`, `resenas`, `reservar`.
- **Precio:** buscar `USD 95` en `index.html` y cambiarlo en todos los lugares donde aparece (portada, reserva y metadatos).
- **Fotos:** reemplazar el archivo en `img/` manteniendo el nombre, o agregar uno nuevo y cambiar el `src` en `index.html`.
- **Colores de marca:** turquesa `#00535F` (fondos), turquesa hondo `#003A43` (pie y galería), agua `#D5F0F2` (fondo claro) y dorado `#F5B82E`, reservado para el botón principal.
- **Tipografías:** Sansita para títulos y Archivo para el texto, desde Google Fonts. Sin itálicas.

## Mantenimiento

- Textos en inglés: están en el objeto `T.en` del script al final de `index.html`. Cada texto traducible lleva un atributo `data-i18n` con su clave; si cambiás un texto en castellano, actualizá también su versión en inglés.
- Fotos de la galería en pantalla completa: lista `PHOTOS` del mismo script.
- Las cifras de reseñas (9,9 con 106 comentarios en Booking, 5,0 con 18 reseñas en Airbnb) y el precio (USD 95 la noche más impuestos, en Booking) son del 28/12/2026 y conviene actualizarlos cada tanto, también en `T.en`.
- El mapa usa el formato de inserción de Google Maps que no necesita clave. Si algún día deja de mostrarse, se puede reemplazar por el iframe que da Google Maps en **Compartir → Insertar un mapa**.

## Pendientes

- Reemplazar las fotos por los originales en alta resolución (las actuales salen de las publicaciones, de unos 1150 px).
- Reemplazar el logo por el archivo original (SVG o PNG sin fondo).
