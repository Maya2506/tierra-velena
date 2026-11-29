# Cambios de las versiones 2.6.0 y 2.6.1

## 2.6.0 – Galería «Vélez en imágenes»

- La galería pasó del carrusel 3D a una **foto grande con cambio por desvanecimiento**, con miniaturas inferiores, flechas, contador, botón de pausa, control por teclado y deslizamiento táctil. Avanza automáticamente cada 6 segundos y se detiene con el ratón encima, con el teclado o con el botón de pausa.
- Las fotografías verticales y horizontales se muestran completas (sin recorte) sobre un fondo difuminado de la misma imagen.
- Por defecto se muestran solo las 5 fotografías reales incluidas en el tema. Se reemplazan desde **Galería de Vélez** en el panel (Añadir fotos > Guardar galería). El texto bajo la foto es la «Leyenda» de cada imagen en Medios.
- Se eliminaron las ilustraciones de relleno de la v2.5, porque mezclarlas con fotografías desordenaba la galería.
- Correcciones heredadas de la v2.5: el carrusel ya no se detiene tras un toque en celular; el aviso de crédito solo lo ven los administradores; se evita la carga duplicada de `galeria.js`; se eliminaron `bocadillo.svg` y `flores-mural.svg` de `assets/img/` (sin uso).
- Pruebas: sintaxis PHP y JS sin errores; verificado en navegador (escritorio y celular).

## 2.6.1 – Visitantes que veían una versión anterior del sitio (caché)

- El tema vacía la caché de los plugins más comunes (WP Super Cache, W3 Total Cache, WP Rocket, LiteSpeed, SiteGround, WP Fastest Cache y Autoptimize) al subir una versión nueva, al activarse y al guardar la galería.
- Las páginas públicas solicitan no almacenarse en caché (`DONOTCACHEPAGE` y cabeceras `no-cache`).
- Botón «Vaciar caché del sitio» en *Galería de Vélez*.
- El pie de página muestra «Versión del sitio 2.6.1»: si un visitante no la ve, está recibiendo una copia antigua.
