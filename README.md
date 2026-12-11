# Cotizador ERP

Sistema web para cotizar, controlar inventario, registrar clientes y vender en mostrador. Es una sola página (HTML, CSS y JavaScript) que funciona en el navegador, sin servidor y sin internet una vez cargada.

**Abrir el sistema:** https://levitanoadmin.github.io/Cotizador-ERP/

## Qué hace

- **Cotizaciones:** genera tres PDF por cotización (A con +10%, B con precio normal, C con +5%), con logotipo, datos fiscales del cliente leídos de su Constancia de Situación Fiscal e importe con letra. Botón para enviarlas por correo.
- **Catálogo:** se importa desde Excel. Reconoce el formato de catálogo maestro (SKU, categoría, unidad de cobro, precio, estatus y una columna opcional de stock).
- **Clientes:** se guardan solos al cotizar, con buscador para reutilizarlos.
- **Inventario:** banderas de existencia (roja 10 o menos, amarilla hasta 15, verde más de 15), apartado automático por cotización, entradas con proveedor y salidas con empleado, con comprobante y vale en PDF.
- **Historial:** cada cotización se marca como efectuada (y qué opción se vendió), no efectuada o vencida. El stock apartado se devuelve solo.
- **Punto de venta:** carrito, cobro en efectivo, tarjeta, transferencia o mixto, y ticket con logotipo para imprimir o descargar.
- **Caja:** apertura con fondo, entradas y retiros de efectivo, corte parcial y cierre con arqueo (faltante o sobrante).
- **Administración:** ventas del mes, comparación con el mes anterior, ventas por día, productos, forma de pago, categoría y cajero, cierres de caja y exportación a Excel (CSV).

## Dónde se guardan los datos

Los datos **no se suben a GitHub**. Se guardan en el navegador de cada equipo (almacenamiento local con una copia interna de respaldo). Cada navegador y cada dirección tienen sus propios datos.

- Para pasar datos de un equipo a otro: *Mi empresa > Guardado y respaldo > Descargar respaldo* y, en el otro equipo, *Restaurar respaldo*.
- Recomendado: activar la **copia automática en un archivo** de la computadora (Chrome o Edge).

## Instalar como aplicación

Desde la página en Chrome, Edge o el celular: *Mi empresa > Instalar aplicación*, o el ícono de instalar en la barra de direcciones. Abre en su propia ventana y funciona sin conexión.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El sistema completo (incluye las librerías para leer Excel y PDF y para crear PDF, así que no depende de internet). |
| `manifest.webmanifest`, `icons/` | Nombre e íconos de la aplicación instalable. |
| `sw.js` | Permite abrir el sistema sin internet. No toca los datos. |
| `robots.txt` | Pide a los buscadores no indexar la página. |

## Actualizar

Reemplaza `index.html` por la versión nueva con *Add file > Upload files* (no uses el editor de GitHub: el archivo es demasiado grande y se guarda vacío). Los datos de los navegadores no se pierden al actualizar.
