[Regresar a Ventas](../readme.md)

---

# 📊 Reporte de pedidos

![Static Badge](https://img.shields.io/badge/Tipo-Consulta-red)
![Static Badge](https://img.shields.io/badge/Module-Ventas-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Consultas-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Pedidos-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## 📋 Descripción

El **reporte de pedidos** muestra qué se pidió, qué se ha despachado y qué falta por despachar (el **saldo**), con el estado de entrega de cada pedido. Sirve para ver qué entregas están vencidas o próximas.

Es una pantalla de **consulta**: no crea, no edita, no anula ni elimina pedidos. Los totales son los del **filtro completo**, no solo los de la página que está viendo.

Quién la usa:

- **Jefe de ventas o planificador**: revisa qué pedidos siguen pendientes y cuáles vencen pronto.
- **Analista de ventas**: consulta el saldo por cliente o por referencia.
- **Gerencia**: consulta los totales y descarga el reporte en Excel o PDF.

> 📘 Para el uso general de tablas (orden, búsqueda y paginación) vea [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> ⚠️ **Lo despachado se cuenta por facturas de venta y por despachos fuera de pedido. Las remisiones no cuentan en este reporte.** Por eso la cifra de «Despachada» puede ser distinta de la que ve en la pantalla de **Pedidos**. Vea [Pedidos](../movimientos/pedidos.md).

> ⚠️ Los pedidos **anulados no aparecen**. Los pedidos **congelados sí aparecen**, con la columna **Congelado** en «Sí».

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Ventas**.
2. Abra el grupo de **consultas y reportes**.
3. Haga clic en **Reporte de Pedidos**.

Para ver la pantalla necesita el permiso **Consultar** sobre la opción del reporte de pedidos. Para descargar archivos necesita además el permiso **Exportar** sobre la misma opción.

---

## 🖥️ Pantalla principal

Al entrar, la pantalla muestra solo los filtros y el mensaje **Elige el rango y pulsa Consultar**. No se consulta nada hasta que pulse **Consultar**.

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral, sin salir de la pantalla. |
| **Fecha inicial** y **Fecha final** | Rango por **fecha del pedido**. Por defecto es el último mes. El rango **no puede superar 366 días** y la fecha final no puede ser futura. |
| **Incluir saldo 0** | Apagado por defecto. Si lo enciende, aparecen también los pedidos que ya no tienen nada pendiente. |
| **Consultar** | Ejecuta el reporte con los filtros elegidos. |
| **Vista del reporte** | Cambia la forma de agrupar: **General**, **Por cliente** o **Por referencia**. Ver *Las tres vistas*. |
| **Exportar Excel** y **Exportar PDF** | Descargan el reporte con los mismos filtros y la vista activa. Solo aparecen si tiene el permiso **Exportar**. |

No hay filtro de tipo de movimiento: el reporte muestra solo los tipos de pedido a los que su usuario tiene acceso.

Si no tiene ningún tipo de pedido autorizado, verá **No tienes tipos de movimiento autorizados**. Pida a un administrador que le autorice los tipos de pedido.

---

## 🔀 Las tres vistas

| Vista | Qué muestra | Columnas principales |
|-------|-------------|----------------------|
| **General** | Una fila por pedido. | Pedido, Cliente, Fecha, Entrega, Estado de entrega, Congelado, Cantidad pedida, Despachada, Saldo y Subtotal. |
| **Por cliente** | Una fila por cliente, con sus pedidos. | Cliente, Pedidos, Cantidad pedida, Despachada, Saldo y Subtotal. |
| **Por referencia** | Una fila por referencia (producto). | Referencia, Pedidos, Cantidad pedida, Despachada, Saldo y Subtotal. |

Las vistas **Por cliente** y **Por referencia** son grupos: al abrir un grupo aparecen sus líneas.

Al cambiar de vista, los filtros y los totales se conservan. Los totales de la parte superior siempre son del **filtro completo**.

### Totales del filtro completo

En la parte superior verá: **Pedidos**, **Cantidad pedida**, **Despachada**, **Saldo** y **Subtotal**.

### Detalle de cada fila

Al abrir una fila (un pedido o un grupo) aparece una línea por cada referencia, con: **Código**, **Referencia**, **Atributos**, **Bodega**, **Centro de costo**, **Cantidad pedida**, **Despachada**, **Saldo**, **Vr. unitario promedio**, **Subtotal**, **IVA** y **Total**.

En las vistas **Por cliente** y **Por referencia** el detalle también muestra el **Pedido** y si está **Congelado**.

> ℹ️ **Subtotal** es el valor de las líneas **sin IVA**. El **IVA** y el **Total** se muestran en el detalle y en el archivo de Excel.

---

## 🚦 Semáforo de entrega

En la columna **Estado de entrega** de la vista General verá un semáforo. Se calcula con la **fecha de hoy en Bogotá**, así que no depende de la hora de su equipo. Cada color va acompañado de un texto:

| Días para la entrega | Texto | Color |
|----------------------|-------|-------|
| Ya pasó la fecha | *Vencido por N día(s)* | Neutro (gris), con icono de error |
| 0 a 2 días | *Faltan N día(s)* | Rojo |
| 3 a 20 días | *Faltan N días* | Amarillo |
| Más de 20 días | *Faltan N días* | Verde |

- La fecha de entrega es la fecha del pedido más sus días de plazo. Si el pedido no tiene fecha de entrega, se usa la fecha del pedido.
- **Un pedido sin saldo no muestra semáforo**: ya está completo.

---

## 🔍 Cómo consultar

1. Elija la **Fecha inicial** y la **Fecha final**.
2. Si necesita ver también los pedidos sin saldo, encienda **Incluir saldo 0**.
3. Haga clic en **Consultar** y elija la **Vista del reporte**.

| Mensaje | Qué hacer |
|---------|-----------|
| *"El rango no puede superar 366 días."* | Acorte las fechas. |
| *"Revisa la fecha."* / *"Elige una fecha."* | Escriba una fecha válida en el campo indicado. |
| *"La fecha final no puede ser futura."* | Elija hoy o una fecha anterior. |
| *"No hay pedidos para los filtros elegidos."* | Cambie las fechas o encienda **Incluir saldo 0**. |
| *"No se pudo cargar el reporte."* | Pulse **Reintentar**. Sus filtros se conservan. |

---

## 📤 Exportar

Con el permiso **Exportar** puede descargar el reporte:

| Formato | Nombre del archivo | Qué trae |
|---------|--------------------|----------|
| **Excel** | `informe-pedidos_{desde}_{hasta}.xlsx` | Cuatro hojas: **Detalle**, **Por Pedido**, **Por Cliente** y **Por Referencia**, con el encabezado de la empresa y los filtros usados. |
| **PDF** | `informe-pedidos_{vista}_{desde}_{hasta}.pdf` | La **vista activa** (General, Por cliente o Por referencia), en hoja horizontal. Se abre en una pestaña nueva. |

Si el reporte es demasiado grande para descargarlo, el sistema lo indica con el número máximo de filas permitido. Acote el rango de fechas y vuelva a exportar.

---

## ❓ Preguntas frecuentes

**¿Por qué la cantidad despachada no coincide con la pantalla de Pedidos?**
Este reporte cuenta lo despachado por **facturas de venta** y por **despachos fuera de pedido**. Las **remisiones** no cuentan aquí, aunque sí aparezcan en la pantalla de Pedidos.

**¿Por qué no aparece un pedido que sí hice?**
Revise que la **fecha del pedido** esté dentro del rango (el filtro usa la fecha del pedido, no la de entrega). Si el pedido está anulado, no aparece.

**¿Por qué aparecen pedidos congelados?**
Los pedidos congelados sí se incluyen. La columna **Congelado** dice **Sí** para identificarlos.

**¿Por qué no veo pedidos con saldo cero?**
Están ocultos por defecto. Encienda **Incluir saldo 0** y consulte de nuevo.

**¿Por qué una fila no tiene semáforo?**
El semáforo aparece solo si el pedido tiene saldo pendiente.

**¿Qué es el Subtotal?**
Es el valor de las líneas sin IVA. El IVA y el Total aparecen en el detalle y en el Excel.

**¿Por qué no veo los pedidos de un tipo?**
Su usuario solo ve los tipos de pedido que le fueron autorizados. Pida la autorización a su administrador.

**¿Por qué no aparece el botón Exportar?**
Necesita el permiso **Exportar** sobre el reporte de pedidos.

---

## 📚 Relacionado

- [Pedidos](../movimientos/pedidos.md)
- [Reporte de remisiones](remisiones.md)
- [Ventas por cliente / detallado](ventas-por-cliente.md)
- [Manejo general de la información](../../Generales/manejo-general-informacion.md)
