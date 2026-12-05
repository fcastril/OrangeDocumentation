[Regresar a Talento Humano](readme.md)

---

# EMPLEADOS

## Qué es

Los **empleados** son las personas que trabajan en la compañía y que se pagan por nómina. Cada empleado tiene una **ficha laboral**: sus datos de trabajo, su cargo, su contrato, su turno, su seguridad social, su pago y su retención en la fuente.

La persona también existe en **Terceros**. Al crear un empleado, usted crea o vincula a esa persona y completa su ficha laboral.

Desde aquí consulta, crea, edita, da de baja, elimina y consulta a los empleados de su compañía. También puede enviar los documentos del cargo a un empleado por correo.

> **Importante:** un cambio en la ficha de un empleado puede afectar sus pagos de nómina. Revise los datos de **Pago y salario** y de **Retención** antes de guardar.

## Cómo llegar

- Abra **Talento Humano** en el menú principal y luego **Maestros > Empleados**.
- Necesita permiso de **Consultar** sobre Empleados. Si no ve la opción, pida a su administrador que se lo asigne.

## Permisos

- **Consultar**: ve el listado, abre la ficha en solo lectura y puede usar la pestaña **Consulta**.
- **Crear**: ve el botón **Nuevo empleado** y puede guardar un empleado nuevo.
- **Actualizar**: puede editar la ficha del empleado, dar de baja a un empleado y enviar los documentos del cargo.
- **Eliminar**: ve el botón **Eliminar** en cada fila.

Si solo tiene **Consultar**, no ve los botones **Nuevo empleado**, **Eliminar** ni **Enviar documentos del cargo**. Puede abrir la ficha en solo lectura: los campos no se pueden cambiar, no hay botón **Guardar** y el número de cuenta bancaria aparece sin el botón **Cambiar número**. La pestaña **Consulta** sigue disponible.

## Pantalla principal

La pantalla muestra una tabla con las columnas **Documento**, **Nombre**, **Código** y **Activo**. La columna **Activo** dice **Activo** o **Inactivo**, con texto además del color.

![Listado de empleados](recursos/img/empleados/01-listado.png)

- **Buscar**: escriba parte del documento, del nombre o del código. No importan las mayúsculas ni las tildes.
- **Estado**: elija **Todos**, **Activos** o **Inactivos**. El filtro solo cambia lo que ve en la lista; no cambia ningún dato. Al entrar, aparecen **Todos**.
- **Ordenar**: pulse el encabezado de una columna.
- **Páginas**: la tabla se divide en páginas, con controles de abajo.
- **Abrir**: abre la ficha del empleado. Con permiso de **Actualizar** puede cambiarla; si no, la ve en solo lectura.

Estados de la pantalla:

- **Cargando**: mientras se obtiene la lista.
- **Vacío**: la compañía todavía no tiene empleados. Si tiene permiso de crear, verá el botón **Nuevo empleado**.
- **Sin resultados**: la búsqueda o el filtro no encuentran nada.
- **Error**: la lista no carga. Pulse **Reintentar**.

![Empleados vacíos](recursos/img/empleados/02-vacio.png)

Si un empleado no tiene un cargo válido, la fila lo dice en lugar de mostrar el cargo.

Esta pantalla no exporta ni importa archivos de Excel.

## Crear un empleado

1. Pulse **Nuevo empleado**.
2. En la pestaña **Persona**, elija si la persona es nueva o si ya existe en Terceros.
3. Complete las demás pestañas.
4. Pulse **Guardar**. Este botón guarda todo: la persona y la ficha laboral.

![Crear un empleado](recursos/img/empleados/03-crear.png)

### Persona nueva o persona que ya existe

![Pestaña Persona](recursos/img/empleados/05-ficha-persona.png)

- **Persona nueva**: escriba los datos de la persona (documento, nombres, dirección y contacto), igual que en la ficha de Terceros.
- **Persona que ya existe**: busque a la persona por documento o por nombre. Solo aparecen las personas que todavía no son empleados.

Si la persona ya está registrada como empleado, la pantalla le indica **Esta persona ya está registrada como empleado** y no la deja guardar otra vez.

![Vincular una persona que ya existe](recursos/img/empleados/04-crear-tercero-existente.png)

### Las siete pestañas

La ficha tiene siete pestañas. Las seis primeras se guardan juntas con el botón **Guardar**:

1. **Persona**: los datos de la persona (documento, nombres, dirección y contacto).
2. **Datos laborales**: el código del empleado, el centro de costos, el cargo, el jefe, el tipo de empleado, el tipo de contrato, el número de contrato, las fechas de vinculación y de retiro, y si está **Activo**.
3. **Seguridad social y turno**: EPS, fondo de pensiones, fondo de cesantías, ARL, porcentaje de riesgos, caja de compensación y turno.
4. **Pago y salario**: el valor hora, el salario integral y la cuenta bancaria.
5. **Retención**: el tipo de retención en la fuente (procedimiento 1 o 2) y sus valores.
6. **Contabilidad y notas**: la cuenta contable, la naturaleza, el prefijo contable y las observaciones.
7. **Consulta**: la información de solo lectura del empleado. Se explica más abajo.

La pestaña **Consulta** solo aparece en un empleado que ya está guardado.

![Pestaña Datos laborales](recursos/img/empleados/06-ficha-trabajo.png)

### Datos del empleado y del contrato

- **Código del empleado**: hasta 10 letras o números. Se guarda en mayúsculas.
- **Número de contrato**: hasta 15 caracteres.
- **Dirección laboral** y **Observaciones**: hasta 200 caracteres cada una.
- **Cargo**: obligatorio. Elija el cargo de la lista de Cargos.
- **Tipo de contrato**, **Turno** y **Tipo de empleado**: se eligen de sus listas.
- **Porcentaje de riesgos**: escríbalo como porcentaje, por ejemplo **0,522**.

### Pago y salario

- **Valor hora**: debe ser **mayor que 0**. El 0 y los valores negativos no se aceptan.
- **Salario integral**: marque la casilla si aplica.
- **Cuenta bancaria**: banco, tipo de cuenta y número de cuenta. El número aparece **enmascarado**, por ejemplo **••••1234**. Para cambiarlo, pulse **Cambiar número**, escriba el número nuevo (hasta 20 caracteres) y guarde. Si deja el campo vacío o cancela, se conserva el número actual.

![Pago y salario con cuenta enmascarada](recursos/img/empleados/07-ficha-pago-salario.png)

### Estimación mensual

Al final de **Pago y salario** verá la sección **Estimación mensual**. Sirve para tener una idea de cuánto le costaría al empleado y a la compañía cada mes con los datos de la ficha.

> **Es una estimación informativa, no es la nómina.** Lo dice el aviso de la sección. Los pagos reales salen de la liquidación de nómina.

Es **solo de consulta**: no tiene botones para cambiar nada. Se calcula con lo **guardado** de la ficha y con la configuración de la compañía. Si cambia la ficha y todavía no la guarda, verá el aviso **Guarda la ficha para actualizar la estimación.** Después de guardar, la estimación se vuelve a calcular.

La sección se pide la primera vez que la muestra la pestaña **Pago y salario**. Mientras carga, verá **Cargando**. Si no se puede calcular, verá **No se pudo cargar la estimación mensual.** y el botón **Reintentar**. Si su usuario no tiene permiso, verá **No tienes permiso para ver la estimación mensual.**

![Estimación mensual completa](recursos/img/empleados/19-estimacion-completa.png)

![Estimación con cambios sin guardar](recursos/img/empleados/20-estimacion-cambios-sin-guardar.png)

#### Sueldo mensual y auxilio de transporte

- **Sueldo mensual**: el sueldo que resulta de la jornada completa de la compañía, con sus horas por día y sus días por mes. El turno y el tipo de contrato no cambian este valor.
- **Auxilio de transporte**: puede tener tres resultados:
  - **Aplica**: muestra el valor del auxilio.
  - **No aplica**, con el motivo: por ejemplo, el sueldo supera el tope de la compañía para el auxilio, o el empleado está marcado como sin auxilio de transporte.
  - **No disponible**, con el motivo: la estimación no tiene los datos para calcularlo.

![Auxilio que no aplica por tope](recursos/img/empleados/21-estimacion-auxilio-supera-tope.png)

#### Tablas de la estimación

Debajo del sueldo hay tres tablas. Cada una tiene las columnas **Concepto**, **Base**, **Porcentaje**, **Valor estimado** y **A cargo de**, que puede ser **Empleado** o **Empleador**. Al final de cada tabla aparece el **Total** de las filas con valor.

1. **Seguridad social y deducciones del empleado**: lo que se descuenta al empleado, como salud, pensión y el fondo de solidaridad si aplica.
2. **Apropiaciones y provisiones del empleador**: lo que aporta la compañía, una fila por cada concepto configurado. Algunas filas dicen **No estimable sin novedades**: dependen de horas o novedades que esta estimación no incluye.
3. **Prestaciones sociales**: aparece **No disponible**, con el motivo.

Si una fila no tiene el dato, su valor dice **No disponible** y explica por qué. Si todas las filas de una tabla no tienen valor, la tabla no muestra **Total**.

#### Qué significa cada motivo

| Motivo que ve | Qué significa | Qué hacer |
|---|---|---|
| falta el valor hora del empleado. | No hay valor hora en la ficha. | Escriba el valor hora en **Pago y salario**. |
| la compañía no tiene configuradas las horas por día. | Falta un dato de la compañía. | Pida a su administrador que lo configure. |
| la compañía no tiene configurados los días por mes. | Falta un dato de la compañía. | Pida a su administrador que lo configure. |
| la compañía no tiene configurado el salario mínimo. | Falta el salario mínimo en la compañía. | Pida a su administrador que lo configure. |
| el empleado no tiene concepto de EPS. | Falta el concepto de salud en la ficha. | Elija el concepto de EPS en **Seguridad social y turno**. |
| el empleado no tiene concepto de pensión. | Falta el concepto de pensión en la ficha. | Elija el fondo de pensiones en **Seguridad social y turno**. |
| la compañía no configuró el concepto de auxilio de transporte. | Falta el concepto del auxilio. | Pida a su administrador que lo configure. |
| el concepto elegido ya no existe: revísalo en la ficha. | El concepto que tiene la ficha se eliminó o cambió. | Elija otro concepto en la ficha. |
| la compañía no configuró apropiaciones. | No hay aportes del empleador configurados. | Pida a su contador que los configure en Conceptos. |
| depende de horas o novedades, que esta estimación no incluye. | El valor cambia mes a mes con las novedades. | Revise la nómina del período. |
| las prestaciones sociales no tienen una tarifa mensual configurada. | No hay tarifa mensual para las prestaciones. | Consulte con su contador. |
| el salario integral no se estima; valida con tu contador y abogado. | Este caso no se calcula aquí. | Consulte con su contador y abogado. |
| el contrato de aprendiz no se estima; valida con tu contador y abogado. | Este caso no se calcula aquí. | Consulte con su contador y abogado. |
| el empleado ya está retirado. | La ficha tiene fecha de retiro. | Revise si el empleado sigue vinculado. |
| el sueldo supera el tope de la compañía para el auxilio. | El auxilio no aplica para ese sueldo. | No requiere acción: es el resultado esperado. |
| el empleado está marcado como sin auxilio de transporte. | La ficha indica que no recibe auxilio. | Revise la marca en **Datos laborales** si no es correcta. |
| no se pudo estimar este dato. | Un dato no se pudo calcular. | Intente de nuevo más tarde o avise a su administrador. |

Si la pantalla muestra un motivo que no está en esta lista, dirá **no se pudo estimar este dato**.

#### Avisos de la estimación

- **Supone la jornada completa de la compañía**: aviso informativo. Recuerde que el turno y el tipo de contrato no cambian el sueldo mensual.
- **Los aportes de este caso no se estiman: valida con tu contador y abogado qué base y porcentajes corresponden.** Aparece en un salario integral, un contrato de aprendiz o un empleado retirado. Es un aviso de advertencia.

![Salario integral con aviso del contador](recursos/img/empleados/23-estimacion-salario-integral.png)

![Prestaciones sin tarifa mensual](recursos/img/empleados/22-estimacion-prestacion-no-disponible.png)

#### Estimación en pantallas pequeñas

En pantallas de tablet o de teléfono, cada tabla tiene su propio recuadro con una barra para moverse a los lados. La página no se mueve de lado. Puede tocar la tabla y deslizarla.

![Estimación en móvil](recursos/img/empleados/27-estimacion-movil.png)

#### Preguntas frecuentes de la estimación

**¿Esta estimación es lo que va a recibir el empleado?**
No. Es una estimación informativa, no es la nómina. Los pagos reales salen de la liquidación.

**¿Por qué no cambia cuando modifico un dato?**
La estimación usa lo guardado. Pulse **Guardar** en la ficha y la sección se actualiza.

**¿Por qué el auxilio dice No aplica?**
Porque el sueldo supera el tope de la compañía o porque el empleado está marcado como sin auxilio de transporte.

**¿Por qué una fila dice No disponible?**
Falta un dato para calcularla. El motivo al lado le dice cuál.

**¿Por qué no veo un Total en una tabla?**
Ninguna fila de esa tabla tiene valor. Cuando haya filas con valor, aparecerá el total.

**¿Puedo cambiar algo desde la estimación?**
No. Para cambiar un dato, use la pestaña correspondiente de la ficha.

**¿Por qué no veo la estimación?**
Está al final de **Pago y salario**, en la ficha de un empleado ya guardado. Si aparece **No tienes permiso para ver la estimación mensual.**, su usuario no tiene ese permiso.

### Retención en la fuente

- **Tipo de retención**: **Procedimiento 1** o **Procedimiento 2**.
- Con **Procedimiento 1**, el campo de porcentaje se deshabilita y la pantalla explica: **Con el procedimiento 1 no se usa el porcentaje**.
- Los demás campos son los ingresos no constitutivos de renta, las rentas exentas, la deducción de renta, el porcentaje de retención y el máximo UVT de renta exenta laboral. Cada uno tiene su período.

## Errores y avisos

La pantalla separa dos cosas:

- **Errores**: no dejan guardar. Aparecen junto al campo que los causa y en el resumen de arriba de la ficha. La pestaña que tiene errores muestra un contador, por ejemplo **Datos laborales, 2 errores**. Corríjalos y vuelva a pulsar **Guardar**. Si hay uno, no se guarda nada.
- **Datos por completar**: son avisos. Aparecen arriba de la ficha, marcados como **Informativo: no impide guardar.** Cada aviso tiene un enlace que lleva al campo.

Los avisos más comunes son:

- **Falta el tipo de empleado**.
- **La persona no tiene correo**: no se le podrán enviar documentos del cargo.
- **La fecha de retiro es anterior a la fecha de vinculación**.
- **El cargo asignado ya no existe: elige uno**.

Para que un empleado quede completo para la nómina, debe tener **cargo**, **tipo de contrato** y **turno**. Si falta alguno, la pantalla no guarda la ficha y dice qué falta.

![Datos por completar](recursos/img/empleados/09-datos-por-completar.png)

![Validación de la ficha](recursos/img/empleados/08-ficha-validacion.png)

## Editar la ficha de un empleado

1. Busque al empleado y pulse **Abrir** en su fila.
2. Cambie los datos que necesite, en la pestaña que corresponda.
3. Pulse **Guardar**.

Si no cambia nada, el botón **Guardar** está deshabilitado. Si sale con cambios sin guardar, la pantalla le pregunta antes de cerrar.

## Dar de baja a un empleado

Dar de baja **no borra** al empleado y **no cambia ninguna nómina**. Para darlo de baja:

1. En la pestaña **Datos laborales**, desmarque **Activo**.
2. Escriba la **Fecha de retiro**.
3. Pulse **Guardar**.

Para volver a dejarlo activo, marque **Activo** y quite la fecha de retiro con **Quitar fecha de retiro**.

## Eliminar un empleado

1. Pulse **Eliminar** en la fila del empleado.
2. Revise el código y el nombre en el diálogo. La nota dice que **la persona sigue existiendo en Terceros**: solo se quita como empleado.
3. Confirme.

![Confirmar eliminar](recursos/img/empleados/17-eliminar-en-uso.png)

Si el empleado ya tiene información en otros módulos, por ejemplo nómina o movimientos, no se elimina. La pantalla indica que **tiene información relacionada en otros módulos** y le sugiere: **Si la persona ya no trabaja, márcala como inactiva y pon su fecha de retiro.** El botón **Ir a la ficha** le lleva a esa ficha.

## Enviar documentos del cargo

Los documentos del cargo son los archivos que se entregan a quien ocupa ese cargo, por ejemplo el manual de funciones. Solo se envían los documentos que el cargo tiene marcados para el correo.

Puede enviarlos desde dos lugares:

- El botón **Enviar documentos del cargo a <nombre>**, en la fila del listado.
- El botón **Enviar documentos del cargo**, en el encabezado de la ficha.

Para enviarlos:

1. Pulse el botón.
2. Lea el diálogo y pulse **Enviar**.

El envío se hace en segundo plano. Puede seguir trabajando: verá el aviso **Envío solicitado. Te avisaremos cuando termine.** Cuando termine, verá un aviso con el resultado:

- **Se enviaron los documentos del cargo a <nombre>.**
- **<nombre> no tiene correo registrado: no se envió nada.**
- **El cargo no tiene documentos marcados para enviar por correo.**
- **<nombre> no tiene cargo asignado: no se envió nada.**
- **No se pudieron enviar los documentos. Inténtalo de nuevo más tarde.**

Si el envío falla, puede volver a intentarlo después.

> **Canal de correo en prueba.** Mientras el canal de correo esté en prueba, el diálogo lo indica y **no se envía ningún correo real**. El aviso final dice: **El canal de correo está en prueba: no se envió un correo real.** El botón sigue apareciendo para quien tiene permiso de **Actualizar**; solo cambia el aviso.

![Diálogo con el canal en prueba](recursos/img/empleados/15-enviar-dialogo-canal-en-prueba.png)

![Envío solicitado](recursos/img/empleados/16-enviar-solicitado.png)

Si el botón no aparece, su usuario no tiene permiso de **Actualizar** sobre Empleados.

## Pestaña Consulta

La pestaña **Consulta** muestra la información del empleado **en solo lectura**. Usted no puede cambiar nada desde ella y no tiene botón **Guardar** propio. Cada sección se carga solo cuando la abre, así que la ficha abre rápido.

Las secciones son:

### Resumen

Muestra el cargo, el contrato, el turno, el centro de costos, el jefe, el estado, la fecha de vinculación, la fecha de retiro (si hay) y la antigüedad. No muestra la cuenta bancaria ni la retención.

![Resumen del empleado](recursos/img/empleados/10-consulta-resumen.png)

### Historial laboral

Una línea de tiempo con las fechas de la propia ficha: la vinculación, el último aumento, la terminación del contrato y el retiro. No inventa eventos. Si no hay fechas registradas, dice **Este empleado aún no tiene fechas registradas**.

### Colillas de pago

Las colillas son los pagos de nómina del empleado, por período, del más reciente al más antiguo.

1. Elija un período.
2. Vea el **desglose por concepto** en una tabla: código, concepto, horas y valor, con los totales **Total devengado**, **Total deducido** y **Neto a pagar**.
3. Pulse **Ver PDF** para abrir la colilla en una pestaña nueva del navegador.

El PDF no se guarda en el servidor. No hay botón para enviar la colilla por correo. Si el empleado no tiene nómina, la pantalla dice **Este empleado aún no tiene colillas**.

![Colilla con desglose](recursos/img/empleados/11-consulta-colilla.png)

### Certificado laboral

1. Escriba, si lo necesita, el campo **Dirigido a**: hasta 100 caracteres. Por ejemplo, el nombre de la entidad que lo pide.
2. Pulse **Ver certificado**.

El certificado se abre en una pestaña nueva, en formato carta. Muestra el nombre, el tipo y número de documento, el cargo, la fecha de vinculación, la fecha de terminación (si existe), el salario mensual y el tipo de contrato. **No se envía ningún correo** al jefe ni a nadie.

![Certificado laboral con Dirigido a](recursos/img/empleados/12-consulta-certificado.png)

### Vacaciones y permisos

Dos tablas solo de este empleado:

- **Vacaciones**: período de causación, disfrute, días, interrupción y motivo.
- **Permisos**: tipo, fechas, estado, jefe y quién autoriza.

Si la tabla es más ancha que la pantalla, deslícela a los lados dentro de su recuadro. La página no se mueve de lado.

Si no hay registros, la pantalla dice **Sin vacaciones registradas** o **Sin permisos registrados**.

### Incapacidades

Una tabla con las **fechas** (inicial y final), el **concepto** y el **motivo** de cada incapacidad del empleado. Si no hay, dice **Sin incapacidades registradas**.

### Historial de cambios

La lista de cambios de la ficha, del más reciente al más antiguo. Cada cambio muestra la fecha y hora local, quién lo hizo, la acción (**Crear**, **Actualizar** o **Eliminar**) y **solo los campos que cambiaron**, con el valor anterior y el nuevo.

La cuenta bancaria aparece siempre enmascarada, por ejemplo **••••1234**. Nunca se muestra el número completo.

Si la función todavía no está activa en su compañía, la sección dice **El historial de cambios aún no está disponible**. El resto de la ficha funciona igual.

![Historial con cuenta enmascarada](recursos/img/empleados/13-consulta-historial.png)

![Historial aún no disponible](recursos/img/empleados/14-consulta-historial-no-disponible.png)

## Ayuda

Pulse el botón **?** junto al título **Empleados** para abrir este manual sin salir de la pantalla.

![Ayuda abierta](recursos/img/empleados/18-ayuda.png)

## Cambios de otros usuarios en vivo

Si otro usuario crea, cambia o elimina un empleado, la lista se actualiza sola, la fila cambiada se resalta por unos segundos y aparece un aviso. Su búsqueda, su filtro, su orden y la página en que está se conservan.

Si tiene abierta la ficha de un empleado que otro usuario cambió, verá el aviso **Otro usuario modificó este empleado.** Pulse **Ver sus cambios** para cargar la versión nueva. Si guarda sin hacerlo, reemplazará los cambios del otro usuario. Si otro usuario eliminó al empleado, verá **Otro usuario eliminó este empleado. Ya no se puede guardar.** y el botón **Guardar** se deshabilita.

## Preguntas frecuentes

**¿Por qué no veo el botón Nuevo empleado?**
Su usuario no tiene permiso para crear. Pida a su administrador que se lo asigne.

**¿Por qué no veo Enviar documentos del cargo?**
Enviar los documentos requiere permiso de **Actualizar** sobre Empleados.

**¿Por qué no puedo guardar la ficha?**
Revise los errores. Aparecen junto al campo y en el resumen de arriba, y cada pestaña muestra cuántos tiene. Un error impide guardar; un aviso de **Datos por completar** no.

**¿Por qué el valor hora no acepta 0?**
El valor hora debe ser mayor que 0.

**¿Por qué dice que el cargo ya no existe?**
El cargo que tenía asignado se eliminó o cambió. Elija otro cargo de la lista.

**¿Por qué no puedo cambiar el número de cuenta directamente?**
El número está enmascarado por seguridad. Pulse **Cambiar número** y escriba el número nuevo.

**¿Por qué no puedo eliminar un empleado?**
Tiene información relacionada en otros módulos. Si ya no trabaja, márquelo como inactivo y ponga su fecha de retiro.

**¿Qué pasa si doy de baja a un empleado?**
Sigue en la lista, con el estado **Inactivo**. No se borra ni cambia ninguna nómina.

**¿Un empleado antiguo con un código repetido o un valor hora que no cumple se puede guardar?**
Sí, mientras no cambie ese dato. La pantalla revisa el código repetido y el valor hora solo cuando usted los cambia; así puede editar otros campos de un empleado antiguo sin error.

**¿Por qué no veo la colilla de un período?**
El período aparece solo si el empleado tiene nómina acumulada. Si no tiene nómina, verá **Este empleado aún no tiene colillas**.

**¿Por qué el envío dice que no se envió un correo real?**
El canal de correo está en prueba. Hasta que el canal esté activo, el sistema no envía correos reales.
