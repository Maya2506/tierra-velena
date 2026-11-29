# Tierra Veleña

Plataforma web de comercio electrónico y divulgación cultural para productos artesanales y tradicionales de Vélez, Santander. Proyecto de grado de Ingeniería de Sistemas, Universidad Nacional Abierta y a Distancia (UNAD), curso 202016907.

**Autoras:** Mayerly Barrera Díaz y Yennifer Yulixa Álvarez García.
**Tutor:** Orlando Gómez Barboza.

> Prototipo académico: el pago es simulado. No se procesan pagos reales ni se piden datos bancarios.

## Versión actual del tema: 2.6.1
Historial en `docs/` (`CAMBIOS_v2.2.md`, `CAMBIOS_v2.6.md`).

## Qué contiene este repositorio
| Carpeta | Qué es |
|---|---|
| `tierra-velena/` | **Código fuente del tema de WordPress** (PHP, CSS, JavaScript, imágenes, iconos y tipografías). `inc/contenido.php` incluye productores, contenido cultural, pago simulado, contacto y asistente de configuración. |
| `docs/` | Instalación, funcionalidades, catálogo de diseño, pruebas, auditoría, cumplimiento de requisitos y créditos de imágenes. |

No hay plugin aparte: desde la versión 2.1 todo va dentro del tema.

## Cómo instalarlo en WordPress
1. Instalar y activar WooCommerce (gratis).
2. Comprimir la carpeta `tierra-velena/` en un ZIP llamado `tierra-velena-tema.zip`.
3. En WordPress: *Apariencia > Temas > Añadir nuevo > Subir tema* y activarlo.
4. Menú lateral *Tierra Veleña*: Paso 1, Paso 2 y Paso 3.
5. *Ajustes > Enlaces permanentes > Guardar cambios*.

Detalle completo en `docs/INSTALACION.md`.

## Estado de las pruebas
Las pruebas ejecutadas y las pendientes están separadas con honestidad en `docs/PRUEBAS.md`. Este repositorio contiene el código; **no demuestra por sí solo la validación del prototipo**, que debe sustentarse con las evidencias de prueba correspondientes.

## Qué NO contiene
- Copias de la base de datos, contraseñas, claves ni datos de pago.
- Productores ni productos reales (hay datos de demostración ficticios).
- WooCommerce (se instala desde el panel de WordPress).

## Licencia
Código: GPL-2.0-or-later. Tipografías Bitter y Source Sans 3: SIL Open Font License 1.1 (`tierra-velena/assets/fonts/OFL-*.txt`). Los créditos de las fotografías están en `docs/CREDITOS_IMAGENES.md`.
