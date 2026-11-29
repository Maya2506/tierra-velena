# Cambios de la versión 2.6.0 (galería «Vélez en imágenes»)

- La galería pasó del carrusel 3D a una **foto grande con cambio suave por desvanecimiento**, miniaturas debajo, flechas, contador, botón de pausa, teclado y deslizar con el dedo. Cambia sola cada 6 segundos y se detiene con el ratón encima, con el teclado o con el botón de pausa.
- Las fotos verticales u horizontales se ven completas (sin recorte) sobre un fondo difuminado de la misma foto.
- Por defecto muestra solo las 5 fotos reales del tema; se reemplazan desde **Galería de Vélez** en el panel (Añadir fotos > Guardar galería). El texto bajo la foto es la «Leyenda» de cada foto en Medios.
- Se quitaron las ilustraciones de relleno de la v2.5 (mezclarlas con fotos desordenaba la galería).
- Correcciones heredadas de v2.5: el carrusel ya no se detiene tras un toque en celular; aviso de crédito solo para administradores; sin carga duplicada de `galeria.js`; se quitaron `bocadillo.svg` y `flores-mural.svg` (sin uso).
- Pruebas: sintaxis PHP/JS sin errores; probado en navegador (escritorio y celular).

## 2.6.1 – visitantes que veían el sitio viejo (caché)
- El tema vacía solo la caché de los plugins más comunes (WP Super Cache, W3 Total Cache, WP Rocket, LiteSpeed, SiteGround, WP Fastest Cache, Autoptimize) al subir una versión nueva, al activarse y al guardar la galería.
- Las páginas públicas piden no guardarse en caché (`DONOTCACHEPAGE` y cabeceras `no-cache`).
- Botón «Vaciar caché del sitio» en *Galería de Vélez*.
- El pie de página muestra «Versión del sitio 2.6.1»: si un visitante no la ve, le llega una copia vieja.
