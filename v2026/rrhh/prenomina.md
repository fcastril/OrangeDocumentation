[Regresar a Talento Humano](readme.md)

---

# Prenómina

La Prenómina es la pantalla para **revisar la nómina de un período antes de pagarla**. Muestra, empleado por empleado, qué datos entran al período, quién quedó fuera, cuánto resultaría que se pague (una simulación) y, cuando el período ya está liquidado, lo que se acumuló.

La Prenómina **no guarda ni acumula nada**. Desde esta pantalla no se cierra el período ni se contabiliza. Para guardar y acumular la nómina, siga usando el sistema anterior. Los períodos se crean en **Novedades** (opción 111), y las novedades que cambie desde la Prenómina se guardan en esa misma opción.

Está en **Talento Humano › Movimientos › Prenómina** (opción 113, Pre-Nómina). Para las novedades, consulte [Novedades](novedades.md). Para los datos de cada empleado, consulte [Empleados](empleados.md).

### Qué ve cada permiso

- **Consultar:** ve la lista de períodos, cada período con sus pestañas, el cálculo (cuando lo pide), el acumulado, los no incluidos y las colillas en PDF.
- **Exportar:** ve el botón **Exportar**, que descarga a Excel los datos del período.
- **Actualizar:** puede enviar colillas por correo y, junto con el permiso de la opción 111, cambiar novedades desde la Prenómina (ver más abajo).
- Sin **Consultar** la opción no aparece en el menú. Si entra por dirección directa, la pantalla dice que no tiene permiso.

Para cambiar novedades desde la Prenómina necesita **dos** permisos: **Actualizar** en la Prenómina y el permiso de la opción Novedades que corresponda (**Crear** para agregar, **Actualizar** para editar, **Eliminar** para borrar).

### Pantalla principal (lista de períodos)

Arriba aparecen el título **Prenómina**, el buscador y el filtro **Todos / Abiertos / Acumulados**. El filtro y la búsqueda quedan en la dirección de la página, así que puede recargarla o compartir la vista sin perderlas. La búsqueda no distingue mayúsculas ni tildes. Al abrir un período, la pantalla vuelve a ese mismo período si recarga la página o la abre en otra pestaña.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Código | El código del período. |
| Descripción | El nombre del período. |
| Fecha inicial, Fecha final, Fecha contable | Las fechas del período. |
| Extra, Liquidación | **Sí** o **No**. |
| Nómina electrónica | **Sí** o **No**. |
| Estado | **Abierto** o **Acumulado**, siempre con texto. |

El listado no muestra importes. Los períodos aparecen con el de fecha final más reciente primero.

![Prenómina: Listado](recursos/img/prenomina/01-listado.png)


Si no hay períodos, la pantalla dice que los períodos se crean en Novedades. Si el filtro no encuentra nada, lo indica. Si la carga falla, aparece el botón **Reintentar**.

Al abrir un período se ven sus pestañas: **Datos del período**, **No incluidos**, **Alertas**, **Calcular** y **Acumulado**.

### Datos del período

Antes se llamaba **Insumos**. Es la pestaña que muestra **qué datos entran al período** de cada empleado: su valor hora, su turno, sus novedades y sus conceptos permanentes. No calcula ningún pago.

Arriba hay un resumen con cuatro contadores: **Empleados incluidos**, **No incluidos**, **Con alertas** y **Datos incompletos**. Debajo, una línea le dice si los datos están completos (puede calcular) o si hay datos incompletos que conviene corregir antes de calcular.

Para revisar primero los casos importantes:

- El aviso **«N empleados requieren revisión»** trae el botón **Siguiente caso a revisar**, que abre el siguiente empleado sin revisar y vuelve al principio cuando llega al final.
- **Ver solo con alertas** deja solo los empleados que requieren revisión.
- Los filtros **Todos · Con alertas · Datos incompletos · No incluidos** se pueden combinar con el buscador (por nombre o documento).

Cada empleado es una fila con su nombre y documento, su valor hora, su turno, el número de novedades y de conceptos permanentes, y su estado con icono y texto:

- **Datos completos**: no hay nada que hacer.
- **Datos incompletos**: faltan datos, por ejemplo, el turno, el valor hora, la EPS, la pensión o la cuenta por pagar. Corrija el dato en Empleados.
- **Para revisar**: hay algo que conviene confirmar, por ejemplo un concepto permanente que empieza a descontar después del período, o un ingreso o retiro dentro del período.

En cada caso aparece la lista de motivos en texto. Al desplegar el empleado ve, en lenguaje claro, **Qué revisar** (cada hallazgo con lo que debe hacer), **Pago y jornada**, **Vinculación**, **Seguridad social y pagos**, **Novedades del período** y **Conceptos permanentes**.

La casilla **Revisado** le sirve para marcar los casos que ya revisó. La marca se guarda solo en este navegador, mientras tenga abierta esa pestaña; no la ven otros usuarios.

![Prenómina: Datos del período](recursos/img/prenomina/02-datos.png)


![Prenómina: Datos del período, detalle desplegado](recursos/img/prenomina/03-detalle-con-permanentes.png)


![Prenómina: Datos del período, solo con alertas](recursos/img/prenomina/04-solo-con-alertas.png)


Si el período es **Extra**, la pantalla no muestra permanentes y avisa que los períodos Extra no se calculan en esta versión. Si el período ya está acumulado, la pantalla avisa que el saldo de los permanentes ya incluye lo acumulado en ese período.

### Calcular

**Calcular** es una **simulación**: muestra cuánto resultaría para cada empleado con los datos de hoy. No guarda nada, no acumula y no cambia la nómina. Aparece el aviso permanente **«Simulación: no guarda ni acumula»**.

La pantalla no calcula al abrirse. Pulse **Calcular** cuando quiera revisar; **Calcular de nuevo** vuelve a hacerlo con los datos actuales.

Al terminar, la pantalla responde en orden: ¿cuánto se paga, a quién y qué está mal?

- **Resumen:** el **Neto a pagar** en grande, el devengado y las deducciones, y cuántos empleados están listos. Indica si las cifras **cuadran** (devengado menos deducciones es igual al neto, y la suma de los empleados es el total). Si no cuadran, lo dice con cuántas diferencias.
- **Excepciones primero:** si hay empleados que requieren revisión, el aviso trae **Siguiente caso a revisar** y **Ver solo los que requieren revisión**.
- **Lista por empleado:** documento, nombre, devengado, deducciones, neto y estado (**Sin problemas**, **Con error**, **No acumulable**). Puede buscar, filtrar con **Solo con problemas** o **Con avisos**, y usar la **Vista compacta**.

Al desplegar un empleado ve el desglose en orden contable: **Devengado**, **Deducciones**, **Informativos** (no suman ni restan) y **Neto a pagar**, con el valor hora, el turno y el centro de costos. Cada renglón muestra su tipo, sus horas, su valor y, en los permanentes, su saldo.

Cuando un renglón trae su explicación, la pantalla muestra **Cómo se calculó** (base por porcentaje igual a valor), el **tope** aplicado y de dónde viene el renglón (un turno, una incapacidad, una novedad o un concepto permanente).

**Avisos de defectos del sistema anterior:** algunos cálculos del sistema anterior tienen comportamientos que V2026 **repite a propósito**, para que las cifras coincidan con las de la nómina que hoy se acumula. Cuando aplica, el renglón muestra el aviso **«Se calcula igual que en el sistema anterior, para que las cifras coincidan.»**. Ese aviso no es un error y no cuenta como **Con avisos**. Cambiar uno de esos cálculos requiere la aprobación del contador de la empresa.

Un empleado con datos incompletos (por ejemplo, sin concepto de EPS) aparece como **Con error**, con la lista de **Por corregir**. Ese empleado no entra en los totales, pero los demás sí se calculan. Los errores son de un empleado, no de todo el período.

**Comparación:**

- Si el período ya está acumulado, el cálculo usa los datos de hoy y la pantalla muestra la comparación **Calculado frente a lo acumulado**, por total y por empleado.
- Si algún empleado tiene un neto muy distinto del acumulado anterior, aparece la columna **Variación del neto**. El umbral por defecto es 20 % y puede cambiarlo en la pantalla. El filtro **Con variación grande** muestra solo esos casos.

La casilla **Revisado** por empleado funciona igual que en Datos del período: **N de M empleados revisados** y el filtro **Pendientes de revisar**. Se guarda solo en este navegador.

![Prenómina: Calcular](recursos/img/prenomina/05-calculado.png)


![Prenómina: Calcular, desglose del empleado](recursos/img/prenomina/06-desglose-del-empleado.png)


![Prenómina: Calcular, auditoría con alertas mixtas](recursos/img/prenomina/07-auditoria-alertas-mixtas.png)


![Prenómina: Calcular, variación grande](recursos/img/prenomina/08-con-anterior-y-variacion-grande.png)


### Detalle del empleado: Datos actuales y Liquidación

Al desplegar un empleado en **Datos del período** o en **Calcular**, aparecen dos pestañas:

- **Datos actuales:** el detalle de hoy del empleado (datos base, conceptos permanentes y novedades del período). Es la vista por defecto.
- **Liquidación:** la **colilla** del empleado, es decir, cómo se pagaría o cómo se pagó.

En la pestaña **Liquidación** el estado aparece arriba, con icono y texto:

- **Simulación — no es la nómina:** el período está abierto. La colilla es el cálculo de hoy. Si el período todavía no se calculó, la pantalla ofrece el botón **Calcular**. Ese cálculo se hace una sola vez y sirve para todos los empleados del período.
- **Liquidado el {fecha}:** el período ya está acumulado. La colilla muestra lo que realmente se acumuló en ese período, con su fecha.

La colilla muestra el devengado y las deducciones en una sola separación, cada renglón con la clase de concepto (por ejemplo, devengo salarial o deducción de ley), y destaca el **Neto a pagar**. Devengado menos deducciones es igual al neto. Los aportes del empleador no se descuentan al empleado; se generan al acumular.

Si el período está liquidado y ya calculó hoy, la pestaña avisa si el neto liquidado es distinto del de la simulación actual. No cambia la colilla liquidada.

![Prenómina: Detalle del empleado, Datos actuales](recursos/img/prenomina/09-datos-actuales.png)


![Prenómina: Detalle del empleado, Liquidación en simulación](recursos/img/prenomina/10-abierto-calculado.png)


![Prenómina: Detalle del empleado, Liquidación acumulada](recursos/img/prenomina/11-liquidado.png)


### Imprimir la colilla y la revisión en PDF

Las impresiones las genera el **sistema**, no el navegador. Se descargan como PDF con el diseño corporativo, el encabezado de la empresa y, si la empresa tiene un logo legible (PNG o JPEG de hasta 300 KB), el logo. Si no hay logo, el PDF sale igual con el nombre y el NIT.

- **Colilla:** en la pestaña **Liquidación** del empleado, el botón **Imprimir**. Si el período está abierto, el PDF lleva la marca **«SIMULACIÓN — NO ES LA NÓMINA»** bien visible. Si el período está acumulado, lleva **«Liquidado el {fecha}»**.
- **Revisión:** en la pestaña **Calcular**, el botón **Imprimir la revisión**. El PDF trae la portada (empresa, período y estado), el resumen con totales y cuadre, la lista de empleados, las excepciones y los no incluidos. Puede marcar **Incluir las colillas (una por empleado)**; con colillas, el PDF admite hasta 300 empleados. Por encima de ese número, use la revisión sin colillas.

Mientras se prepara el PDF aparece **Preparando PDF…**. Si falla, aparece el mensaje con **Reintentar**. Un período **Extra** todavía no tiene PDF de cálculo.

![Prenómina: Calcular, Imprimir la revisión](recursos/img/prenomina/12-imprimir-revision.png)


### No incluidos

La pestaña **No incluidos** muestra los empleados que quedaron **fuera** del período, con su motivo en texto y la columna **Qué hacer**:

| Motivo | Qué hacer |
|--------|-----------|
| Retiro programado después del período | Nada: se incluirá cuando su retiro quede dentro de un período. |
| Vacaciones que cubren todo el período | Nada: sus vacaciones se pagan aparte. Entrará al terminar. |
| Empleado inactivo | Si debe cobrar, actívelo en Empleados. |
| Retirado antes del período | Nada, salvo que la fecha de retiro esté mal: corríjala en Empleados. |
| Vinculado después del período | Nada: entrará desde su fecha de ingreso. Si está mal, corríjala en Empleados. |
| Sin tercero asociado | Asócielo a un tercero en Empleados. |
| Sin turno asignado | Asígnele un turno en Empleados. |
| Otro motivo | Revise su ficha en Empleados: el sistema no pudo explicar por qué quedó fuera. |

Por defecto solo se muestran los empleados **retirados en los últimos 3 meses**. Si hay más antiguos, la pantalla avisa **«N empleados retirados hace más de 3 meses no se muestran»** con el botón **Ver todos** (muestra hasta 24 meses). **Ver solo recientes** vuelve a 3 meses. Los empleados que siguen vigentes siempre aparecen.

![Prenómina: No incluidos](recursos/img/prenomina/13-no-incluidos.png)


![Prenómina: No incluidos, con ocultos por antigüedad](recursos/img/prenomina/14-con-ocultos.png)


### Acumulado

La pestaña **Acumulado** muestra lo acumulado por empleado (devengos, deducciones y neto) y el total del período. Si el período todavía está **Abierto**, la pantalla dice que aún no está acumulado. La pestaña solo se consulta; no cambia nada.

![Prenómina: Acumulado](recursos/img/prenomina/15-acumulado.png)


### Exportar

Con el permiso **Exportar**, el botón **Exportar** descarga a Excel los datos del período de la pestaña **Datos del período**. Sin ese permiso el botón no aparece.

![Prenómina: Exportar](recursos/img/prenomina/16-con-permiso.png)


### Enviar colillas por correo

Puede enviar la colilla por correo electrónico a cada empleado. Hay dos formas:

- **Una colilla:** en la pestaña **Liquidación** del empleado, el icono **Enviar por correo** (con tooltip).
- **Varias colillas:** el botón **Enviar colillas por correo** del período. Puede elegir a quién se envía: **Solo los que tienen correo**, **Los seleccionados** o **Reintentar las fallidas**.

**Reglas importantes:**

- **Solo se envían colillas de períodos acumulados** (liquidados). En un período abierto, la acción no aparece o está deshabilitada con el motivo **«Solo se envía lo liquidado»**. La simulación nunca se envía.
- **En la versión Beta los correos son reales**: salen a las direcciones de los empleados. Revise la selección antes de confirmar.
- Enviar requiere permiso de **Actualizar** en Prenómina. Ver el estado de los envíos requiere **Consultar**.
- El envío se hace **en segundo plano**. Al terminar, el usuario recibe una notificación con los enviados, los que no tienen correo y los fallidos.
- El estado de cada colilla aparece con texto: **Envío en proceso**, **Enviada**, **Fallida: {motivo}** o **Sin correo**. Las fallidas se pueden reintentar sin reenviar las ya enviadas.
- Un correo que ya salió no se duplica al reintentar.
- En los entornos de prueba el estado dice **Enviada (canal de prueba)** y no sale ningún correo real.

Si el empleado no tiene un correo válido registrado, la colilla queda **Sin correo**. Corrija el correo en Empleados.

![Prenómina: Enviar colillas, lista para enviar](recursos/img/prenomina/17-lista-para-enviar.png)


![Prenómina: Enviar colillas, resultado del envío](recursos/img/prenomina/18-periodo-resultado.png)


![Prenómina: Enviar colillas, fallida](recursos/img/prenomina/19-fallida.png)


### Novedades desde la Prenómina

Puede agregar, editar y eliminar novedades sin salir de la Prenómina. Las novedades son las mismas de la opción **Novedades** (111): se guardan allí y la Prenómina recalcula al empleado afectado.

**Agregar:** en el detalle del empleado (pestaña **Datos actuales** o **Liquidación**), pulse **Agregar novedad** (icono con tooltip). Elija el concepto, las horas o el valor, y guarde. Con la tecla **N** se abre el diálogo para agregar; **Ctrl+Enter** guarda y deja el diálogo listo para otra novedad; **Esc** cancela.

**Editar:** en la fila de la novedad, cambie las horas o el valor en línea y pulse **Enter** para guardar. **Esc** cancela sin guardar. Los errores (por ejemplo, un valor no válido) aparecen junto al campo.

**Eliminar:** pulse **Eliminar novedad**, confirme, y la novedad se quita. El foco pasa a la novedad siguiente.

Cada cambio recalcula **solo a ese empleado**. Mientras se calcula aparece **Calculando…**. Al terminar, el neto del empleado y el total del período se resaltan unos segundos con el texto **Actualizado** y la variación. Si el recálculo falla, la novedad queda guardada y aparece **No se pudo recalcular. La novedad quedó guardada.** con **Reintentar**.

**Estado del período:**

- En un período **abierto** puede cambiar novedades.
- En un período **acumulado** (liquidado) no se puede: las acciones aparecen deshabilitadas con el motivo **«El período ya está liquidado: las novedades no se pueden cambiar»**.
- Un período **Extra** todavía no admite cambios desde la Prenómina.

![Prenómina: Novedades, edición en línea](recursos/img/prenomina/20-edicion-en-linea.png)


![Prenómina: Novedades, diálogo para agregar](recursos/img/prenomina/21-dialogo-minimo.png)


![Prenómina: Novedades, período liquidado](recursos/img/prenomina/22-periodo-liquidado.png)


### Cambios de otros usuarios en vivo

Si otro usuario cambia las novedades del mismo período, la pantalla lo muestra sin que recargue:

- Aparece el aviso **«Otro usuario cambió las novedades de {empleado}»**, y el empleado se recalcula y se resalta.
- Si usted tiene abierta la edición de una novedad del mismo empleado, el diálogo muestra **«Este empleado cambió: revisa los valores.»** sin cerrarse y sin borrar lo que escribió.
- Si otro usuario cambió la misma novedad que usted está editando, al guardar aparece **«La novedad cambió mientras la editabas»** con el **valor actual**. Puede elegir **Aplicar mi cambio** o **Usar el valor actual**. Su texto no se pierde.
- Si otro usuario acumula el período mientras usted edita, el diálogo muestra **«El período se liquidó»**, lo que escribió sigue en pantalla pero ya no se puede guardar.

![Prenómina: Novedades, conflicto de edición](recursos/img/prenomina/23-conflicto-409.png)


![Prenómina: Novedades, cambio de otro usuario](recursos/img/prenomina/24-otro-usuario-cambio.png)


## Contabilidad de la prenómina

**El asiento contable se genera al acumular el período. Desde la Prenómina solo se consulta:** aquí no se crea, cambia, anula ni reconstruye ningún asiento. Para ver el asiento completo use **Ver asiento**, que lo abre en Contabilidad.

### Permisos de la contabilidad

- **Consultar** en Prenómina (opción 113): ve la pestaña del período con el resumen de sus comprobantes: número, fecha, tipo, estado, totales y si cuadran.
- **Asientos contables** (opción 115, Consultar): además ve las líneas, las cuentas, los importes por tercero, el botón **Ver asiento** (abre el asiento completo en Contabilidad, en la misma compañía) y la pestaña de cada empleado.
- Sin la opción 115 la pestaña muestra «Para ver el detalle contable necesita la opción Asientos contables (115)». La pestaña del empleado no aparece.
- **Exportar** necesita el permiso de exportar de la 113 y **Asientos contables** (115).

### Pestaña del período

Al acumular, el sistema crea dos comprobantes:

- **Nómina:** el comprobante de la nómina del período.
- **Provisiones y aportes:** provisiones y aportes del período. Si la empresa no tiene provisiones, aparece «Sin provisiones en este período». No es un error.

Cada comprobante muestra número, fecha, estado (**Vigente** o **Anulado**), total débito, total crédito, cuadre y **Ver asiento**. El estado del período puede ser:

- **Sin acumular:** aún no se ha acumulado. No hay nada que consultar.
- **Acumulado sin asiento:** la pantalla dice la causa: el tipo de movimiento de nómina no está configurado en la empresa, solo quedó enlazado uno de los dos comprobantes, o el comprobante enlazado ya no se encuentra.
- **Incompleto:** falta uno de los dos comprobantes, y la pantalla dice cuál.
- **Contabilizado:** están los dos comprobantes y cuadran.
- **Anulado:** el comprobante fue anulado. Se muestra, pero no suma a los totales.
- **Descuadrado:** débito y crédito no son iguales. Vea «Diferencias explicadas».

![Contabilidad: AcumuladoCuadra](recursos/img/prenomina/25-acumulado-cuadra.png)


### Cómo leer «Cuadra» y «Descuadre»

- **Cuadra** (verde): el total débito y el total crédito son iguales.
- **Descuadre de $X** (naranja): la diferencia entre débito y crédito es X. Se muestra siempre; nunca se oculta.

![Contabilidad: AcumuladoDescuadre](recursos/img/prenomina/26-acumulado-descuadre.png)


**Diferencias explicadas** agrupa las causas del descuadre, con renglones y empleados afectados y su valor:

- **Cuenta por pagar con naturaleza débito:** empleados cuya cuenta por pagar quedó en débito en lugar de crédito.
- **Renglones sin cuenta por su prefijo:** renglones de la nómina sin cuenta contable, que por eso no llegaron al asiento.
- **Maestros cambiados desde el asiento:** cuenta, tercero o centro de costo cambiaron después de acumular.
- **Redondeo:** diferencia de 0,50 o menos.
- **Sin clasificar:** no encaja en ninguna causa anterior. Consúltela con el contador.

Estas causas **se muestran tal como quedaron**. La pantalla no corrige el asiento, la nómina ni los maestros. Los renglones sin asiento aparecen en **Renglones sin asiento**, con empleado, concepto, valor y causa, fuera de los totales y con la etiqueta **Sin asiento**.

![Contabilidad: DescuadreFiltrosYDetalle](recursos/img/prenomina/27-descuadre-filtros-y-detalle.png)


### Líneas del asiento

El detalle muestra **un asiento a la vez**: al abrir la pestaña ve el de Nómina, y para ver el de **Provisiones y aportes** haga clic en su fila de la tabla de comprobantes (o elija **Documento › Todos** si quiere verlos juntos). La fila elegida queda resaltada y los totales corresponden a ese asiento.

Las líneas se agrupan por cuenta. Pulse una cuenta para ver su detalle: tercero (o **Sin tercero**), centro de costo, débito, crédito y detalle.

- **Filtros:** **Documento** (Todos, Nómina, Provisiones y aportes), **Naturaleza** (Débito y crédito, Débito, Crédito) y **Solo totales de entidades** (EPS, AFP, fondos).
- **Búsqueda:** **Buscar en las líneas** por cuenta (código o nombre), tercero o concepto, sin nueva consulta.
- **Totales:** la fila de totales queda visible con **Total del documento**, **Total filtrado** y **Diferencia**. Los nombres de cuenta y tercero son los de hoy; el asiento guarda los códigos.

![Contabilidad: BusquedaYFiltros](recursos/img/prenomina/28-busqueda-y-filtros.png)


**Exportar** descarga a Excel las líneas del período y los totales por cuenta, con los filtros activos.

### Conciliación con la nómina

**Conciliación con la nómina** muestra la cadena de cifras, eslabón a eslabón:

1. **Cálculo V2026:** la simulación de hoy. Es **informativa**: puede diferir de lo acumulado dentro de los límites de la validación contra el legado.
2. **Acumulados:** lo que quedó acumulado en el período.
3. **Asiento reconstruido:** el asiento armado con lo acumulado.
4. **Asiento real:** el asiento guardado en Contabilidad.

Cada eslabón muestra devengado, deducciones, neto y aportes, con su diferencia contra el anterior. Si no hay diferencia, dice **Sin diferencia**.

### Pestaña del empleado

En el detalle del empleado, **Contabilidad** aparece junto a Datos actuales, Liquidación y Novedades, y se carga al abrirla:

- **Reconstrucción desde lo acumulado:** el asiento de ese empleado armado con lo acumulado. En la nómina es exacto.
- **Líneas reales del asiento con su tercero:** las líneas que llevan el tercero del empleado, con su **Total del empleado**.
- **Parte no atribuible:** las líneas de total de entidades (EPS, AFP, fondos) no se asignan a un empleado. La nota da su valor del período y el enlace **Ver en la pestaña del período** las muestra allí.
- **Provisiones:** solo las líneas reales, con la leyenda «Reconstrucción de provisiones no verificada».

Si no hay líneas atribuibles, la pestaña dice por qué: **El empleado no tiene tercero asociado** o **Sus renglones no llegaron al asiento**. Si el período no está acumulado: **Este período aún no se ha acumulado; no hay afectación contable.**

![Contabilidad: EmpleadoNormal](recursos/img/prenomina/29-empleado-normal.png)

![Contabilidad: EmpleadoNaturalezaD](recursos/img/prenomina/30-empleado-naturaleza-d.png)

![Contabilidad: EmpleadoSinLineas](recursos/img/prenomina/31-empleado-sin-lineas.png)


La pestaña no se actualiza sola: pulse **Actualizar** tras un cambio, o vuelva a abrir la pestaña. Si la carga falla, use **Reintentar**.

![Contabilidad: ErrorReintentar](recursos/img/prenomina/32-error-reintentar.png)


---

## Acumular la prenómina

Acumular guarda la nómina del período y genera sus asientos contables. Es lo que hace que el período quede cerrado.

**Esta función está apagada por defecto.** El administrador la habilita cuando la empresa está lista. Mientras no esté habilitada, el botón **Acumular** no aparece y la nómina se acumula en el sistema anterior.

### Cuándo aparece el botón

El botón **Acumular** aparece solo si se cumplen todas estas condiciones:

- La función está habilitada por el administrador.
- Tiene el permiso **Actualizar** en Prenómina (opción 113).
- El período está **abierto**, es decir, todavía no se ha acumulado.
- El período no es **Extra**. Los períodos extra aún no se pueden acumular desde esta aplicación.
- El cálculo del período se hizo y no tiene errores.

![Acumular: BotonDisponible](recursos/img/prenomina/33-boton-disponible.png)


Si el cálculo tiene errores, el botón no aparece y la pantalla dice: «Para acumular, corrige primero los empleados con error o que no se pueden acumular.»

![Acumular: BloqueadoPorErrores](recursos/img/prenomina/34-bloqueado-por-errores.png)


### Confirmar la acumulación

Al pulsar **Acumular**, aparece una ventana con el resumen del cálculo: número de empleados, devengado, deducciones y neto a pagar. Antes de confirmar, lea la advertencia: **esta acción no se puede deshacer**.

Para acumular, pulse **Acumular período**. Para salir sin cambios, pulse **Cancelar**; el foco inicial está en **Cancelar**. Una vez confirmado, no vuelva a pulsar el botón ni cierre la ventana: la acumulación puede tardar unos segundos.

![Acumular: Confirmacion](recursos/img/prenomina/35-confirmacion.png)


### Qué genera

Al acumular, el sistema guarda el valor acumulado de cada empleado, genera dos comprobantes contables (**nómina** y **provisiones y aportes**, visibles en la pestaña **Contabilidad**) y bloquea el período: ya no se recalcula ni se modifica. Si algo no cuadra, revierte todo; no se guarda nada a medias.

![Acumular: Exito](recursos/img/prenomina/36-exito.png)


### Mensajes y qué hacer

| Mensaje | Qué significa y qué hacer |
|---|---|
| No tienes permiso para acumular la prenómina. | Su usuario no tiene **Actualizar** en Prenómina. Pida el permiso al administrador. |
| La acumulación desde esta aplicación aún no está habilitada. | La función está apagada. Acumule en el sistema anterior. |
| Hay empleados con errores de cálculo. | Corrija esos empleados y vuelva a calcular. |
| Hay empleados cuyas deducciones exceden el tope permitido. | Revise esas deducciones antes de acumular. |
| Faltan datos contables en algunos empleados. | Complete la cuenta por pagar o la cuenta del concepto en Empleados o en Conceptos, y vuelva a calcular. |
| El período no tiene empleados ni renglones para acumular. | Revise que el período tenga empleados con novedades o datos. |
| Otra persona está acumulando este período. | Espere un momento y vuelva a intentar. |
| Este período ya estaba acumulado por ... el ... | No hace falta hacer nada. La pantalla se actualizó y muestra quién lo acumuló y cuándo. |
| No hay conexión con el servidor. No se acumuló nada. | Intente de nuevo. Use **Reintentar**. |
| El servidor no pudo acumular el período. No se guardó nada. | Avise al administrador. |
| La verificación posterior detectó diferencias. Se revirtió todo. | Avise al administrador. No se guardó nada. |

![Acumular: ErrorDatosContables](recursos/img/prenomina/37-error-datos-contables.png)


### Otros usuarios en vivo

Si otro usuario acumula el período mientras usted lo mira, la pantalla se actualiza sola y muestra: «Otro usuario acumuló este período. La pantalla se actualizó.»

---

## Reversar la acumulación

Use esta sección para corregir un período ya acumulado.

> **Función aún no habilitada.** Este manual describe cómo va a funcionar la reversa. Mientras la empresa no la habilite, el botón no aparece y las correcciones se hacen en el sistema anterior.



---

### Para qué sirve

Reversar sirve para **corregir un error en un período ya acumulado**. Deshace la acumulación para que pueda revisar los datos, recalcular y volver a acumular.

Reversar **no borra nada del historial**: los asientos contables se anulan, pero siguen visibles con su número y su motivo.

### Quién puede reversar

- Necesita el permiso **Anular** sobre la opción Prenómina (113).
- Con solo **Actualizar** no puede reversar. El botón no aparece.
- El administrador debe habilitar la función. Si no está habilitada, el botón no aparece.

### Dónde está

Abra el período en la lista de Prenómina y entre a la pestaña **Acumulado**. El botón **Reversar acumulación** aparece ahí, solo cuando el período está acumulado.

![Reversar acumulación: BotonDisponible](recursos/img/prenomina-reversar/01-boton-disponible.png)

![Reversar acumulación: OcultoSinPermiso](recursos/img/prenomina-reversar/02-oculto-sin-permiso.png)


### Paso a paso

1. **Pulse Reversar acumulación.** La ventana revisa qué se puede deshacer y muestra la previsualización: cuántos renglones se eliminan, cuántos empleados vuelven a estar sin acumular y qué asientos se anulan, identificados como los reconoce el área contable: código del tipo de movimiento y consecutivo (por ejemplo, **NO-1** para la nómina y **PV-1** para las provisiones).
2. **Lea las advertencias.** Si ya se enviaron colillas por correo, si se aplicaron conceptos permanentes o si es posible que ya se hayan hecho pagos, la ventana lo dice. Marque cada casilla para confirmar que la entiende. Sin marcarlas todas, el botón de confirmar no se habilita.
3. **Escriba el motivo.** Debe tener entre **10 y 120 caracteres**, en una sola línea y sin caracteres especiales. El motivo queda en la bitácora.
4. **Escriba el código del período** tal como aparece en la ventana. Debe coincidir exactamente.
5. **Pulse Reversar acumulación.** No cierre la ventana ni vuelva a pulsar mientras dice «Reversando la acumulación…».

![Reversar acumulación: Previsualizacion](recursos/img/prenomina-reversar/03-previsualizacion.png)

![Reversar acumulación: MotivoInvalido](recursos/img/prenomina-reversar/04-motivo-invalido.png)

![Reversar acumulación: Confirmando](recursos/img/prenomina-reversar/05-confirmando.png)


Al terminar, la pantalla muestra: «Acumulación del período … reversada. El período quedó abierto para corregirlo y volver a acumular.» El período vuelve a **Abierto** sin recargar la página.

![Reversar acumulación: Exito](recursos/img/prenomina-reversar/06-exito.png)


### Qué deshace y qué conserva

**Se deshace:**

- Los valores acumulados de cada empleado del período.
- Los asientos de nómina y de provisiones pasan a **anulados**. Quedan con su número, sus líneas, el motivo, el usuario y la fecha de anulación.
- El período vuelve a quedar abierto.

**Se conserva:**

- El registro de los asientos anulados, para auditoría.
- Un respaldo de los renglones reversados.
- La bitácora: cada intento queda registrado (éxito, rechazo, fallo o ensayo), con usuario, período, motivo y resultado.

Si vuelve a acumular, se crean dos asientos nuevos con números nuevos.

### Cuándo no se puede reversar

Si el sistema no puede reversar, no cambia nada y muestra el motivo antes de confirmar o al intentarlo:

- **El período contable está cerrado:** «El período contable de los asientos está cerrado, por eso no se puede reversar. Pide que lo reabran si corresponde.»
- **Hay períodos posteriores ya acumulados con empleados de este período:** «Reversa primero esos períodos.»
- **Ya se transmitió como nómina electrónica:** «Este período ya se transmitió como nómina electrónica y no se puede reversar.»
- **Es un período extra:** «Los períodos extra no se pueden reversar desde esta aplicación.»
- **La función está apagada:** «Reversar acumulaciones desde esta aplicación aún no está habilitado.»
- **Otra persona está reversando el mismo período:** «Espera un momento y vuelve a intentar.»

![Reversar acumulación: BloqueadoPeriodoContableCerrado](recursos/img/prenomina-reversar/07-bloqueado-periodo-contable-cerrado.png)

![Reversar acumulación: ErrorPeriodoContableCerrado](recursos/img/prenomina-reversar/08-error-periodo-contable-cerrado.png)


### Otros mensajes

- **No tiene permiso para anular acumulaciones de la prenómina:** pida el permiso Anular a un administrador.
- **No hay conexión con el servidor. No se reversó nada:** intente de nuevo.
- **El servidor no pudo reversar la acumulación. No se cambió nada:** avise al administrador. Lo mismo si aparece que la verificación detectó diferencias y se revirtió todo.
- **El período ya no está acumulado:** otra persona lo reversó antes. La pantalla se actualiza sola.

![Reversar acumulación: ErrorSinPermiso](recursos/img/prenomina-reversar/09-error-sin-permiso.png)


### Cambios de otros usuarios en vivo

Si otro usuario reversa la acumulación mientras usted mira el período, la ficha se actualiza sola y muestra: «Otro usuario reversó la acumulación de este período. La pantalla se actualizó.»

![Reversar acumulación: OtroUsuarioReverso](recursos/img/prenomina-reversar/10-otro-usuario-reverso.png)

---

## Preguntas frecuentes

**¿Por qué el neto de Calcular no coincide con lo que se pagó?**
Calcular muestra la simulación con los datos de hoy. Si el período ya está acumulado, la pantalla compara con lo acumulado y marca las diferencias. Revise qué cambió desde el cierre: novedades, conceptos permanentes o datos del empleado.

**¿Puedo acumular o contabilizar desde la Prenómina?**
No. La Prenómina solo muestra, calcula en simulación y envía colillas de períodos ya liquidados. Para acumular siga usando el sistema anterior.

**¿Por qué no veo un empleado en la lista?**
Revise **No incluidos** para ver el motivo. Un empleado retirado hace más de 3 meses no aparece hasta que pulse **Ver todos**.

**¿Por qué el botón Calcular está deshabilitado o no aparece?**
Revise su permiso de Consultar en Prenómina. Si el período es Extra, todavía no se calcula.

**¿Qué significa «Datos incompletos»?**
Falta un dato del empleado que el cálculo necesita, por ejemplo el turno, el valor hora, la EPS, la pensión o la cuenta por pagar. Corríjalo en Empleados.

**¿Por qué la colilla dice «Simulación — no es la nómina»?**
Porque el período está abierto. Esa colilla no se paga: sirve para revisar. Cuando el período se acumule, la colilla mostrará lo acumulado.

**¿Por qué no me deja enviar colillas por correo?**
Solo se envían colillas de períodos liquidados, y se necesita el permiso de Actualizar en Prenómina. Revise también que el empleado tenga un correo válido.

**¿El PDF de la colilla sale con el logo de la empresa?**
Sí, si la empresa tiene un logo legible (PNG o JPEG de hasta 300 KB). Si no, sale con el nombre y el NIT.

**¿Lo que marco como «Revisado» lo ven los demás?**
No. Esa marca se guarda solo en este navegador y en esta pestaña.

**¿Puedo reversar y volver a acumular sin perder nada?**
Sí. Se conservan los asientos anulados y el respaldo. Al volver a acumular, se crean asientos nuevos.

**¿Por qué el botón no aparece?**
Revise que tenga el permiso **Anular** de Prenómina, que el período esté acumulado y que la función esté habilitada.

**¿Por qué pide escribir el código del período?**
Para confirmar que está reversando el período correcto.

---

[Volver al índice de Recursos humanos](readme.md)
