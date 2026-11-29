# Registro de funcionalidades

Referencias RF/RNF: tabla 4 del documento maestro (Fase 3).

> Desde la versión 2.1 el plugin está integrado en el tema (`inc/contenido.php`), por lo que se requiere una sola instalación.

## Tema `tierra-velena`
| Área | Funcionalidad | Requisito |
|---|---|---|
| Marca | Logo TIERRA VELEÑA con símbolo (iglesia, guayaba, bugambilia); enlaza al inicio | – |
| Diseño | Banner por sección con color, guirnalda y colibrí; fondo de mosaico floral; iconos ilustrados; tipografías incluidas (ver `CATALOGO_DISENO.md`) | RNF-01 |
| Encabezado | Menú principal (gestionable en Apariencia > Menús) con respaldo que solo muestra enlaces que existen | RNF-01 |
| Encabezado | Iconos: buscar (panel de búsqueda de productos), catálogo, cuenta, carrito con contador que se actualiza solo | RF-01, RF-05 |
| Móvil | Menú con botón, accesible con teclado y Escape | RF-07 |
| Portada | Hero con ilustración propia, tres accesos (catálogo, productores, cultura), categorías, productos recientes, cultura, productores, banda de prototipo. Cada botón se dibuja solo si su destino existe | RF-01, RF-03, RF-04 |
| Catálogo | Plantilla WooCommerce: tarjetas, filtros por categoría (botones), buscador por texto/categoría/productor, orden y paginación nativos | RF-01, RF-02 |
| Productores | Listado y perfil con productos asociados | RF-03 |
| Cultura | Listado y detalle con fuente visible | RF-04 |
| Accesibilidad | Enlace «Saltar al contenido», foco visible, etiquetas en iconos y formularios, respeta «reducir movimiento» | RNF-02 |
| Galería | «Vélez en imágenes»: foto grande con cambio por desvanecimiento, miniaturas, flechas, teclado, deslizamiento táctil y pausa. Se administra en *Galería de Vélez* y puede insertarse con el shortcode `[tv_galeria]` (ver `CAMBIOS_v2.6.md`) | – |
| Caché | Vaciado de la caché de plugins comunes al actualizar el tema o guardar la galería; botón «Vaciar caché del sitio» (ver `CAMBIOS_v2.6.md`) | – |
| Pie | Marca, menú del pie, aviso de prototipo y créditos académicos. No incluye redes sociales (no hay cuentas validadas) ni datos de contacto no verificados | RF-08 |

## Contenido y asistente (`inc/contenido.php`)
| Funcionalidad | Requisito |
|---|---|
| Tipos *Productores* y *Contenido cultural* con campos de oficio, zona, autorización, fuente, autoría y fecha de consulta | RF-03, RF-04, RF-06 |
| Un perfil sin autorización o un contenido sin fuente no se muestra al público (404 para visitantes, visible para quien edita) | RNF-04 |
| Cuadro «Productor y contexto cultural» en cada producto | RF-03 |
| Buscador `[tv_buscador]`, listados `[tv_productores]` y `[tv_cultura]` | RF-02 |
| Pago simulado: solo se ofrece el método «Pago simulado»; aviso en carrito y pago; casilla de aceptación obligatoria | RF-05, RF-08 |
| Formulario `[tv_contacto]` con nonce, campo trampa antivirus y consentimiento Ley 1581; envía al correo del administrador | RNF-04 |
| Asistente de 3 pasos: tienda, páginas/menús/cultura, demostración (reversible) | RNF-05 |
| Copia de seguridad del contenido anterior de las páginas que reescribe | RNF-05 |

## Páginas que crea el asistente
Inicio (portada = «¿Quiénes somos?»), ¿Quiénes somos? (ancla dentro de la portada), Tienda (la tienda existente), Productores, Cultura y tradición, Conoce Vélez, Contacto, Ayuda y avisos; además deja el Carrito y Finalizar compra con sus códigos cortos de WooCommerce.

## Contenido cultural base (con fuente)
Ley 1602 de 2012 (Folclore Veleño y otras manifestaciones), Resolución 35076 de 2017 de la SIC (Denominación de Origen del Bocadillo Veleño) y Ley 2184 de 2022 (oficios artesanales). Los textos se redactaron a partir del contenido del documento de la Fase 3.

## Pendiente por parte del equipo del proyecto
No se incluyen datos inventados en sustitución de lo siguiente:
- Productores reales con su autorización.
- Fotografías propias o autorizadas.
- Datos de contacto institucionales.
- Redes sociales, si existen.
- Textos culturales adicionales con su fuente.
