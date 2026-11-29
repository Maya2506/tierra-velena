# Auditoría del paquete anterior (`tierra-velena-core__2_.zip`)

Contenido real: 3 archivos (`tierra-velena-core.php` de 690 líneas, `assets/tierra-velena.css` de 78 líneas y `assets/placeholder.svg`). Versión 1.1.0.

## Diagnóstico

- **Es un plugin, no un tema.** No contiene `style.css` de tema, `header.php`, `footer.php`, plantillas ni menús.
- **No controla el logo ni el nombre de la marca.** El encabezado lo dibujaba el tema instalado en el sitio, por lo que podía seguir mostrando «Tienda Artesanal».
- **Inyección de interfaz por parches:** franja y barra de secciones mediante `wp_body_open`, portada y pie enganchados al bloque «template-part» de un tema de bloques, y un respaldo en JavaScript que reubicaba elementos en el navegador. Es una solución frágil y depende de un tema que no se incluía en el paquete.
- **Tipografías externas** (Google Fonts) y CSS inyectado leyendo el archivo en cada carga.
- **Sin iconos funcionales** (tienda, carrito, cuenta, búsqueda): el plugin no los creaba.
- **Páginas dependientes de datos de demostración**; sin contacto ni «Conoce Vélez».
- Sin documentación ni README.

## Elementos reutilizados (conservados casi sin cambios)

- Tipos de contenido *Productores* y *Contenido cultural*.
- Cuadros de datos con autorización y fuente.
- Bloqueo de perfiles sin autorización y de contenido sin fuente (RNF-04, RF-04).
- Vínculo producto–productor–cultura (RF-03).
- Buscador y filtros por categoría y productor (RF-02).
- Categorías base.
- Creación idempotente de datos de demostración.

## Elementos corregidos o reemplazados

| Antes | Ahora |
|---|---|
| Sin logo propio | Logo y símbolo en SVG dentro del tema |
| Encabezado inyectado | `header.php` propio con logo, menú, buscar, catálogo, cuenta y carrito |
| Portada inyectada | `front-page.php` propia |
| Google Fonts | Tipografías incluidas en el tema, sin dependencias externas |
| Respaldo JavaScript | Eliminado |
| Sin pago simulado forzado | Solo «Pago simulado» disponible, con casilla obligatoria de aceptación (RF-08) |
| Sin contacto | Formulario de contacto propio (sin plugins) |
| Configuración manual | Asistente de 3 pasos en el panel |

El paquete anterior se conserva sin modificar. La instalación nueva reemplaza al plugin únicamente cuando este se desinstala (ver `INSTALACION.md`).

## Nota sobre la primera entrega propia (2.0)

La versión 2.0 se entregó como un único ZIP que contenía el tema, el plugin y la documentación. Al subir ese ZIP a WordPress se produce un fallo, porque WordPress espera `style.css` o la cabecera del plugin en la raíz del archivo. En la versión 2.1 el tema se entrega como archivo independiente y el plugin desaparece (su código pasó a `inc/contenido.php`), lo que elimina esa fuente de error. El error original no pudo reproducirse porque no se dispuso del mensaje exacto ni de una instalación de WordPress.

## Nota sobre el error «No se encontraron plugins»

El error, reportado mediante una captura de pantalla, se produjo al subir `tierra-velena-tema.zip` en *Plugins > Subir plugin*. Los temas se suben en *Apariencia > Temas*. La documentación incluye esta advertencia al inicio de `INSTALACION.md`.
