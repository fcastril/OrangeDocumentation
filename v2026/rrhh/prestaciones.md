[Regresar a Talento Humano](readme.md)

---


# Prestaciones sociales (simulación)

> **«Generar novedades» aún no está disponible.** Por ahora la pantalla solo simula; no crea novedades ni guarda nada.


---

## Para qué sirve

La simulación calcula **cuánto corresponde** pagar de prestaciones sociales a los empleados, por concepto, según la configuración de la compañía. Sirve para revisar cifras antes de decidir.

La simulación es de **solo lectura**: no guarda nada, no genera novedades, no liquida el contrato, no calcula retención en la fuente ni pagos anticipados, y no genera asientos.

## Permisos

- **Consultar** (opción 114): puede simular y ver los resultados.
- **Exportar** (opción 114): ve los botones **Exportar Excel** y **Exportar PDF**. Sin este permiso no aparecen.
- Sin **Consultar**, la pantalla dice que no tiene permiso. Pida el permiso a un administrador.

## Filtros

Elija los filtros y pulse **Simular**.

- **Desde** y **Hasta** (la fecha desde no puede ser posterior a la hasta). El rango no puede pasar de **24 meses**.
- **Conceptos prestacionales:** vacío = todos los configurados. Se pueden simular hasta 20 conceptos a la vez.
- **Empleados:** vacío = todos los empleados activos. Hasta 200 empleados.
- **Factor por novedad:** multiplica los días a pagar. Por defecto es **1**. Debe ser un número mayor que 0 y no mayor que 1.000.

Por defecto se liquidan todos los conceptos configurados y todos los empleados activos, del 1 de enero a hoy.

![Simulación: Inicial](recursos/img/prestaciones/01-inicial.png)

![Simulación: ConFiltros](recursos/img/prestaciones/02-con-filtros.png)

![Estados: RangoInvalido](recursos/img/prestaciones/03-rango-invalido.png)

![Estados: FactorInvalido](recursos/img/prestaciones/04-factor-invalido.png)


## Cómo leer el resultado

- **Tarjetas:** **Empleados liquidados** (con cálculo correcto), **Con error** (no suman al total) y **Total a pagar** (suma de todos los conceptos).
- **Totales de la simulación:** el total **por concepto** y el **TOTAL GENERAL**. No incluyen a los empleados con error.
- **Liquidación por concepto y empleado:** una fila por concepto y empleado, con días laborados, días pagados, valor promedio por hora y por día, **valor a pagar** y **estado**.
- **Buscar por nombre o documento:** escriba al menos 2 letras.

La simulación se calcula con los días calendario y con el promedio de lo acumulado en el rango. Los valores a pagar salen en pesos enteros.

![Simulación: Resultados](recursos/img/prestaciones/05-resultados.png)

![Simulación: Busqueda](recursos/img/prestaciones/06-busqueda.png)


## Errores por empleado

Cuando un empleado no se puede liquidar, aparece **con error** y su motivo. Ese empleado **no suma** al total, y la simulación no muestra un total parcial. Corrija el dato y vuelva a simular.

- **Sin acumulados en el rango:** no tiene nómina acumulada en el rango elegido.
- **Sin configuración del concepto:** el concepto no tiene configuración para la empresa. Ese concepto no se liquida.
- **La compañía no tiene horas por día:** falta configurar las horas por día de la empresa.
- **Días completos en 0:** el cálculo de días completos dio cero.
- **Vinculado después del rango:** el empleado entró después del rango elegido.

![Simulación: ErroresPorEmpleado](recursos/img/prestaciones/07-errores-por-empleado.png)


## Empleados excluidos

- **Retirados:** no entran a la simulación. Aparece el aviso: «… empleados retirados quedaron fuera de la simulación.»
- **Inactivos elegidos:** si los elige en el filtro, quedan fuera y aparece el aviso: «… empleados inactivos elegidos quedaron fuera de la simulación.»
- **Más de 20 conceptos:** se simulan los primeros 20 conceptos configurados. El aviso indica cuántos quedaron fuera; elíjalos en el filtro para verlos.

![Simulación: RetiradosFuera](recursos/img/prestaciones/08-retirados-fuera.png)


## Límites

- Rango máximo de **24 meses**.
- Hasta **20 conceptos** y **200 empleados** por simulación.
- Excel: hasta **20.000 filas**. PDF: hasta **4.000 filas**.
- Si el resultado es mayor, la pantalla dice: «El resultado tiene … filas y el máximo es …. Acota el rango, los conceptos o los empleados.»

## Exportar a Excel y PDF

Con el permiso **Exportar**, pulse **Exportar Excel** o **Exportar PDF**. El archivo sale con los mismos filtros de la simulación. Mientras se genera, el botón dice **Generando el archivo…**.

- Si el resultado es demasiado grande para el formato, la pantalla lo dice y sugiere acotar los filtros o exportar a Excel.
- Si la exportación falla: «No pudimos generar el archivo. Intenta de nuevo.»

![Exportar: ExcelListo](recursos/img/prestaciones/09-excel-listo.png)

![Exportar: PdfDemasiado](recursos/img/prestaciones/10-pdf-demasiado.png)


## Mensajes de vacío y error

- **No hay nada que liquidar con estos filtros:** pruebe con otro rango o quite algún filtro.
- **No pudimos calcular la simulación:** ocurrió un problema. Sus filtros se conservan; pulse **Reintentar**.
- **La fecha desde no puede ser posterior a la fecha hasta.** / **El factor debe ser un número mayor que 0.**: corrija el campo marcado.
- **No tiene permiso para ver las prestaciones sociales:** pida el permiso de consulta a un administrador.

![Estados: Vacio](recursos/img/prestaciones/11-vacio.png)

![Estados: ErrorDeCarga](recursos/img/prestaciones/12-error-de-carga.png)

![Estados: SinPermiso](recursos/img/prestaciones/13-sin-permiso.png)


---

## Preguntas frecuentes

**¿Por qué la simulación no guarda nada?**
Es solo lectura. Por ahora no crea novedades ni registra pagos.

**¿Por qué «Generar novedades» no aparece?**
Aún no está disponible. Esta pantalla solo simula.

**¿Por qué un empleado aparece con error y no suma al total?**
Porque no se puede liquidar con los datos actuales. Revise el motivo que muestra la fila.

**¿Por qué no veo a un empleado retirado?**
Los retirados quedan fuera de la simulación, y la pantalla lo indica con un aviso.

**¿Qué no incluye la simulación?**
Pagos anticipados, retención en la fuente y liquidación del contrato.

---

[Volver al índice de Recursos humanos](readme.md)
