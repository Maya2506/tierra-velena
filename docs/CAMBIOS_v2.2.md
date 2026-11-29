# Cambios de la versión 2.2.0 (sobre la 2.1.0)

> Todos los cambios se realizaron sobre **archivos locales del tema**. No hubo acceso al WordPress en producción (`tierravelena.rf.gd`), a PHP ni a su base de datos. Ninguno de estos cambios ha sido instalado ni probado en el sitio.

## 1. Material recibido

| Material | Hallazgo |
|---|---|
| `tierra-velena-tema.zip` y `tierra-velena-proyecto.zip` | Mismo tema (v2.1.0, 59 archivos, idénticos entre sí). Es **autónomo**: las funciones del plugin «Tierra Veleña Core» (productores, cultura, shortcodes, pago simulado, asistente) están en `inc/contenido.php`. |
| XML de WordPress | Contiene la página **«¿Quiénes somos?» completa** (ID 2, publicada, dirección `/sample-page/`): texto, misión, visión, valores, botón y 2 imágenes. También incluye 9 productos, 3 productores ficticios, 3 contenidos culturales y las páginas Tienda, Carrito, Finalizar compra, Mi cuenta, Nuestros productores, Cultura veleña, Ayuda y avisos. |
| Capturas de pantalla | Confirman el problema de tarjetas estrechas (7 columnas de ~65 px). |
| Lista de plugins instalados | **No se recibió.** |
| Plugin «Tierra Veleña Core» | **No está** en ningún archivo y no se reconstruyó: el tema v2.1+ ya incluye sus funciones. |

## 2. «¿Quiénes somos?» como página de inicio

**Recuperado:** el texto original se conserva íntegro en `docs/quienes-somos-original-completo.html`, y la página sigue publicada en la base de datos según el XML. Antes, la portada era la Tienda (el enlace de la Tienda en el XML es la raíz del sitio).

**Comportamiento actual:**

- `front-page.php` muestra la **página estática** elegida en *Ajustes > Lectura*: banner (ilustración de Vélez o la *Imagen destacada* de la página), la página completa con su título, texto, fotos y botones, y una columna con la iglesia, la guayaba, el bocadillo y flores.
- Sigue siendo una página normal, editable en *Páginas*.
- El **Paso 2** del asistente la fija como página de inicio, arma el menú y no modifica la tienda.
- Debajo se conservan las secciones de la v2.1 (producto/productor/cultura, 4 productos recientes, cultura, instrumentos, productores), con fondos alternados y sin la banda de categorías independiente.

**Pendientes y puntos por revisar:**

1. La primera imagen de la página apunta a `images.openai.com`, un enlace temporal firmado que probablemente deje de funcionar. Debe reemplazarse por una fotografía propia o con permiso (por ejemplo, la vista de la iglesia aportada por las autoras) desde el editor.
2. No se pudo determinar cuál de las dos fotografías aportadas corresponde al archivo `image.png` (ID 80) de la biblioteca de medios. No se incluyó ninguna fotografía de terceros en el tema.
3. El botón original «inicio a MI TIENDA» apuntaba a la raíz del sitio, que ahora es la propia portada. El Paso 2 lo cambia a «Ir a la tienda» → Tienda; el contenido anterior se conserva en el campo personalizado `_tv_backup_content`.

## 3. Catálogo de productos: causa y corrección

**Causa:** `woocommerce-layout.css` asigna a cada tarjeta `width: 22,05 %` (o 30,75 % / 48 %) y `margin-right: 3,8 %`, pensados para maquetación con floats. El tema convertía la lista en cuadrícula, de modo que ese porcentaje se calculaba sobre la celda y cada tarjeta medía ~22 % de su celda. Las reglas de WooCommerce tenían **mayor especificidad** que las del tema, por lo que estas no prevalecían. Reproducido en navegador: 61-79 px en todos los anchos.

**Corrección (en `style.css` y `functions.php`):**

- Ancho, float y margen de la tarjeta neutralizados con selectores más específicos; `!important` solo en esas tres propiedades.
- Cuadrícula `auto-fill` con tarjetas de mínimo 255 px: 4 por fila en computador, 3 o 2 en tableta y 1 en celular. Contenedor de la tienda de 1240 px.
- Fotografía en recuadro cuadrado con `object-fit: contain` y fondo crema, para que se vea completa. Nombre hasta 3 líneas; precio anterior y actual, y etiqueta «¡Oferta!», en su propia fila (ya no cubre la foto); botón de ancho completo con alto cómodo; botones alineados en la base.
- **Fotografías sin recorte de origen:** WooCommerce genera las miniaturas del catálogo recortadas a 300×300, y eso no se corrige con CSS. El tema usa ahora el tamaño `medium_large` (768 px, proporcional).

## 4. Distribución visual

Se conservó la identidad visual (fondo cálido, flores, guirnalda, colibrí, iglesia, guayaba, bocadillo, instrumentos). Cambios: iglesia y sellos de guayaba, bocadillo y flores junto a «¿Quiénes somos?»; secciones con fondo alternado; categorías integradas en «Productos recientes»; menor separación vertical. No se agregaron imágenes de terceros ni personajes.

## 5. Archivos modificados

| Archivo | Cambio |
|---|---|
| `tierra-velena/style.css` | Cabecera v2.2.0; bloque del catálogo reescrito; estilos de portada «¿Quiénes somos?»; tarjetas sin foto |
| `tierra-velena/front-page.php` | Portada con la página estática, foto destacada opcional, sección «¿Quiénes somos?», secciones reordenadas |
| `tierra-velena/functions.php` | Versión 2.2.0; 4 columnas; tamaño de foto del catálogo; menú de respaldo con Inicio, ¿Quiénes somos? y Tienda; ilustración en tarjetas de productor y cultura sin foto |
| `tierra-velena/inc/contenido.php` | Nuevo Paso 2 (portada y menú); el Paso 3 ya no sobrescribe páginas; el menú solo añade lo que falta; no modifica carrito ni pago; nuevas filas de estado |
| `tierra-velena/inc/quienes-somos-original.html` | **Nuevo.** Texto original (sin fotos); solo se usa si la página no existe |
| `docs/` | `CAMBIOS_v2.2.md` (nuevo), `quienes-somos-original-completo.html` (nuevo), `pruebas-visuales/` (nuevo), `INSTALACION.md`, `PRUEBAS.md`, `FUNCIONALIDADES.md`; `README.md` |
| Sin cambios | `header.php`, `footer.php`, `page.php`, `woocommerce.php`, `main.js` y todas las ilustraciones y tipografías |

## 6. Contenido de cada ZIP

- `tierra-velena-tema.zip`: **solo el tema** (lo único que se sube a *Apariencia > Temas*). No incluye WooCommerce (gratuito, se instala aparte), base de datos ni fotografías de productos.
- `tierra-velena-proyecto.zip`: tema, documentación e instalable. **No se sube a WordPress.**

## 7. Procedimiento en WordPress

1. Copia de seguridad: *Herramientas > Exportar*.
2. *Apariencia > Temas > Añadir > Subir tema* → `tierra-velena-tema.zip` → reemplazar la versión actual → Activar.
3. Si hay un plugin «Tierra Veleña Core» activo, desactivarlo y borrarlo (el tema ya lo incluye; el aviso aparece en el panel).
4. *Tierra Veleña > Paso 1*, luego **Paso 2** y luego **Paso 3**.
5. *Ajustes > Enlaces permanentes > Guardar cambios*.
6. Reemplazar la fotografía de «¿Quiénes somos?» (la de `images.openai.com`) y, si se desea fotografía en el banner, definir la *Imagen destacada*.
7. Subir fotografías de productos y productores desde el editor (los productos de demostración y los productores ficticios muestran ilustraciones porque no tienen fotografías propias).
8. Si las fotografías del catálogo siguen recortadas, instalar el plugin gratuito *Regenerate Thumbnails* y regenerar las miniaturas.
9. Vaciar la caché del hosting y del navegador si hay un plugin de caché.

## 8. Limitaciones: lo que no se puede garantizar sin WordPress

No se verificó que PHP ejecute sin errores (no se ejecutó `php -l`), ni el asistente, la página de inicio, el menú, la redirección `/sample-page/`, el carrito y la compra simulada. Tampoco se verificó que el sitio en producción use realmente este tema: la captura sugiere una versión distinta (ocupaba todo el ancho de pantalla). Ver `docs/PRUEBAS.md`, sección B.

## 9. Versiones 2.2.1 a 2.4.0

- **2.2.1:** botón «Arreglar todo con un clic» si el plugin anterior sigue activo (lo desactiva y deja «¿Quiénes somos?» como inicio); evita menús y avisos duplicados.
- **2.3.0:** iglesia redibujada con dos torres (portada, ilustración lateral, logo y pie); bocadillo redibujado (barras envueltas en hoja de bijao); imagen genérica «Foto próximamente» para productos sin foto; letreros eliminados; sección «Vélez en imágenes» con 4 fotografías suministradas; `docs/CREDITOS_IMAGENES.md` y `docs/CUMPLIMIENTO_PROYECTO.md`.
- **2.4.0:** iglesia redibujada de **frente** (dos torres, frontón, ventanas y gran puerta en arco) en portada, ilustración lateral y logo; las ramas del banner ya no tapan la iglesia; «Vélez en imágenes» pasa a ser un **carrusel 3D** (flechas, puntos, teclado, deslizamiento y avance automático) sin marco llamativo; las fotografías se cambian o añaden en **Apariencia > Galería de Vélez**; el icono de la pestaña y de la barra negra es el del tema (`assets/img/icono-512.png`). El carrusel 3D fue reemplazado en la versión 2.6.0 (ver `CAMBIOS_v2.6.md`).
