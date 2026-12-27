[Regresar a Ventas](../readme.md)

---

# 📦 Reporte de remisiones

![Static Badge](https://img.shields.io/badge/Tipo-Consulta-red)
![Static Badge](https://img.shields.io/badge/Module-Ventas-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Consultas-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Remisiones-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## 📋 Descripción

El **reporte de remisiones** muestra lo despachado en un rango de fechas, agrupado por **tipo de movimiento**. Cada tipo tiene sus remisiones, un subtotal y, al final, un **total general**.

Es una pantalla de **consulta**: no crea, no edita, no anula ni elimina nada. Los totales son los del **filtro completo**, no solo los de la página que está viendo.

Quién la usa:

- **Analista de ventas**: revisa qué remisiones se emitieron en un periodo y de qué tipo.
- **Jefe comercial**: consulta lo despachado a un cliente o a varios.
- **Gerencia**: consulta los totales y descarga el reporte en Excel o PDF.

> 📘 Para el uso general de tablas (orden, búsqueda y paginación) vea [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> 💡 Las **remisiones aparecen en positivo**. Esto no cambia el valor del documento: solo es la forma de mostrarlo en este reporte.

> ⚠️ Los documentos **anulados no aparecen** ni suman.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Ventas**.
2. Abra el grupo de **consultas y reportes**.
3. Haga clic en **Reporte de Remisiones**.

Para ver la pantalla necesita el permiso **Consultar** sobre la opción del reporte de remisiones. Para descargar archivos necesita además el permiso **Exportar** sobre la misma opción. Si no tiene el permiso de consulta, la pantalla muestra *"No tienes acceso a este reporte"* y no hace ninguna consulta.

---

## 🖥️ Pantalla principal

Al entrar, la pantalla muestra solo los filtros y el mensaje **Elige el rango y pulsa Consultar**. No se consulta nada hasta que pulse **Consultar**.

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral, sin salir de la pantalla. |
| **Fecha inicial** y **Fecha final** | Rango de fechas. Por defecto es el último mes. El rango **no puede superar 31 días**. |
| **Clientes** | Muestra las remisiones solo de los clientes que elija. Puede elegir varios (hasta 50). Si lo deja vacío, aparecen los clientes de todas las remisiones del rango. Busque por código o nombre. |
| **Tipos de movimiento** | Limita el reporte a los tipos que elija. Es **opcional**: si lo deja vacío, aparecen **todos los tipos de remisión a los que tiene acceso**. |
| **Centro de costo** y **Bodega** | Filtros adicionales del reporte. Vacío significa todos. |
| **Consultar** | Ejecuta el reporte con los filtros elegidos. |
| **Buscar** | Filtra las filas que ya están en pantalla. |
| **Exportar Excel** y **Exportar PDF** | Descargan el reporte con los mismos filtros. Solo aparecen si tiene el permiso **Exportar**. |

El reporte muestra, por cada tipo de movimiento, sus documentos con las columnas del reporte común de movimientos por tipo. Al final de cada tipo está su **subtotal** y al final de todo, el **total general**.

Si no tiene ningún tipo de movimiento autorizado, verá **No tienes tipos de movimiento autorizados**. Pida a un administrador que le autorice los tipos de remisión.

---

## 🔍 Cómo consultar

1. Elija la **Fecha inicial** y la **Fecha final**.
2. Si lo necesita, elija **Clientes** y **Tipos de movimiento**.
3. Haga clic en **Consultar**.

| Mensaje | Qué hacer |
|---------|-----------|
| *"El rango no puede superar 31 días."* | Acorte las fechas. |
| *"Revisa la fecha."* / *"Elige una fecha."* | Escriba una fecha válida en el campo indicado. |
| *"Alguno de los clientes elegidos no está disponible."* | Quite ese cliente de la lista y vuelva a elegir. |
| *"El tipo de movimiento elegido no está disponible."* | Ese tipo no está autorizado para su usuario. Elija otro o déjelo vacío. |
| *"No se pudo cargar el reporte."* | Pulse **Reintentar**. Sus filtros se conservan. |

---

## ➖ Cómo se leen las cifras

- Las remisiones se muestran **en positivo**, aunque en el sistema el movimiento de salida tenga signo contrario.
- Los **subtotales** suman las remisiones de cada tipo.
- El **total general** suma todos los tipos del filtro completo, no solo la página visible.
- Los documentos **anulados** no aparecen y no suman.

---

## 📤 Exportar

Con el permiso **Exportar** puede descargar el reporte:

| Formato | Nombre del archivo | Qué trae |
|---------|--------------------|----------|
| **Excel** | `movimientos-por-tipo-remisiones_{desde}_{hasta}.xlsx` | El reporte con los filtros aplicados. |
| **PDF** | `movimientos-por-tipo-remisiones_{desde}_{hasta}.pdf` | Se abre en una pestaña nueva, con los mismos filtros. |

Si el reporte es demasiado grande para descargarlo, el sistema lo indica con el número máximo de filas permitido. Acote el rango de fechas, los clientes o los tipos y vuelva a exportar.

---

## 🔐 Permisos

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla y ejecutar **Consultar**. |
| Exportar | **Exportar Excel** y **Exportar PDF**. |

Los tipos de movimiento que aparecen son solo los que el administrador le autorizó. Si pide un tipo que no tiene autorizado, la consulta no lo incluye.

---

## ❓ Preguntas frecuentes

**¿Por qué no veo algún tipo de remisión?**
Su usuario solo ve los tipos de movimiento que le fueron autorizados. Pida a su administrador la autorización si lo necesita.

**¿Por qué una remisión que sí existe no aparece?**
Puede estar anulada (las anuladas no aparecen), estar fuera de las fechas elegidas o no pertenecer a los clientes que filtró.

**¿Por qué no puedo consultar más de 31 días?**
El reporte está limitado a 31 días para mantener la consulta rápida. Haga varias consultas con rangos más cortos.

**¿Por qué las remisiones aparecen en positivo?**
El reporte las muestra en positivo para leerlas como cifras de despacho. El valor del documento no cambia.

**¿Por qué no aparece el botón Exportar?**
Necesita el permiso **Exportar** sobre el reporte de remisiones.

**¿Qué pasa si no elijo ningún tipo?**
Aparecen todos los tipos de remisión a los que tiene acceso.

---

## 📚 Relacionado

- [Remisiones](../movimientos/remisiones.md)
- [Reporte de pedidos](pedidos.md)
- [Ventas por cliente / detallado](ventas-por-cliente.md)
- [Manejo general de la información](../../Generales/manejo-general-informacion.md)
