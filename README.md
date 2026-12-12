# Web de Tanda

Landing estática en inglés, castellano, catalán y francés. Es HTML y CSS sin compilación: lo que hay en esta carpeta es lo que se publica en <https://tandahabits.github.io/>.

```
index.html            Inglés (idioma principal)
es/ ca/ fr/           Castellano, catalán y francés
assets/css/           styles.css, compartida por los cuatro idiomas
assets/images/        Icono, favicon, portada para redes y capturas en inglés
assets/images/es/     Capturas en castellano (igual en ca/ y fr/)
privacy/              Política de privacidad: en.html, es.html, ca.html, fr.html
robots.txt            Permite buscadores y asistentes de IA
sitemap.xml           Las cuatro páginas, enlazadas entre sí con hreflang
.nojekyll             Hace que GitHub Pages sirva los archivos tal cual
google0370b1e64bb932b9.html  Verificación de Google Search Console: no borrar
```

## Publicar

1. Sube el **contenido** de esta carpeta (no la carpeta) a la raíz del repositorio `tandahabits/tandahabits.github.io`, rama `main`.
2. En GitHub, ve a Settings → Pages y elige «Deploy from a branch», `main`, `/ (root)`.
3. Da de alta la web en Google Search Console y en Bing Webmaster Tools, y envía `https://tandahabits.github.io/sitemap.xml`.

## Verla en el ordenador

Las rutas empiezan por `/`, así que no basta con abrir el archivo. Desde esta carpeta:

```bash
python3 -m http.server 8000
```

Luego abre <http://localhost:8000>.

## Cambiar una captura

Cada captura tiene dos tamaños en WebP: `nombre.webp` (900 px de ancho) y `nombre-600.webp` (600 px). Sustituye los dos con el mismo nombre, en la carpeta de su idioma.

| Archivo | Pantalla |
| --- | --- |
| `tanda-habit-tracker-ios-home` | Lista de hoy (portada y primera función) |
| `tanda-interactive-ios-widgets` | Widgets en la pantalla de inicio |
| `tanda-rest-days-schedule` | Días activos y de descanso |
| `tanda-weekday-weekend-reminders` | Recordatorios |
| `tanda-habit-statistics-ios` | Estadísticas |

Si la pantalla cambia, actualiza también el texto `alt` de la imagen en los cuatro `index.html`.

## Idiomas

El menú del globo y los enlaces del pie cambian de idioma a mano. Además, `index.html` (solo la inglesa) tiene un script corto que lleva a cada visitante a `/es/`, `/ca/` o `/fr/` si su dispositivo está en ese idioma. Si vienes de otra página de la web, no hace nada: así se puede elegir inglés. Sin JavaScript todo funciona igual, pero se entra en inglés.

## Política de privacidad

Los cuatro archivos de `privacy/` llevan el mismo texto legal que `PrivacyPolicySite/` del proyecto de la app, con el diseño de la web. Cuando cambie la política, cambia el texto y la fecha en los dos sitios. No copies los archivos encima, porque perderías el diseño.

## Cambiar textos

Las preguntas frecuentes aparecen dos veces en cada `index.html`: en la página y en el bloque `application/ld+json` del `<head>`. Cambia las dos a la vez, porque Google pide que coincidan. El correo de soporte está en el enlace «Soporte» del pie de todas las páginas y en el apartado de contacto de la política de privacidad. Después, actualiza la fecha `lastmod` en `sitemap.xml`.
