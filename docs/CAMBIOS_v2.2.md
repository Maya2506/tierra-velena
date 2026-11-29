# Cambios de la versión 2.2.0 (sobre la 2.1.0)

> Todo se hizo sobre **archivos locales del tema**. No se tuvo acceso al WordPress real (`tierravelena.rf.gd`), ni a PHP, ni a su base de datos. Nada de esto ha sido instalado ni probado en su sitio.

## 1. Qué contenía el material entregado
| Material | Hallazgo |
|---|---|
| `tierra-velena-tema.zip` y `tierra-velena-proyecto.zip` | Mismo tema (v2.1.0, 59 archivos, idénticos entre sí). Es **autónomo**: lo que hacía el plugin «Tierra Veleña Core» (productores, cultura, shortcodes, pago simulado, asistente) está dentro de `inc/contenido.php`. |
| XML de WordPress | Contiene la página **«¿Quiénes somos?» completa** (ID 2, publicada, dirección `/sample-page/`): texto, misión, visión, valores, botón y 2 imágenes. También 9 productos, 3 productores ficticios, 3 contenidos culturales y las páginas Tienda, Carrito, Finalizar compra, Mi cuenta, Nuestros productores, Cultura veleña, Ayuda y avisos. |
| Capturas | Confirman el problema de tarjetas estrechas (7 columnas de ~65 px). |
| Lista de plugins instalados | **No llegó** (no está entre los archivos). |
| Plugin «Tierra Veleña Core» | **No está** en ningún archivo, y no se reconstruyó. No hace falta: el tema v2.1+ ya incluye esas funciones. |

## 2. «¿Quiénes somos?» como página de inicio
**Recuperado de verdad:** el texto original se conserva íntegro en `docs/quienes-somos-original-completo.html` y la página sigue viva en su base de datos (el XML la trae publicada). Antes la portada era la Tienda (el enlace de la Tienda en el XML es la raíz del sitio).

**Cómo queda:**
- `front-page.php` ahora muestra la **página estática** elegida en *Ajustes > Lectura*: banner (ilustración de Vélez o la *Imagen destacada* de la página) + la página completa con su título, texto, fotos y botones + una columna con la iglesia, guayaba, bocadillo y flores.
- Sigue siendo una página normal: se edita en *Páginas*.
- El **Paso 2** del asistente la fija como página de inicio, arma el menú y no toca la tienda.
- Debajo se conservan las secciones de la v2.1 (producto/productor/cultura, 4 productos recientes, cultura, instrumentos, productores), ahora con fondos alternados y sin la banda de categorías aparte.

**Lo que NO se pudo recuperar o hay que revisar:**
1. La primera imagen de la página apunta a `images.openai.com` (enlace temporal firmado). Probablemente deje de verse. Hay que subir una foto propia o con permiso (p. ej. la vista de la iglesia que usted compartió) y cambiarla en el editor.
2. No sé cuál de sus dos fotos es el archivo `image.png` (ID 80) de la biblioteca; no se incluyó ninguna foto de terceros en el tema.
3. El botón original «inicio a MI TIENDA» llevaba a la raíz del sitio (que ahora es la propia portada). El Paso 2 lo cambia a «Ir a la tienda» → Tienda; el contenido anterior queda en `_tv_backup_content`.

## 3. Productos: causa real del problema
**Causa:** WooCommerce (`woocommerce-layout.css`) da a cada tarjeta `width: 22,05 %` (o 30,75 % / 48 %) y `margin-right: 3,8 %`, pensados para floats. El tema convertía la lista en cuadrícula, y ese porcentaje se calculaba sobre la celda: cada tarjeta medía ~22 % de su celda. Las reglas de WooCommerce tenían **mayor especificidad** que las del tema, por eso las del tema no mandaban. Reproducido en navegador: 61-79 px en todos los anchos.

**Corrección (en `style.css`, `functions.php`):**
- Ancho, flotado y margen de la tarjeta neutralizados (selectores más específicos; `!important` solo en esas tres propiedades).
- Cuadrícula `auto-fill` con tarjetas de mínimo 255 px: 4 por fila en computador, 3 o 2 en tableta, 1 en celular. Contenedor de la tienda de 1240 px.
- Foto en recuadro cuadrado, `object-fit: contain`, fondo crema: se ve completa. Nombre hasta 3 líneas; precio anterior/actual y etiqueta «¡Oferta!» en su propia fila (ya no tapa la foto); botón de ancho completo y alto cómodo; botones alineados abajo.
- **Fotos sin recorte de origen:** WooCommerce genera las miniaturas del catálogo recortadas a 300×300; eso no se arregla con CSS. El tema ahora usa el tamaño `medium_large` (768 px, proporcional).

## 4. Distribución visual
Se conservó la identidad (fondo cálido, flores, guirnalda, colibrí, iglesia, guayaba, bocadillo, instrumentos). Cambios: iglesia + sellos de guayaba/bocadillo/flores junto a «¿Quiénes somos?»; secciones con fondo alternado; categorías integradas a «Productos recientes»; menos separación vertical. No se agregaron imágenes de terceros ni personajes.

## 5. Archivos modificados
| Archivo | Cambio |
|---|---|
| `tierra-velena/style.css` | Cabecera v2.2.0; bloque del catálogo reescrito; estilos de portada «¿Quiénes somos?»; tarjetas sin foto |
| `tierra-velena/front-page.php` | Portada con la página estática, foto destacada opcional, sección «¿Quiénes somos?», secciones reordenadas |
| `tierra-velena/functions.php` | Versión 2.2.0; 4 columnas; tamaño de foto del catálogo; menú de respaldo con Inicio/¿Quiénes somos?/Tienda; ilustración en tarjetas de productor/cultura sin foto |
| `tierra-velena/inc/contenido.php` | Nuevo Paso 2 (portada y menú); Paso 3 ya no sobrescribe páginas; el menú solo añade lo que falte; no toca carrito ni pago; filas de estado nuevas |
| `tierra-velena/inc/quienes-somos-original.html` | **Nuevo.** Texto original (sin fotos), solo se usa si la página no existiera |
| `docs/` | `CAMBIOS_v2.2.md` (nuevo), `quienes-somos-original-completo.html` (nuevo), `pruebas-visuales/` (nuevo), `INSTALACION.md`, `PRUEBAS.md`, `FUNCIONALIDADES.md`; `README.md` |
| Sin cambios | `header.php`, `footer.php`, `page.php`, `woocommerce.php`, `main.js` y todas las ilustraciones y tipografías |

## 6. Qué contiene cada ZIP
- `tierra-velena-tema.zip`: **solo el tema** (lo único que se sube a *Apariencia > Temas*). No incluye WooCommerce (gratis, se instala aparte), ni base de datos, ni fotos de productos.
- `tierra-velena-proyecto.zip`: el tema + documentación + el instalable. **No se sube a WordPress.**

## 7. Qué debe hacer su compañera (en WordPress)
1. Copia de seguridad: *Herramientas > Exportar*.
2. *Apariencia > Temas > Añadir > Subir tema* → `tierra-velena-tema.zip` → reemplazar la versión actual → Activar.
3. Si hay un plugin «Tierra Veleña Core» activo: desactivarlo y borrarlo (el tema ya lo incluye; el aviso aparece en el panel).
4. *Tierra Veleña > Paso 1*, luego **Paso 2**, luego **Paso 3**.
5. *Ajustes > Enlaces permanentes > Guardar cambios*.
6. Cambiar la foto de «¿Quiénes somos?» (la de `images.openai.com`) y poner *Imagen destacada* si se quiere foto en el banner.
7. Subir fotos de productos y productores desde el editor (los productos de demostración y los productores ficticios muestran ilustraciones porque no hay fotos suyas).
8. Si las fotos del catálogo siguen recortadas: instalar el plugin gratuito *Regenerate Thumbnails* y regenerar.
9. Vaciar la caché del hosting/navegador si hay plugin de caché.

## 8. Lo que NO se puede garantizar sin WordPress
Que PHP ejecute sin errores (no hay `php -l`), el asistente, la página de inicio, el menú, la redirección `/sample-page/`, el carrito y la compra simulada, y que el sitio en vivo use realmente este tema (la captura sugiere una versión distinta: ocupaba todo el ancho de pantalla). Ver `docs/PRUEBAS.md`, sección B.

## Versión 2.2.1 y 2.3.0
- **2.2.1:** botón «Arreglar todo con un clic» si el plugin viejo sigue activo (lo desactiva y deja «¿Quiénes somos?» como inicio); evita menús/avisos duplicados.
- **2.3.0:** iglesia redibujada con dos torres (portada, ilustración lateral, logo y pie); bocadillo redibujado (barras envueltas en hoja de bijao); imagen genérica «Foto próximamente» para productos sin foto; letreros quitados; sección «Vélez en imágenes» con 4 fotos suministradas; `docs/CREDITOS_IMAGENES.md` y `docs/CUMPLIMIENTO_PROYECTO.md`.
- **2.4.0:** iglesia redibujada de **frente** (dos torres, frontón, ventanas y gran puerta en arco) en portada, ilustración lateral y logo; las ramas del banner ya no tapan la iglesia; «Vélez en imágenes» ahora es un **carrusel 3D** (flechas, puntos, teclado, deslizar, automático) sin marco llamativo; las fotos se cambian o añaden en **Apariencia > Galería de Vélez**; el ícono de la pestaña y de la barra negra es ahora el del tema (`assets/img/icono-512.png`).
