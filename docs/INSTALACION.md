# Instalación paso a paso (sin escribir código)

> ## Dónde se sube: **Apariencia > Temas**, NO en Plugins
> Si sube `tierra-velena-tema.zip` en **Plugins > Añadir nuevo > Subir plugin**, WordPress responde: *«No se ha podido descomprimir el paquete. No se encontraron plugins. La instalación del plugin ha fallado.»* Eso no es un fallo del archivo: es el sitio equivocado. Un tema se sube desde el menú **Apariencia**.
> (El aviso amarillo «Programador de acciones… past-due action» que aparece arriba en esa pantalla es de WooCommerce y no tiene relación con la instalación.)

**Suba únicamente `tierra-velena-tema.zip`** (está dentro de `instalables/` y también se entrega suelto). No suba el ZIP grande del proyecto a WordPress: ese es para GitHub y contiene carpetas y documentos que WordPress no sabe instalar (es la causa más probable del error «No se pudo instalar el paquete»).

## 0. Copia de seguridad
**Herramientas > Exportar > Todo el contenido > Descargar archivo de exportación.**

## 1. Quitar lo anterior (si lo instaló)
> Esta versión es la **2.2.0**. Si ya tenía la 2.1, súbala igual: WordPress pregunta si desea reemplazar el tema; elija reemplazar. Sus páginas, productos y fotos están en la base de datos y no se pierden.

1. **Plugins > Plugins instalados.** Si aparece **Tierra Veleña Core** (cualquier versión): **Desactivar** y luego **Borrar**. Sus productores y contenidos no se pierden: están en la base de datos.
2. Si había otro tema de «Tienda Artesanal», no hace falta borrarlo; simplemente se reemplaza al activar el nuevo.

## 2. Instalar WooCommerce
**Plugins > Añadir nuevo plugin**, busque **WooCommerce**, **Instalar ahora**, **Activar**. Si aparece su asistente, pulse «Omitir».

## 3. Instalar el tema
1. En el menú izquierdo: **Apariencia > Temas > Añadir nuevo tema** (botón arriba) **> Subir tema > Elegir archivo** → `tierra-velena-tema.zip` → **Instalar ahora**.
2. **Activar.** Verá el logo TIERRA VELEÑA con la iglesia, la guayaba y la bugambilia.

**Si WordPress dice «El archivo excede el tamaño máximo»:** el ZIP pesa unos 200 KB, así que el límite de su hosting es muy bajo; pida al proveedor subirlo o suba la carpeta `tierra-velena` por el administrador de archivos del hosting a `wp-content/themes/`.
**Si dice «No se pudo instalar el paquete: no se encontró style.css»:** está subiendo el archivo equivocado (el ZIP grande del proyecto).
**Si aparece un error al activar:** copie el mensaje completo y envíelo; no lo intente arreglar a mano.

## 4. Asistente de configuración
Menú lateral **Tierra Veleña**. Arriba hay una tabla de **Estado**; al terminar todo debe decir **✓ Listo**.
1. **Paso 1. Preparar la tienda** → aviso verde. Deja precios en pesos colombianos y solo «Pago simulado».
2. **Paso 2. Dejar «¿Quiénes somos?» como página de inicio** → aviso verde. Busca la página «¿Quiénes somos?» que ya existe, la pone como página de inicio y arma el menú (Inicio, ¿Quiénes somos?, Tienda y las demás secciones). **No borra ni reemplaza la tienda ni el texto de la página.** Detalles: la dirección pasa de `/sample-page/` a `/quienes-somos/` (la vieja redirige) y el botón «inicio a MI TIENDA» pasa a apuntar a la tienda (el texto anterior queda en el campo personalizado `_tv_backup_content`).
3. **Paso 3. Crear las páginas que falten** (Productores, Cultura y tradición, Conoce Vélez, Contacto, Ayuda y avisos) y el contenido cultural. **Solo crea las que no existen; nunca sobrescribe.**
4. **Paso 4 (opcional). Datos de demostración**: 3 productores y 3 productos ficticios marcados como tales. Se eliminan con el botón **Eliminar datos de demostración**.

**Para cambiar textos y fotos:** todas las páginas están en *Páginas* y se editan allí. En «¿Quiénes somos?», la *Imagen destacada* (columna derecha del editor) reemplaza la ilustración grande de la portada. En cada productor, la *Imagen destacada* es su foto. En cada producto, la *Imagen del producto*.

## 5. Páginas del proyecto anterior
Al final de **Tierra Veleña** hay una lista **Otras páginas del sitio**. Si alguna es del proyecto anterior, ábrala y use **Mover a la papelera**.

## 6. Enlaces permanentes
**Ajustes > Enlaces permanentes > Guardar cambios** (sin cambiar nada).

## 7. Cómo saber que funcionó
- La pestaña del navegador dice «Tierra Veleña» y el logo dice **TIERRA VELEÑA**.
- Al abrir la dirección principal aparece la portada con «¿Quiénes somos?» (no el catálogo).
- El menú: Inicio, ¿Quiénes somos?, Tienda, Productores, Cultura y tradición, Vélez, Contacto.
- La tienda muestra tarjetas grandes: 4 por fila en computador, 3 o 2 en tableta, 1 en celular.
- Cada página tiene un banner de color con guirnalda y colibrí.
- Siga `docs/PRUEBAS.md` (sección B).

## Agregar datos reales
- **Productor:** *Productores > Añadir productor*; marque la autorización solo con permiso escrito.
- **Producto:** *Productos > Añadir nuevo*; elija productor y contenido cultural en el cuadro lateral.
- **Contenido cultural:** *Contenido cultural > Añadir*; sin «Fuente» no se muestra.
- **Imágenes:** use solo fotos suyas o con permiso. Los espacios sin foto muestran una ilustración de guayabas.
