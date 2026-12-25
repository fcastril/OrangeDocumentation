[Regresar a Talento Humano](readme.md)

---


# Prestaciones sociales

Esta pantalla (opción **114 · Prestaciones sociales**, en Talento Humano › Movimientos) sirve para **simular** cuánto corresponde pagar de prestaciones sociales a los empleados y, si lo necesita, **generar** esas cifras como novedades de un período abierto para que entren a la prenómina.

> **Generar novedades** solo aparece cuando la compañía lo tiene habilitado y usted tiene los permisos indicados más abajo. Si no lo ve, pida a un administrador que revise la configuración.

---

## Para qué sirve

- **Simular:** calcula, por concepto prestacional y por empleado, los días laborados, los días pagados, el promedio y el valor a pagar, con los totales por concepto y el total general.
- **Exportar:** guarda la simulación en Excel o PDF, con los mismos filtros.
- **Generar novedades:** crea un renglón de novedad de devengo por empleado y concepto en un período abierto. Después, esos renglones pasan a la prenómina y se pagan al acumularla.

La simulación **no guarda nada** y **no** liquida el contrato, no calcula retención en la fuente, no descuenta pagos anticipados y no genera asientos contables.

---

## Permisos

| Permiso | Qué permite |
|---|---|
| **Consultar** en Prestaciones sociales (114) | Ver la pantalla y simular. |
| **Exportar** en Prestaciones sociales (114) | Ver los botones **Exportar Excel** y **Exportar PDF**. |
| **Crear** en Prestaciones sociales (114) | Ver el botón **Generar novedades**. |
| **Crear** en Novedades (111) | Generar novedades (se requieren los dos permisos de Crear). |

Sin **Consultar**, la pantalla dice que no tiene permiso para ver las prestaciones sociales. Pida el permiso a un administrador.

---

## Pantalla principal

Al entrar, la pantalla muestra los filtros y el mensaje **«Elige los filtros y pulsa Simular»**. Por defecto se liquidan todos los conceptos prestacionales configurados y todos los empleados activos, del 1 de enero a hoy.

![Simulación: Inicial](recursos/img/prestaciones/01-inicial.png)

Según el permiso que tenga, verá:

- **Solo Consultar:** filtros, **Simular** y los resultados. No hay botones de exportar ni de generar.
- **Consultar y Exportar:** además, **Exportar Excel** y **Exportar PDF**.
- **Consultar, Crear en 114 y Crear en 111:** además, el bloque **Generar novedades**, cuando la compañía lo tiene habilitado y ya hay una simulación lista.

---

## Simular

Elija los filtros y pulse **Simular**. Para volver a los valores por defecto, pulse **Limpiar filtros**.

| Filtro | Qué hace |
|---|---|
| **Desde** y **Hasta** | Rango de fechas de la nómina acumulada. La fecha desde no puede ser posterior a la fecha hasta, y el rango no puede pasar de **24 meses**. |
| **Conceptos prestacionales** | Vacío = todos los configurados. Se pueden simular hasta **20** conceptos a la vez. |
| **Empleados** | Vacío = todos los empleados activos. Hasta **200** empleados. |
| **Base de días** | Cómo se cuentan los días: **Comercial 360** o **Calendario** (ver más abajo). |
| **Factor por novedad** | Multiplica los días a pagar. Por defecto es **1**. Debe ser mayor que 0 y no mayor que 1.000. |

![Simulación: ConFiltros](recursos/img/prestaciones/02-con-filtros.png)

![Estados: RangoInvalido](recursos/img/prestaciones/03-rango-invalido.png)

![Estados: FactorInvalido](recursos/img/prestaciones/04-factor-invalido.png)

### Base de días

La **base de días** define cómo se cuentan los días trabajados:

- **Comercial 360:** cada mes tiene 30 días. El día 31 y el último día de febrero cuentan como 30. Por ejemplo, del 11 al 31 de diciembre son **20 días**, y un semestre (1 de enero a 30 de junio) son **180 días**.
- **Calendario:** se cuentan los días reales del calendario. El mismo semestre son 181 días.

El valor por defecto sale del campo **«Días por año»** de la ficha de la empresa: si está en **360**, la base por defecto es **Comercial 360**; con cualquier otro valor (por ejemplo 365), es **Calendario**. Puede cambiarla para una simulación sin tocar la ficha. La pantalla muestra la base que usó en el resultado y en los archivos exportados.

![Simulación: Resultados](recursos/img/prestaciones/05-resultados.png)

---

## Cómo se calcula

1. **Días laborados:** se cuentan desde la **fecha de vinculación** del empleado, o desde el inicio del rango si entró antes, hasta el final del rango. Si el empleado entró después del rango, aparece con el error **«Vinculado después del rango»**.
2. **Promedio de lo acumulado:** con los renglones de nómina del rango que corresponden al concepto, el sistema calcula el **valor promedio por hora** (total devengado ÷ total de horas) y el **valor promedio por día** (promedio por hora × horas por día de la empresa).
3. **Empleado sin acumulados:** si el empleado **no tiene ningún acumulado** en el rango y tiene valor hora mayor que cero en su ficha, el promedio por hora es ese **valor hora**, y el promedio por día es **valor hora × horas por día de la empresa**. Si además le corresponde el **auxilio de transporte**, se suma el auxilio diario de la empresa con la misma regla de la prenómina. Los días siguen contando desde la vinculación.
   - Si tiene **algún** acumulado en el rango, aunque sea en cero horas, se aplica la regla normal y no se usa el valor hora.
   - Si la empresa no tiene horas por día configuradas, aparece el error **«La compañía no tiene horas por día»**.
4. **Días pagados:** `días a pagar de la configuración × factor × días laborados ÷ días completos` de la configuración.
5. **Valor a pagar:** `días pagados × promedio por día`, redondeado a **pesos enteros**.

**Ejemplo ficticio:** días completos 180, días a pagar 15, factor 1, días laborados 90 y promedio por día 100.000.
Días pagados = 15 × 1 × 90 ÷ 180 = **7,5**. Valor a pagar = 7,5 × 100.000 = **750.000**.

> La simulación sigue la configuración de cada concepto en la compañía. Los pagos anticipados y la retención en la fuente no se calculan aquí.

---

## Resultados

- **Tarjetas:** **Empleados liquidados** (cálculo correcto), **Con error** (no suman al total) y **Total a pagar** (suma de todos los conceptos).
- **Totales de la simulación:** el total **por concepto** y el **TOTAL GENERAL**. No incluyen a los empleados con error.
- **Liquidación por concepto y empleado:** una fila por concepto y empleado, con días laborados, días pagados, valor promedio por hora y por día, **valor a pagar** y **estado**.
- **Buscar por nombre o documento:** escriba al menos 2 letras.

![Simulación: Busqueda](recursos/img/prestaciones/06-busqueda.png)

---

## Errores por empleado

Cuando un empleado no se puede liquidar, aparece **con error** y su motivo. Ese empleado **no suma** al total, y la simulación **no muestra un total parcial**. Corrija el dato en su ficha o en la nómina y vuelva a simular.

| Motivo que muestra | Qué hacer |
|---|---|
| **Sin acumulados en el rango** | El empleado no tiene nómina acumulada en el rango, y no tiene valor hora para calcular. Revise las fechas o la ficha del empleado. |
| **Sin configuración del concepto** | El concepto no tiene configuración para la empresa. Ese concepto no se liquida. |
| **La compañía no tiene horas por día** | Falta configurar las horas por día de la empresa. |
| **Días completos en 0** | La configuración del concepto tiene cero días completos. |
| **Vinculado después del rango** | El empleado entró después de la fecha desde. Cambie el rango si corresponde. |

![Simulación: ErroresPorEmpleado](recursos/img/prestaciones/07-errores-por-empleado.png)

---

## Empleados excluidos

- **Retirados:** no entran a la simulación. La pantalla lo indica con el aviso «… empleados retirados quedaron fuera de la simulación.»
- **Inactivos elegidos:** si los elige en el filtro, quedan fuera y aparece el aviso «… empleados inactivos elegidos quedaron fuera de la simulación.»
- **Más de 20 conceptos:** se simulan los primeros 20 conceptos configurados y el aviso indica cuántos quedaron fuera. Elíjalos en el filtro para verlos.

![Simulación: RetiradosFuera](recursos/img/prestaciones/08-retirados-fuera.png)

---

## Exportar a Excel y PDF

Con el permiso **Exportar**, pulse **Exportar Excel** o **Exportar PDF**. El archivo sale con los **mismos filtros** de la simulación que está viendo, y con el encabezado y los totales de la pantalla, incluida la base de días. Mientras se genera, el botón dice **Generando el archivo…**.

- **Límites:** Excel hasta **20.000** filas; PDF hasta **4.000** filas. Si el resultado es mayor, la pantalla lo dice y sugiere acotar el rango, los conceptos o los empleados, o exportar a Excel.
- Si la exportación falla, aparece **«No pudimos generar el archivo. Intenta de nuevo.»**

![Exportar: ExcelListo](recursos/img/prestaciones/09-excel-listo.png)

![Exportar: PdfDemasiado](recursos/img/prestaciones/10-pdf-demasiado.png)

---

## Generar novedades

Generar convierte la simulación en **novedades de devengo** de un período abierto. Es la única parte de la pantalla que **escribe** datos y mueve dinero: revise bien antes de confirmar.

### Antes de empezar

Para ver el botón **Generar novedades…** necesita:

1. Que la compañía tenga **habilitada** la generación. Si no lo está, el botón no aparece y el servidor responde «Generar novedades no está habilitado en esta compañía.»
2. Permiso **Crear** en Prestaciones sociales (114) **y** **Crear** en Novedades (111).
3. Una **simulación ya hecha** con filas calculadas.
4. Un **período abierto** en Novedades. Si no hay ninguno, cree el período en Novedades y vuelva aquí.

### Paso a paso

1. Haga la simulación con los conceptos, empleados y base de días que quiere generar.
2. Pulse **Generar novedades…**. Se abre el diálogo **Generar novedades de prestaciones**.
3. Elija el **período** donde se crearán las novedades (se muestran el código y las fechas de cada período abierto).
4. Revise la tabla **Líneas a generar**: una línea por empleado y concepto, con el **valor calculado** y el **valor a pagar**.
5. Si necesita **ajustar** un valor, escríbalo en **Valor a pagar** y escriba el **motivo del ajuste** (entre 3 y 200 caracteres). Sin motivo no se puede avanzar.
6. Si **no** quiere generar una línea, quite su marca en **Incluir**. El botón **Incluir todas las líneas** las marca otra vez.
7. Pulse **Revisar y confirmar**. Los totales muestran **Calculado**, **Ajustes** y **A pagar**.
8. Pulse **Sí, generar** en la confirmación. Para cambiar algo, pulse **Volver a revisar**.

![Generar: BloqueVisible](recursos/img/prestaciones/14-generar-boton.png)

![Generar: Dialogo](recursos/img/prestaciones/15-dialogo.png)

![Generar: ConAjuste](recursos/img/prestaciones/16-ajuste-con-motivo.png)

![Generar: Confirmacion](recursos/img/prestaciones/19-confirmacion.png)

### Ajustes y exclusiones

- Un **ajuste** cambia el valor de una línea y **siempre** pide motivo. El motivo queda en la bitácora de la generación.
- Una línea con valor **cero** no se puede generar: quítela o ajuste su valor.
- Los **empleados con error** en el cálculo no entran en la tabla. Aparecen aparte, en **No se pueden incluir**. Corrija el dato y vuelva a simular para incluirlos.

![Generar: AjusteSinMotivo](recursos/img/prestaciones/17-ajuste-sin-motivo.png)

![Generar: EmpleadosConError](recursos/img/prestaciones/18-empleados-con-error.png)

### Todo o nada, sin duplicados

- Si algo falla a mitad de la escritura, **no se crea ningún renglón**. Verá «No se pudo generar. No se creó ningún renglón.»
- Si ya existe una novedad del **mismo concepto y el mismo empleado** en el período, **no se genera nada** de la operación y aparece «Ya existen novedades de estos empleados y conceptos». No se duplican ni se reemplazan: corríjalas desde **Novedades** o quite esas líneas y vuelva a generar.
- Un doble clic o un reintento no duplica nada. Después de un éxito, el botón se oculta hasta que vuelva a simular.

![Generar: YaGenerada](recursos/img/prestaciones/22-ya-generada.png)

![Generar: Fallo](recursos/img/prestaciones/23-fallo.png)

### Si el cálculo cambió

El servidor vuelve a calcular antes de generar. Si el resultado es distinto del que usted revisó (por ejemplo, porque cambió una configuración o un acumulado), **no genera nada** y dice: «El cálculo cambió desde que lo viste. Vuelve a simular antes de generar.» Pulse **Recalcular**, revise de nuevo y confirme.

![Generar: CalculoCambio](recursos/img/prestaciones/21-calculo-cambio.png)

### Período no válido

- Si el período ya fue **acumulado**, la pantalla dice: «Ese período ya fue acumulado. Elige otro período abierto.»
- No se generan novedades en un período **extra**.

![Generar: SinPeriodo](recursos/img/prestaciones/24-sin-periodo.png)

### Ensayo

La compañía puede tener un modo de **ensayo** que prueba la generación y **revierte** todo, sin dejar renglones. Lo usa el equipo de implantación en compañías de prueba; en una compañía normal no lo verá.

### Dónde queda la trazabilidad

- **Bitácora:** queda la entrada **«Generación de prestaciones»**, con la relación entre el cálculo, las novedades y el período. Guarda identificadores y valores, **no** nombres ni documentos de los empleados.
- **Novedades:** los renglones aparecen en el período elegido. Si la pantalla de Novedades está abierta en ese período, se actualiza sola.
- **Prenómina:** las novedades entran a la prenómina del período y se pagan al acumularla. Desde ese momento, corregirlas se hace en Novedades y en la prenómina, no aquí.

![Generar: GenerarOk](recursos/img/prestaciones/20-generado-ok.png)

En el mensaje de éxito puede pulsar **Ver en Novedades** para revisar los renglones creados. Si hubo ajustes, el mensaje indica cuántas líneas tienen ajuste.

---

## Mensajes de vacío y error

| Mensaje | Qué significa y qué hacer |
|---|---|
| **No hay nada que liquidar con estos filtros** | Pruebe otro rango o quite algún filtro. Revise que los conceptos tengan configuración y que los empleados tengan acumulados en el rango. |
| **No pudimos calcular la simulación** | Ocurrió un problema. Sus filtros se conservan; pulse **Reintentar**. |
| **La fecha desde no puede ser posterior a la fecha hasta.** | Corrija las fechas. |
| **El factor debe ser un número mayor que 0.** | Corrija el factor. |
| **El rango no puede pasar de 24 meses.** | Acorte el rango. |
| **No tiene permiso para ver las prestaciones sociales** | Pida el permiso de consulta a un administrador. |
| **Requiere permiso de crear en Prestaciones y en Novedades** | Pida los permisos de crear a un administrador. |
| **Elige un período abierto** | Seleccione un período en el diálogo. |
| **No hay períodos abiertos** | Cree un período en Novedades. |
| **Corrige primero los empleados con error** | Los empleados con error no se generan. Corrija el dato y vuelva a simular. |
| **Una línea quedó en cero** | Quite la línea o ajuste su valor. |
| **Todo ajuste necesita un motivo** | Escriba el motivo del ajuste de esa línea. |
| **No hay conexión con el servidor** | No se creó ninguna novedad. Inténtelo de nuevo. |
| **Código de seguimiento** | Si lo pide soporte, indique el código que aparece bajo el mensaje de error. |

![Estados: Vacio](recursos/img/prestaciones/11-vacio.png)

![Estados: ErrorDeCarga](recursos/img/prestaciones/12-error-de-carga.png)

![Estados: SinPermiso](recursos/img/prestaciones/13-sin-permiso.png)

---

## Preguntas frecuentes

**¿Por qué la simulación no guarda nada?**
Es solo de consulta. Para crear novedades use **Generar novedades**, con los permisos y la configuración indicados.

**¿Qué cambia si pongo la base de días en Calendario?**
Los días laborados se cuentan con los días reales del calendario, en lugar de meses de 30 días. El valor a pagar cambia según esa cuenta.

**¿Por qué aparece un empleado con error y no suma al total?**
Porque no se puede liquidar con los datos actuales. Revise el motivo que muestra la fila; el empleado no suma hasta que el dato esté corregido.

**¿Por qué no veo a un empleado retirado?**
Los retirados quedan fuera de la simulación, y la pantalla lo indica con un aviso.

**¿Puedo cambiar un valor antes de generar?**
Sí, en el diálogo, con un motivo. Ese valor queda como ajuste en la bitácora. Después de generar, los cambios se hacen en Novedades.

**¿Puedo generar dos veces lo mismo?**
No. Si ya existe una novedad del mismo concepto y empleado en el período, no se genera nada.

**¿Qué pasa si cambió un acumulado después de simular?**
Al generar, el sistema vuelve a calcular. Si el resultado cambió, no genera y le pide recalcular.

**¿Por qué «Generar novedades» no aparece?**
Revise que tenga los permisos de crear en Prestaciones sociales y en Novedades, y que la compañía tenga habilitada la generación.

**¿Qué no incluye la simulación ni la generación?**
Pagos anticipados, retención en la fuente, liquidación del contrato y asientos contables.

---

[Volver al índice de Recursos humanos](readme.md)
