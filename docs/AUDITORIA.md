# Auditoría del ZIP anterior (`tierra-velena-core__2_.zip`)

Contenido real: 3 archivos (`tierra-velena-core.php` de 690 líneas, `assets/tierra-velena.css` de 78 líneas, `assets/placeholder.svg`). Versión 1.1.0.

## Diagnóstico
- **Es un plugin, no un tema.** No contiene `style.css` de tema, `header.php`, `footer.php`, plantillas ni menús.
- **No controla el logo ni el nombre de la marca.** El encabezado lo dibujaba el tema que el sitio tuviera instalado; por eso podía seguir mostrando «Tienda Artesanal».
- **Inyección de interfaz por parches:** franja y barra de secciones por `wp_body_open`, portada y pie enganchados al bloque «template-part» de un tema de bloques, y un respaldo en JavaScript que movía elementos en el navegador. Es frágil y depende de un tema que no venía en el ZIP.
- **Tipografías externas** (Google Fonts) y CSS inyectado leyendo el archivo en cada carga.
- **Sin iconos funcionales** (tienda, carrito, cuenta, búsqueda): el plugin no los creaba.
- **Páginas dependientes de datos de demostración**; sin contacto ni «Conoce Vélez».
- Sin documentación ni README.

## Lo aprovechado (conservado casi sin cambios)
Tipos de contenido *Productores* y *Contenido cultural*; cuadros de datos con autorización y fuente; bloqueo de perfiles sin autorización y de contenido sin fuente (RNF-04, RF-04); vínculo producto–productor–cultura (RF-03); buscador y filtros por categoría/productor (RF-02); categorías base; creación idempotente de datos de demostración.

## Lo corregido o reemplazado
| Antes | Ahora |
|---|---|
| Sin logo propio | Logo y símbolo en SVG dentro del tema |
| Encabezado inyectado | `header.php` propio con logo, menú, buscar, catálogo, cuenta y carrito |
| Portada inyectada | `front-page.php` propia |
| Google Fonts | Tipografías del sistema, sin dependencias |
| Respaldo JavaScript | Eliminado |
| Sin pago simulado forzado | Solo «Pago simulado» disponible + casilla obligatoria de aceptación (RF-08) |
| Sin contacto | Formulario de contacto propio (sin plugins) |
| Configuración manual | Asistente de 3 pasos en el panel |

El ZIP anterior no se elimina: sigue en su poder y la instalación nueva reemplaza el plugin solo si usted lo desinstala (ver `INSTALACION.md`).

## Nota sobre la primera entrega propia (2.0)
Se entregó un único ZIP grande que contenía el tema, el plugin y la documentación. Si ese ZIP se sube a WordPress, falla porque WordPress espera `style.css` o la cabecera del plugin en la raíz del archivo. En la versión 2.1 se entrega el tema como archivo independiente y el plugin desaparece (su código pasó a `inc/contenido.php`), para eliminar esa fuente de error. No se pudo reproducir el error original porque no se dispuso del mensaje exacto ni de un WordPress.

## Nota sobre el error «No se encontraron plugins» (captura del usuario)
El archivo `tierra-velena-tema.zip` se subió en *Plugins > Subir plugin*. Los temas se suben en *Apariencia > Temas*. La documentación ahora lo advierte al comienzo de `INSTALACION.md`.
