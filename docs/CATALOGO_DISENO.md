# Catálogo de diseño: páginas, fondos, iconos, botones y tipografías

## Paleta
| Uso | Color |
|---|---|
| Verde natural / oscuro | `#2E6B3F` / `#1D4A2B` |
| Amarillo cálido (botón de comprar) | `#F2B632` |
| Terracota | `#A94A28` |
| Rosado floral (bugambilia) | `#C93579` |
| Azul cielo / azul profundo | `#8CCBE8` / `#2D6F93` |
| Crema y arena | `#FFF7E6` / `#F6E8C8` |
| Tinta (texto) | `#2A2018` |

## Tipografías (incluidas, licencia OFL, sin conexión a internet)
- **Títulos:** Bitter (serif cálida, de aire artesanal), pesos 100 a 900.
- **Texto:** Source Sans 3, pesos 200 a 900.
- Recortadas a letras latinas con tildes y ñ (≈ 100 KB entre las dos).

## Ilustraciones propias (SVG, en `assets/img/`)
`simbolo.svg` (logo, con la iglesia de torre de reloj), `logo-horizontal.svg`, `hero.svg` (plaza de Vélez con iglesia, casas, flores, colibrí e instrumentos), `iglesia.svg` (iglesia con torre de reloj, cúpula y nave de tejas), `colibri.svg`, `flores-mural.svg`, `guirnalda.svg`, `bocadillo.svg`, `fondo-mural.svg`, `placeholder.svg` (producto sin foto). Iconos en `iconos/`: cesta, productor (con sombrero), bocadillo, guayaba, colibrí, flor, montaña y los 13 instrumentos (ver `INSTRUMENTOS.md`).

## Fondos por página
| Página | Banner | Fondo común |
|---|---|---|
| Portada | Hero ilustrado con cielo, montañas, iglesia, flores y colibrí | Mosaico suave de flores y hojas sobre crema |
| Catálogo, categorías, búsqueda, ficha, carrito, pago, mi cuenta | Verde | ídem |
| Productores (listado y perfil) | Rosado bugambilia | ídem |
| Cultura y tradición (listado y detalle) | Azul | ídem |
| Conoce Vélez | Terracota | ídem |
| Contacto | Amarillo | ídem |
| Ayuda y avisos, 404, resultados | Crema | ídem |
Todos los banners llevan guirnalda de flores en la base, los instrumentos típicos de su sección y colibrí a la derecha (instrumentos y colibrí se ocultan en celulares angostos).

## Elementos interactivos y su destino
| Elemento | Dónde | Destino |
|---|---|---|
| Logo | Encabezado y pie | Inicio |
| Menú: Inicio / Catálogo / Productores / Cultura y tradición / Vélez / Contacto | Encabezado | La página con ese nombre (menú creado por el asistente) |
| Icono lupa | Encabezado | Abre el panel de búsqueda de productos |
| Icono tienda | Encabezado | Catálogo |
| Icono persona | Encabezado | Mi cuenta de WooCommerce |
| Icono carrito + contador | Encabezado | Carrito real de WooCommerce |
| Botón de menú (celular) | Encabezado | Abre y cierra el menú; Escape lo cierra |
| Explorar el catálogo / Conocer a los productores / Cultura y tradición | Portada | Catálogo / Productores / Cultura |
| Sección «El sonido del folclor veleño» | Portada | Muestra los 13 instrumentos; enlaza a la ficha cultural con fuentes (si existe) |
| Tarjetas Producto, Productor, Cultura | Portada | Catálogo / Productores / Cultura |
| Categorías | Portada y catálogo | Archivo de esa categoría |
| Productos recientes | Portada | Ficha de producto |
| Ver todos los contenidos / productores / productos | Portada | Listado correspondiente |
| Leer ayuda y avisos / Conocer Vélez | Banda final | Ayuda y avisos / Conoce Vélez |
| Botón amarillo «Agregar al carrito» | Catálogo y ficha | Agrega al carrito (contador se actualiza) |
| Casilla de aceptación | Pago | Obligatoria para completar el pedido de prueba |
| Formulario de contacto | Contacto | Envía al correo del administrador |
| Enlaces del pie | Pie | Ayuda y avisos, Contacto, Carrito |
Regla de diseño: un botón de portada solo se dibuja si su página de destino existe; no hay botones muertos.
