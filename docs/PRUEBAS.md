# Pruebas

**Alcance y limitaciones:** las pruebas de las secciones A y A2 se realizaron sin servidor WordPress ni PHP instalado. Este documento distingue entre las pruebas ejecutadas y las pendientes.

## A. Pruebas ejecutadas (análisis estático, versión 2.1)
| # | Prueba | Resultado |
|---|---|---|
| E1 | Equilibrio de paréntesis, llaves y corchetes en los 16 archivos PHP (script propio; **no** es `php -l`) | 16 de 16 correctos |
| E2 | Validez XML de los 30 SVG (incluye iglesia, hero y los 13 instrumentos) | 18 de 18 correctos (*) |
| E3 | Búsqueda de «Tienda Artesanal», lorem ipsum, `href="#"`/`href=""`, redes sociales, correos o teléfonos inventados, CDN y fuentes externas | Sin coincidencias |
| E4 | Toda función `tv_*` / `tvt_*` invocada está definida; sin funciones duplicadas en `inc/contenido.php` | Correcto |
| E5 | Toda imagen, icono, tipografía y `url()` del CSS referenciado existe en el paquete | Correcto |
| E6 | Revisión de código: los botones de portada solo se imprimen si existe su página; iconos de carrito y cuenta usan `wc_get_cart_url` / `wc_get_page_permalink` | Correcto |
| E7 | Las dos tipografías contienen ñ y vocales con tilde | Correcto |
| E8 | Existen los 13 iconos de instrumentos y los referenciados en banners y portada | Correcto |
| E9 | Integridad de los ZIP | Correcto |

(*) El recuento de E2 se transcribe tal como se registró en la versión 2.1 y no ha sido actualizado. El paquete actual contiene 28 archivos SVG.

## A2. Pruebas ejecutadas en la versión 2.2 (navegador Chromium con maquetas HTML; **no** corresponde a un WordPress real)
Se reprodujo el marcado de una tarjeta de producto de WooCommerce y las reglas de `woocommerce-layout.css` (reconstruidas manualmente, no descargadas por falta de conexión de red) junto con el CSS del tema. Capturas en `docs/pruebas-visuales/`.
| # | Prueba | Resultado |
|---|---|---|
| F1 | CSS v2.1 + reglas de WooCommerce, 9 productos, anchos 1900/1280/1000/700/390 px | **Error reproducido:** todas las tarjetas medían 61-79 px de ancho |
| F2 | CSS v2.2, mismos anchos | Tarjetas de 292 px (1280-1900), 307 px (1000), 322 px (700), 358 px (390); columnas 4 / 4 / 3 / 2 / 1; sin desbordamiento horizontal |
| F3 | Fotos vertical, horizontal y cuadrada en la misma cuadrícula | Las tres se ven completas (`object-fit: contain`), sin recorte |
| F4 | Etiqueta «¡Oferta!» | Va en la fila del precio; no cubre la foto |
| F5 | Maqueta de portada con el texto real de «¿Quiénes somos?» (del XML) a 1366, 820 y 390 px | Hero, texto, misión/visión, iglesia y 4 productos se ven ordenados; sin desbordamiento |
| F6 | Revisión léxica y equilibrio de paréntesis/llaves en los 16 archivos PHP (Pygments + script propio; **no** es `php -l`) | 16 de 16 sin errores léxicos ni desequilibrio |

**No se pudo probar:** que PHP ejecute sin errores, el asistente del panel, la configuración de página de inicio, el menú real, añadir al carrito ni el carrito. Ver sección B.

## B. Pruebas pendientes (requieren una instalación de WordPress)
| ID | Req. | Pasos | Resultado esperado | Observado |
|---|---|---|---|---|
| TC-01 | – | Subir y activar el tema | Sin pantalla blanca ni error PHP | |
| TC-02 | – | Pasos 1 y 2 del asistente | Estado: todo «✓ Listo» | |
| TC-03 | – | Mirar logo y pestaña del navegador | TIERRA VELEÑA, sin textos del proyecto anterior | |
| TC-04 | RNF-01 | Pulsar cada opción del menú | Cada una abre su página | |
| TC-05 | – | Pulsar logo, tienda, carrito, cuenta, lupa | Inicio, Catálogo, Carrito, Mi cuenta, panel de búsqueda | |
| TC-06 | RF-01 | Abrir catálogo y un producto | La ficha carga con precio y botón amarillo | |
| TC-07 | RF-02 | Buscar «falda» y un texto inexistente | Resultados / «sin coincidencias» | |
| TC-08 | RF-02 | Filtrar con los botones de categoría | Solo esa categoría | |
| TC-09 | RF-05 | Agregar, cambiar cantidad, eliminar | Resumen y contador se actualizan | |
| TC-10 | RF-05/08 | Finalizar compra | Aviso de prototipo y solo «Pago simulado» | |
| TC-11 | RF-08 | Pagar sin marcar la casilla | Error que pide aceptar el aviso | |
| TC-12 | RF-05 | Completar con casilla marcada | Pedido de prueba creado, sin cobro | |
| TC-13 | RF-03 | Producto con productor → su perfil | Llega al perfil correcto | |
| TC-14 | RNF-04 | Perfil sin autorización | No aparece en listado; 404 para visitantes | |
| TC-15 | RF-04 | Abrir un contenido cultural | Muestra «Fuente» | |
| TC-16 | – | Enviar formulario de contacto | Confirmación; correo recibido si el hosting lo permite | |
| TC-17 | RF-07 | Celular o ventana angosta | Menú con botón, sin desborde horizontal | |
| TC-18 | RNF-02 | Tab por todo el sitio | Foco visible y orden lógico | |
| TC-19 | – | Revisar visualmente portada, logo, banners, colibrí y guirnalda | Se ven completos y sin cortes | |
| TC-19b | – | Revisar la iglesia de la portada y los 13 instrumentos de «El sonido del folclor veleño» | Se reconoce cada instrumento; ninguno queda cortado | |
| TC-19c | RF-04 | Abrir «Instrumentos del folclor veleño» en Cultura | Muestra la lista de fuentes | |
| TC-20 | – | Las tipografías se ven como Bitter (títulos) y Source Sans (texto) | Sí | |
| TC-21 | RNF-03 | Lighthouse y WAVE/axe | Registrar valores reales | |
| TC-22 | – | Rastrear enlaces rotos | Cero enlaces rotos | |

## B2. Pruebas pendientes añadidas en la versión 2.2

Los identificadores TC-11 a TC-16 de esta tabla se repiten con los de la tabla B; se distinguen por la columna «Req.» (v2.2).

| ID | Req. | Pasos | Resultado esperado | Observado |
|---|---|---|---|---|
| TC-11 | v2.2 | Pulsar **Paso 2** del asistente y abrir la dirección principal | Aparece «¿Quiénes somos?» (hero + texto + fotos), no el catálogo | |
| TC-12 | v2.2 | Menú: Inicio, ¿Quiénes somos?, Tienda | Inicio y ¿Quiénes somos? quedan en la portada (ancla); Tienda abre el catálogo | |
| TC-13 | v2.2 | Abrir la Tienda con 9 productos | 4 tarjetas por fila en computador; fotos completas; nombres en 1-3 líneas | |
| TC-14 | v2.2 | «Añadir al carrito» desde una tarjeta | El contador del carrito sube sin recargar; aparece «Ver carrito» | |
| TC-15 | v2.2 | Si las fotos del catálogo se ven recortadas | Regenerar miniaturas (ver `docs/CAMBIOS_v2.2.md`, sección 7, punto 8) | |
| TC-16 | v2.2 | Abrir `/sample-page/` | Redirige a `/quienes-somos/` | |

## C. Limitaciones conocidas
- Los SVG no se visualizaron renderizados en el entorno de preparación (sin visor disponible): la prueba TC-19 es obligatoria.
- No se probó con una versión concreta de WordPress ni de WooCommerce.
- Las tipografías van en formato WOFF (no WOFF2) porque el entorno de preparación no permitía generar WOFF2; funcionan en todos los navegadores actuales.
- Los textos propios de WooCommerce se muestran en el idioma configurado en el sitio.
