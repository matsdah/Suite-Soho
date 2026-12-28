# Suite Soho

Sitio de reservas de **Suite Soho**, un departamento de alquiler temporario en Palermo, Buenos Aires. Publicado en **[suitesoho.com](https://suitesoho.com)**.

[![Suite Soho](img/og-image.jpg)](https://suitesoho.com)

- **Una sola página, en castellano e inglés**, con galería, ubicación y reseñas.
- **Consulta de fechas por WhatsApp**, sin formularios ni servidor.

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
