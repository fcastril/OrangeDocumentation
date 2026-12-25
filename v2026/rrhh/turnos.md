[Regresar a Talento Humano](readme.md)

---

# TURNOS

## Qué es

Los **turnos** son los horarios de trabajo de la compañía, por ejemplo, **Diurno** o **Nocturno**. Cada turno tiene un código, un nombre y un horario para cada día de la semana. También puede tener **conceptos**: lo que el turno aporta al empleado en la nómina, como horas extra o un valor fijo.

Desde esta misma pantalla también se mantienen las **Horas de trabajo** de la compañía, en la pestaña del mismo nombre.

Desde aquí consulta, crea, edita y elimina los turnos, y consulta y cambia las horas de trabajo.

## Cómo llegar

- Abra **Talento Humano** en el menú principal y luego **Maestros > Turnos**.
- Necesita permiso de **Consultar** sobre Turnos. Si no ve la opción, pida a su administrador que se lo asigne.
- La pestaña **Horas de trabajo** aparece si su perfil tiene permiso de **Consultar** sobre Horas de trabajo.

## Permisos

**Turnos**

- **Consultar**: ve el listado y puede buscar, ordenar y cambiar de página.
- **Crear**: ve el botón **Nuevo turno**.
- **Actualizar**: puede abrir un turno, cambiarlo y guardarlo.
- **Eliminar**: ve el botón **Eliminar** en cada fila.

**Horas de trabajo** (pestaña)

- **Consultar**: ve la pestaña y la tabla de horas.
- **Crear**: ve el botón **Nueva fila de horas**.
- **Actualizar** y **Eliminar**: puede editar o eliminar filas de horas.

Si solo tiene **Consultar** en Turnos, no ve los botones de crear, editar ni eliminar.

## Pantalla principal: pestaña Turnos

La pantalla tiene dos pestañas, **Turnos** y **Horas de trabajo**. La pestaña **Turnos** muestra una tabla con las columnas **Código**, **Nombre** y **Última modificación**. Al entrar, aparece primero el último turno registrado.

![Listado de turnos](recursos/img/turnos/01-listado.png)

- **Buscar**: escriba parte del código o del nombre. No importan las mayúsculas ni las tildes.
- **Ordenar**: pulse el encabezado de una columna.
- **Páginas**: la tabla se divide en páginas, con controles de abajo.

Estados de la pantalla:

- **Cargando**: mientras se obtiene la lista.
- **Vacío**: la compañía todavía no tiene turnos. Si tiene permiso de crear, verá el botón **Nuevo turno**.
- **Sin resultados**: la búsqueda no encuentra nada. Cambie el texto para buscar de nuevo.
- **Error**: la lista no carga. Pulse **Reintentar**.

![Turnos vacíos](recursos/img/turnos/02-vacio.png)

## Crear un turno

El turno se crea en un diálogo con tres partes: **Identificación**, **Horario semanal** y **Conceptos del turno**.

1. Pulse **Nuevo turno**.
2. Escriba el **Código** y el **Nombre**.
3. Escriba la **Hora inicial**, la **Hora final** y el **Descanso (horas)** de cada día, de lunes a domingo.
4. Si el turno aporta conceptos a la nómina, agréguelos en **Conceptos del turno**.
5. Pulse **Guardar**.

![Crear un turno](recursos/img/turnos/03-crear.png)

### Identificación

- **Código**: obligatorio, hasta 5 caracteres. Puede usar letras, números y guiones. Se guarda en mayúsculas.
- **Nombre**: obligatorio, hasta 50 caracteres. No admite comas ni punto y coma.

El código no puede repetirse en la compañía. Si ya existe, la pantalla no guarda y le indica el error junto al código.

### Horario semanal

Cada día tiene tres campos, todos obligatorios:

- **Hora inicial** y **Hora final**: en formato de 24 horas, por ejemplo **07:30**.
- **Descanso (horas)**: número de 0 en adelante, con hasta 2 decimales. Es el tiempo de descanso de ese día.

Si el turno termina después de medianoche, la **Hora final** puede ser menor que la **Hora inicial**. La pantalla acepta ese horario.

Si un campo no cumple, el aviso aparece junto al campo del día. En pantallas pequeñas, cada día se muestra como una tarjeta.

![Turno nocturno](recursos/img/turnos/04-turno-nocturno.png)

### Conceptos del turno

Los conceptos son lo que el turno aporta al empleado. Se generan como conceptos fijos del empleado en la prenómina.

1. Pulse **Agregar concepto**.
2. Elija el **Concepto** de la lista. Puede buscar por código o por nombre.
3. Escriba las **Horas** y el **Valor**.
4. Para quitar un concepto, pulse **Quitar renglón**.

Si el turno no tiene conceptos, la pantalla dice **Este turno no tiene conceptos**. Los cambios en los conceptos se guardan junto con el turno: si cancela, se descartan.

Si un concepto ya no está disponible, la pantalla lo muestra como **Concepto no disponible**. Puede dejarlo o elegir otro.

![Conceptos del turno](recursos/img/turnos/05-conceptos-del-turno.png)

### Guardar

**Guardar** graba el turno y sus conceptos juntos. Si algo falla, no se guarda nada y el diálogo conserva lo que escribió. Si no cambia nada, la pantalla no guarda nada.

Si cambia el código de un turno que ya existía, la pantalla le muestra un aviso antes de guardar.

![Validación al guardar](recursos/img/turnos/06-crear-validacion.png)

## Editar un turno

1. Busque el turno y pulse **Editar** en su fila.
2. Cambie el horario, los datos o los conceptos que necesite.
3. Pulse **Guardar**.

## Eliminar un turno

1. Pulse **Eliminar** en la fila del turno.
2. Revise el código y el nombre en el diálogo. El diálogo indica cuántos conceptos se eliminarán con el turno.
3. Confirme.

![Confirmar eliminar](recursos/img/turnos/07-eliminar-confirmar.png)

Si el turno ya se usa en otros módulos, por ejemplo porque un empleado lo tiene asignado o hay acumulados de nómina que lo usan, no se elimina. La pantalla indica que el turno **tiene información relacionada en otros módulos**. Ni el turno ni sus conceptos se borran.

![Turno en uso](recursos/img/turnos/08-eliminar-en-uso.png)

Esta pantalla no exporta ni importa archivos de Excel.

## Horas de trabajo

La pestaña **Horas de trabajo** guarda las horas laborales de la compañía, una fila por cada registro, con las horas de cada día de lunes a domingo. Puede usarla para consultar cuántas horas laborales tiene cada día de la semana.

![Pestaña Horas de trabajo](recursos/img/turnos/09-horas-de-trabajo.png)

Para cada fila verá las columnas **Lunes** a **Domingo**, y la **Última modificación**.

### Agregar una fila de horas

1. Pulse **Nueva fila de horas**.
2. Escriba las horas de los siete días. Empiece en **Lunes**.
3. Pulse **Guardar**.

Todos los días son obligatorios. Cada día acepta un número de 0 en adelante, con hasta 2 decimales. La pantalla no llena ningún valor por usted.

![Crear una fila de horas](recursos/img/turnos/10-horas-crear.png)

Si la pestaña no tiene filas, la pantalla dice **Aún no hay horas de trabajo registradas**. Si tiene permiso de crear, verá el botón **Nueva fila de horas**.

![Horas de trabajo vacías](recursos/img/turnos/11-horas-vacia.png)

### Editar o eliminar una fila de horas

- Pulse **Editar** en la fila para cambiar sus horas y guardar.
- Pulse **Eliminar** en la fila para quitarla. La pantalla pide confirmar. Esta eliminación no tiene bloqueo por uso.

Si solo tiene **Consultar** sobre Horas de trabajo, la pestaña se ve y no tiene botones de crear, editar ni eliminar.

## Cambios de otros usuarios en vivo

Si otro usuario crea, cambia o elimina un turno, la lista se actualiza sola, la fila cambiada se resalta por unos segundos y aparece un aviso. Su búsqueda, su orden y la página en que está se conservan.

Si está en la pestaña **Horas de trabajo** y otro usuario cambia esas horas, la tabla se actualiza. Si está en la pestaña **Turnos**, verá un punto junto al nombre de **Horas de trabajo** que indica que hay cambios.

Si tiene abierto el diálogo de un turno que otro usuario cambió, verá el aviso **Otro usuario modificó este turno mientras lo editabas. Si guardas, reemplazarás sus cambios.** Con el botón **Ver sus cambios** el diálogo se rehace con la versión nueva. Si el turno fue eliminado mientras lo edita, el botón **Guardar** se deshabilita.

## Preguntas frecuentes

**¿Puedo tener un turno que termina al día siguiente?**
Sí. Si la hora final es menor que la hora inicial, la pantalla acepta el horario.

**¿Qué son los conceptos del turno?**
Son lo que el turno aporta al empleado en la nómina. Se generan como conceptos fijos del empleado en la prenómina.

**¿Por qué no veo la pestaña Horas de trabajo?**
Su usuario no tiene permiso de consulta sobre Horas de trabajo. Pida a su administrador que lo revise.

**¿Por qué no veo el botón Nuevo turno?**
Su usuario no tiene permiso para crear turnos. Pida a su administrador que se lo asigne.

**¿Por qué no puedo eliminar un turno?**
Otro módulo de la compañía lo está usando. Mientras esté en uso, no se elimina.

**¿Por qué el concepto dice Concepto no disponible?**
El concepto guardado ya no está en la lista de conceptos de la compañía. Puede dejarlo o elegir otro antes de guardar.
