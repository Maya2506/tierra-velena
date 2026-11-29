# Guía de instalación

> ## El tema se sube en **Apariencia > Temas**, no en Plugins
> Si `tierra-velena-tema.zip` se sube en **Plugins > Añadir nuevo > Subir plugin**, WordPress responde: *«No se ha podido descomprimir el paquete. No se encontraron plugins. La instalación del plugin ha fallado.»* No es un defecto del archivo, sino de la ubicación: los temas se suben desde el menú **Apariencia**.
> (El aviso amarillo «Programador de acciones… past-due action» que aparece en esa pantalla corresponde a WooCommerce y no está relacionado con la instalación.)

**Se debe subir únicamente `tierra-velena-tema.zip`**. En este repositorio el archivo no se versiona (ver `.gitignore`): se genera comprimiendo la carpeta `tierra-velena/` de modo que contenga directamente esa carpeta como raíz del ZIP. El ZIP completo del proyecto no debe subirse a WordPress: está destinado al repositorio (GitHub) y contiene carpetas y documentos que WordPress no puede instalar; es la causa más probable del error «No se pudo instalar el paquete».

Esta guía corresponde a la versión **2.6.1** del tema.

## 0. Copia de seguridad

**Herramientas > Exportar > Todo el contenido > Descargar archivo de exportación.**

## 1. Retirar instalaciones anteriores (si existen)

> Si ya hay una versión anterior del tema instalada, se puede subir igualmente el nuevo ZIP: WordPress pregunta si se desea reemplazar el tema; debe elegirse reemplazar. Las páginas, los productos y las fotografías residen en la base de datos y no se pierden.

1. **Plugins > Plugins instalados.** Si aparece **Tierra Veleña Core** (cualquier versión), **Desactivar** y luego **Borrar**. Sus productores y contenidos no se pierden: están en la base de datos.
2. Si existía otro tema de «Tienda Artesanal», no es necesario borrarlo; se reemplaza al activar el nuevo.

## 2. Instalar WooCommerce

**Plugins > Añadir nuevo plugin**, buscar **WooCommerce**, **Instalar ahora** y **Activar**. Si aparece su asistente, pulsar «Omitir».

## 3. Instalar el tema

1. En el menú izquierdo: **Apariencia > Temas > Añadir nuevo tema** (botón superior) **> Subir tema > Elegir archivo** → `tierra-velena-tema.zip` → **Instalar ahora**.
2. **Activar.** Debe verse el logo TIERRA VELEÑA con la iglesia, la guayaba y la bugambilia.

**Errores frecuentes**

- **«El archivo excede el tamaño máximo»:** el ZIP pesa menos de 1 MB, por lo que el límite del hosting es muy bajo. Solicitar al proveedor que lo amplíe, o subir la carpeta `tierra-velena` mediante el administrador de archivos del hosting a `wp-content/themes/`.
- **«No se pudo instalar el paquete: no se encontró style.css»:** se está subiendo el archivo equivocado (el ZIP completo del proyecto).
- **Error al activar:** copiar el mensaje completo y reportarlo al equipo del proyecto; no se recomienda corregirlo manualmente.

## 4. Asistente de configuración

Menú lateral **Tierra Veleña**. En la parte superior hay una tabla de **Estado**; al terminar, todas las filas deben indicar **✓ Listo**.

1. **Paso 1. Preparar la tienda** → aviso verde. Fija los precios en pesos colombianos y deja solo «Pago simulado».
2. **Paso 2. Dejar «¿Quiénes somos?» como página de inicio** → aviso verde. Busca la página «¿Quiénes somos?» existente, la establece como página de inicio y arma el menú (Inicio, ¿Quiénes somos?, Tienda y las demás secciones). **No borra ni reemplaza la tienda ni el texto de la página.** Además, la dirección pasa de `/sample-page/` a `/quienes-somos/` (la anterior redirige) y el botón «inicio a MI TIENDA» pasa a apuntar a la tienda (el texto anterior se conserva en el campo personalizado `_tv_backup_content`).
3. **Paso 3. Crear las páginas faltantes** (Productores, Cultura y tradición, Conoce Vélez, Contacto, Ayuda y avisos) y el contenido cultural. **Solo crea las que no existen; nunca sobrescribe.**
4. **Paso 4 (opcional). Datos de demostración:** 3 productores y 3 productos ficticios, marcados como tales. Se eliminan con el botón **Eliminar datos de demostración**.

**Edición de textos y fotografías:** todas las páginas se editan en *Páginas*. En «¿Quiénes somos?», la *Imagen destacada* (columna derecha del editor) reemplaza la ilustración grande de la portada. En cada productor, la *Imagen destacada* es su fotografía; en cada producto, la *Imagen del producto*.

## 5. Páginas del proyecto anterior

Al final de **Tierra Veleña** hay una lista **Otras páginas del sitio**. Si alguna pertenece al proyecto anterior, abrirla y usar **Mover a la papelera**.

## 6. Enlaces permanentes

**Ajustes > Enlaces permanentes > Guardar cambios** (sin modificar ninguna opción).

## 7. Verificación de la instalación

- La pestaña del navegador dice «Tierra Veleña» y el logo dice **TIERRA VELEÑA**.
- El pie de página muestra «Versión del sitio 2.6.1».
- Al abrir la dirección principal aparece la portada con «¿Quiénes somos?» (no el catálogo).
- El menú contiene: Inicio, ¿Quiénes somos?, Tienda, Productores, Cultura y tradición, Vélez, Contacto.
- La tienda muestra tarjetas grandes: 4 por fila en computador, 3 o 2 en tableta y 1 en celular.
- Cada página tiene un banner de color con guirnalda y colibrí.
- Continuar con `docs/PRUEBAS.md` (sección B).

## Carga de datos reales

- **Productor:** *Productores > Añadir productor*; marcar la autorización solo con permiso escrito.
- **Producto:** *Productos > Añadir nuevo*; elegir productor y contenido cultural en el cuadro lateral.
- **Contenido cultural:** *Contenido cultural > Añadir*; sin «Fuente» no se muestra.
- **Imágenes:** usar solo fotografías propias o con permiso. Los espacios sin foto muestran una ilustración de guayabas.
