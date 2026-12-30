[Regresar a Talento Humano](readme.md)

---

# REPORTE DE VACACIONES

## Qué es

El reporte de vacaciones muestra qué empleados tienen **vacaciones pendientes**, cuántos días llevan desde su causación y cuántos días les faltan por disfrutar. Está en la opción 281 (Reporte de vacaciones), dentro de **Consultas** de Talento Humano.

Es una consulta: no cambia vacaciones ni novedades. Puede descargar el listado en **Excel** o en **PDF**.

Las mismas filas aparecen en el panel **Vacaciones pendientes** de la opción [Vacaciones](vacaciones.md).

### Qué ve cada permiso

- **Consultar:** ve el reporte, siempre que sea administrador de Talento Humano.
- **Exportar:** ve los botones **Exportar Excel** y **Exportar PDF**.

Solo un **administrador de Talento Humano** (quien puede actualizar la opción Empleados) ve las filas. Los demás usuarios ven la lista vacía con el aviso *Solo un administrador de Talento Humano puede ver quién tiene vacaciones pendientes.*

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Pantalla principal

Arriba aparecen el título **Reporte de vacaciones**, los botones **Exportar Excel** y **Exportar PDF** (con permiso de exportar) y el buscador, que encuentra por nombre o documento.

Columnas del reporte:

| Columna | Qué muestra |
|---------|-------------|
| Documento | El documento del empleado. |
| Nombre | El nombre del empleado. |
| Fecha de causación | La fecha desde la que se causan las vacaciones. |
| Período causado | El período de vacaciones que se causó. |
| Días desde causación | Los días transcurridos desde la causación. |
| Días pendientes | Los días que faltan por disfrutar. |

![Reporte](recursos/img/vacaciones/reporte-01-reporte.png)

Si no hay empleados con vacaciones pendientes, la pantalla dice *Nadie tiene vacaciones pendientes* y explica que los empleados activos están al día. Si la carga falla, aparece *No fue posible cargar la información* con el botón **Actualizar**.

---

## Exportar a Excel o PDF

1. Use el buscador si quiere limitar el listado por nombre o documento.
2. Pulse **Exportar Excel** o **Exportar PDF**.
3. Aparece el aviso *Se generó el archivo {archivo}.* con el nombre del archivo.

El archivo lleva las mismas filas que ve en pantalla, con la búsqueda que tenga aplicada en ese momento. El PDF se abre en una pestaña nueva; el Excel se descarga.

Los botones de exportar quedan deshabilitados si el listado no tiene filas.

Si el listado es demasiado grande, el sistema no exporta y dice *Son demasiadas filas para exportar. Usa la búsqueda para reducirlas.* Si el archivo no se puede generar, aparece *No fue posible generar el archivo. Inténtalo de nuevo.*

![Exportar](recursos/img/vacaciones/reporte-02-exportar.png)

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario registra, cambia o elimina vacaciones. Si cambia el listado mientras lo revisa, verá el aviso *Otra persona actualizó la lista.* y las filas se refrescan.

---

## Preguntas frecuentes

**¿Por qué no veo ninguna fila?**
Solo un administrador de Talento Humano ve el reporte. Si lo es y aun así no ve filas, puede que todos los empleados activos estén al día.

**¿Por qué no aparecen los botones de exportar?**
Su usuario no tiene el permiso de exportar en esta opción, o el listado no tiene filas.

**¿El reporte cambia las vacaciones o las novedades?**
No. Es solo una consulta.

**¿Por qué el Excel no tiene todas las personas?**
El archivo sale con las filas que tiene el listado en pantalla. Si aplicó una búsqueda, el archivo tiene solo esas filas.

**¿Dónde encuentro el detalle de cada vacación?**
En [Vacaciones](vacaciones.md).

---

[Regresar a Talento Humano](readme.md)
