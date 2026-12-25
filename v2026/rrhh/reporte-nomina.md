[Regresar a Talento Humano](readme.md)

---


# Reporte de nómina

> **Pantalla aún no habilitada.** Este manual describe cómo va a funcionar la pantalla cuando la empresa la habilite.



---

## Para qué sirve

El Reporte de nómina le permite **revisar lo que se ha pagado** en uno o varios períodos: por empleado, por centro de costo, por turno y en total. Solo muestra **períodos acumulados**. El reporte **no cambia nada**: no guarda, no acumula y no modifica la nómina.

## Permisos

- **Consultar** (opción 227): ve el reporte, los totales y el detalle. Sin este permiso, la pantalla dice que no tiene permiso; pida el permiso a un administrador.
- **Exportar** (opción 227): ve los botones **Exportar Excel** y **Exportar PDF**. Sin este permiso no aparecen, y el sistema tampoco entrega el archivo.

## Filtros

Primero elija el rango de fechas y después pulse **Consultar**.

- **Desde** y **Hasta** son **obligatorios**. La fecha desde no puede ser posterior a la fecha hasta.
- **El rango no puede pasar de 24 meses.** Si lo supera, el campo marca el error.
- **Períodos, Empleados, Centros de costo y Turnos:** elija uno o varios. Si no elige ninguno, entran todos.

Cada elección queda como una etiqueta bajo los filtros, y puede quitarla con su **x**. **Limpiar filtros** deja solo las fechas. Si falta una fecha o el rango no es válido, la pantalla no consulta y marca el campo.

![Consulta: Inicial](recursos/img/reporte-nomina/01-inicial.png)

![Consulta: ConFiltros](recursos/img/reporte-nomina/02-con-filtros.png)

![Estados: RangoMayor24Meses](recursos/img/reporte-nomina/03-rango-mayor-24-meses.png)


## Vista detallada y resumida

En **Tipo de reporte** elija:

- **Detallado:** una fila por renglón de nómina: período, empleado, documento, turno, centro de costo, concepto, naturaleza (**Devengado**, **Deducción** o **Informativo**), horas y valor. Las deducciones salen en negativo.
- **Resumido:** una fila por empleado y período, con devengados, deducciones y por pagar.

En **Orden** elija **Período - Empleado** o **Empleado - Período**.

![Consulta: Detallado](recursos/img/reporte-nomina/04-detallado.png)

![Consulta: Resumido](recursos/img/reporte-nomina/05-resumido.png)


Para buscar en el detalle, escriba al menos 2 letras del **nombre o documento**. **Limpiar búsqueda** la quita.

![Consulta: Busqueda](recursos/img/reporte-nomina/06-busqueda.png)


## Totales

Arriba aparecen cinco tarjetas: **Renglones**, **Empleados**, **Devengados**, **Deducciones** y **Por pagar** (devengados menos deducciones). Debajo están los totales **por período**, **por centro de costo** y **por turno**, con el **TOTAL GENERAL**. Se calculan sobre **todo el filtro**, no sobre la página que ve.

## Exportar a Excel y PDF

Con el permiso **Exportar**, pulse **Exportar Excel** o **Exportar PDF**. El archivo sale con los mismos filtros y con el encabezado de la empresa (nombre, NIT, filtros, usuario y fecha). Mientras se genera, el botón dice **Generando el archivo…**.

- Si el resultado es demasiado grande, el sistema lo dice: «El resultado tiene … filas y el máximo para Excel es 50.000. Acota el rango o los filtros.» El PDF admite hasta 4.000 filas; en ese caso el mensaje sugiere **exportar a Excel**.
- Si la exportación falla: «No pudimos generar el archivo. Intenta de nuevo.»

![Exportar: ExcelListo](recursos/img/reporte-nomina/07-excel-listo.png)

![Exportar: PdfDemasiado](recursos/img/reporte-nomina/08-pdf-demasiado.png)


## Mensajes de vacío y error

- **No hay nómina acumulada con estos filtros:** pruebe con otro rango o quite algún filtro. Solo aparecen los períodos ya acumulados.
- **No pudimos consultar la nómina:** ocurrió un problema. Sus filtros se conservan; pulse **Reintentar**.
- **No tiene permiso para ver el reporte de nómina:** pida el permiso de consulta a un administrador.

![Estados: Vacio](recursos/img/reporte-nomina/09-vacio.png)

![Estados: ErrorDeCarga](recursos/img/reporte-nomina/10-error-de-carga.png)

![Estados: SinPermiso](recursos/img/reporte-nomina/11-sin-permiso.png)


---

## Preguntas frecuentes

**¿Por qué no aparece un período que sí se pagó?**
Solo aparecen los períodos acumulados. Si el período sigue abierto, no entra al reporte.

**¿Por qué el botón de exportar no aparece?**
Necesita el permiso **Exportar** de la opción 227.

---

[Volver al índice de Recursos humanos](readme.md)
