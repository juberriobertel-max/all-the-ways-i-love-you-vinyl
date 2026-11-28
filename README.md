# All the Ways I Love You

Colección personal de 35 canciones con tocadiscos animado, dos vistas y portadas obtenidas de iTunes.

## Estado de los datos
- 35 enlaces de búsqueda de YouTube (no son enlaces directos a videos verificados).
- `tracks.json` permite fijar `yt` a un ID o URL de video comprobado y `cover` a una URL de portada comprobada.
- Japanese Denim, Pink Matter y Don’t Be Dumb / Trip Baby tienen búsquedas alternativas por álbum; las imágenes oficiales no se han descargado ni comprobado.
- Sin IDs de video, el reproductor utiliza vistas previas de iTunes si existen. El enlace externo permite buscar la canción completa en YouTube. La disponibilidad de reproducción incrustada depende de YouTube y del titular.

## Publicación
1. Crea un repositorio nuevo `all-the-ways-i-love-you` en GitHub.
2. Sube `index.html`, `tracks.json`, `.nojekyll` y `README.md` a la raíz.
3. En Settings → Pages, selecciona Deploy from a branch, `main`, `/ (root)` y Save.

Para probar localmente: `python -m http.server 8000` y abre `http://localhost:8000`.

Puedes fijar los IDs en el editor de la página y exportar `tracks.json`. También puedes usar una playlist propia con `?list=ID`, en el mismo orden de las 35 canciones.

No se incluyen archivos de audio ni carátulas descargadas.