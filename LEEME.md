# Sitio web del Dr. César Sánchez

Sitio estático de cinco páginas, listo para publicar en GitHub Pages.

## Qué hay en esta carpeta

- `index.html`, `sobre-el-doctor.html`, `especialidades.html`, `pacientes.html` y `contacto.html` son las páginas.
- `logo-dr-cesar-sanchez.png`, `favicon.png` y `apple-touch-icon.png` son el logo y los íconos de la pestaña.
- `dr-cesar-sanchez.jpg` es la foto de la página Sobre el doctor.
- `videos/` tiene los videos de la página de inicio y sus imágenes de portada.

## Antes de subir: los dos videos que faltan

En `videos/` faltan `dr-cesar-video-2.mp4` (VenaSeal) y `dr-cesar-video-4.mp4` (Medtronic). Están en la carpeta Descargas del computador con esos mismos nombres. Cópialos a `videos/` sin cambiarles el nombre.

## Publicar en GitHub Pages

1. En github.com, crea un repositorio nuevo y público, por ejemplo `drcesarsanchez`.
2. En el repositorio, entra a Add file > Upload files.
3. Arrastra todo lo que hay dentro de esta carpeta, incluida la carpeta `videos`. No arrastres la carpeta que lo contiene, porque `index.html` tiene que quedar en la raíz del repositorio.
4. Escribe un mensaje corto, por ejemplo "Primera versión del sitio", y pulsa Commit changes.
5. Entra a Settings > Pages. En Source elige Deploy from a branch, luego la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera uno o dos minutos y recarga esa página. Ahí aparece la dirección del sitio, algo como `https://tu-usuario.github.io/drcesarsanchez/`.

GitHub acepta archivos de hasta 25 MB por la web. El video más pesado pesa unos 20 MB, así que entra.

## Para cambiar algo después

Abre el archivo en GitHub, pulsa el lápiz, haz el cambio y pulsa Commit changes. El sitio se actualiza solo en uno o dos minutos.

## Dominio propio

Si después compran un dominio (por ejemplo `drcesarsanchez.com`), se configura en Settings > Pages > Custom domain y en los DNS del proveedor del dominio.
