[Regresar a Talento Humano](readme.md)

---

# NOVEDADES

## Qué es

Las novedades son las horas extra, bonificaciones y descuentos de los empleados que se capturan **por período**. Están en la opción 111 (Novedades), dentro de **Movimientos** de Talento Humano.

Un **período de novedades** agrupa las novedades de un corte de nómina (por ejemplo, una quincena). Dentro de cada período registra renglón por renglón qué le corresponde a cada empleado. Cuando la **prenómina** (opción 113 (Prenómina)) toma un período, lo acumula y ya no se puede cambiar.

### Qué ve cada permiso

- **Consultar:** ve el listado de períodos y puede abrir los períodos para leerlos.
- **Crear:** ve el botón **Nuevo período** y puede crear períodos y agregar renglones.
- **Actualizar:** puede cambiar un período abierto y sus renglones.
- **Eliminar:** ve la acción de eliminar un período abierto.

Con solo **Consultar**, la fila muestra **Ver** en lugar de **Abrir**, la ficha se abre en solo lectura y no aparecen los botones de guardar, agregar o eliminar.

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para ver las novedades.*

### Pantalla principal

Arriba aparecen el título **Novedades**, el indicador **En vivo**, el botón **Nuevo período** (solo con permiso de crear) y el filtro **Todos / Abiertos / Acumulados**, que viene en **Todos**. Es solo un filtro de vista. Use el buscador para encontrar un período por código o descripción; no distingue mayúsculas ni tildes. El listado empieza ordenado por fecha inicial, del más reciente al más antiguo.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Código | El código del período, en mayúsculas. |
| Descripción | El nombre del período. |
| Fecha inicial, Fecha final, Fecha contable | Las fechas del período. |
| Extra, Liquidación | **Sí** o **No**. |
| Estado | **Abierto** o **Acumulado**, siempre con texto. |

El listado no muestra importes.

En pantallas pequeñas, cada período se muestra como una tarjeta: el código y el estado en la primera línea, la descripción y la fecha inicial en la segunda.

![Listado](recursos/img/novedades/01-listado.png)

Si no hay períodos todavía, la pantalla dice *Aún no hay períodos de novedades* y, con permiso de crear, ofrece el botón **Nuevo período**. Si el filtro no encuentra nada, lo indica. Si la carga falla, aparece el botón **Reintentar**.

### Abierto y acumulado

- **Abierto:** puede cambiar el encabezado, agregar, editar y borrar renglones, y eliminar el período (con permiso).
- **Acumulado:** la prenómina ya lo tomó. **Solo se puede consultar.** No se puede cambiar, ni agregar o borrar renglones, ni eliminar. Aunque tenga esos permisos, la fila muestra **Ver** y no **Editar** ni **Eliminar**.

Un período acumulado no cambia aunque se abra por dirección directa: la ficha aparece en solo lectura con el aviso *Este período ya fue acumulado: solo se puede consultar.*

![Período acumulado en solo lectura](recursos/img/novedades/11-acumulado-solo-lectura.png)

---

## Crear un período

1. Pulse **Nuevo período**. Se abre la ficha **Nuevo período**, con el cursor en **Código**.
2. Escriba el **Código**: hasta 10 letras, números o guiones. Se guarda en mayúsculas.
3. Escriba la **Descripción**: hasta 50 caracteres, sin comas ni punto y coma.
4. Elija la **Fecha inicial** y la **Fecha final**. La final no puede ser anterior a la inicial.
5. Elija la **Fecha contable**. Debe caer **dentro** del período.
6. Elija el **Método de pago** de la lista.
7. Marque **Extra**, **Liquidación** o **Nómina electrónica** si corresponde (ver las preguntas frecuentes).
8. Pulse **Guardar período**. Se muestra **Período {código} creado.**

Después de guardar, la ficha queda abierta y ya puede agregar renglones. **Primero se guarda el período y luego se agregan los renglones**: el bloque de renglones aparece bloqueado con el aviso *Guarda el período para agregar renglones* hasta que el período exista.

![Nuevo período](recursos/img/novedades/06-nuevo-periodo.png)

![Errores al guardar](recursos/img/novedades/07-validacion-vacio.png)

### Errores al escribir

Si falta un dato o no es válido, el sistema no guarda nada y muestra el resumen **Revisa estos datos antes de guardar:** con un enlace a cada campo. Los mensajes indican qué corregir, por ejemplo:

- *Usa solo letras, números y guion (máximo 10).*
- *Ya existe un período con este código.*
- *No uses comas ni punto y coma.*
- *La fecha final no puede ser anterior a la inicial.*
- *La fecha contable debe estar dentro del período.*
- *Elige el método de pago.*

Un código repetido solo se revisa al crear o al cambiar el código. Si el período ya tenía un código repetido de antes, puede editar los demás datos sin problema.

---

## Editar el encabezado

1. En la fila, pulse **Abrir** (período abierto y con permiso de actualizar).
2. Cambie los datos que necesite.
3. Pulse **Guardar período**. Se muestra **Período guardado.**

El botón **Cancelar cambios** descarta lo que escribió y deja el período como estaba.

El encabezado y los renglones se guardan por separado: guardar el encabezado no guarda los renglones, y guardar un renglón no cambia el encabezado.

### Método de pago fuera del catálogo

Si el período es antiguo y tiene un método de pago que ya no está en la lista, aparece con el código y la nota *(fuera del catálogo)*. Puede seguir editando los demás datos. Si el método está vacío en un período abierto, debe elegir uno para guardar.

### Datos históricos por revisar

Algunos períodos antiguos tienen datos que no cumplen las reglas de hoy. Se muestran completos, sin error, y aparece el recuadro **Datos históricos por revisar** con las situaciones presentes:

- *Este período no tiene método de pago.*
- *La fecha contable queda fuera del rango del período.*
- *Hay otro período con el mismo código.*

Estos avisos no le impiden guardar otros datos. Solo se exige corregir lo que usted cambia. En un período acumulado solo se muestran, sin exigir nada.

![Datos históricos](recursos/img/novedades/12-datos-historicos.png)

---

## Renglones del período

Un renglón es la novedad de un empleado: empleado, concepto y **horas o valor**. Los renglones aparecen debajo del encabezado.

### Agregar un renglón

1. Elija el **Empleado**. Escriba el código o el nombre y elija de la lista.
2. Elija el **Concepto**. Al elegirlo, debajo del campo aparece su tipo: *Tipo del concepto: Devengado* (o Deducible, o No aplica).
3. Escriba **Cantidad de horas** **o** **Valor**, no los dos. Al escribir en uno, el otro se deshabilita y dice *Escribe horas o valor, no ambos.*
4. Pulse **Agregar renglón**. Se muestra **Renglón guardado.** El renglón aparece en la tabla y el cursor vuelve a **Empleado**.

El editor dice *El tipo y el valor hora los toma el sistema al guardar.* Usted no los escribe: el sistema toma el tipo del concepto y el valor hora del empleado.

Reglas:

- Empleado y Concepto son obligatorios.
- Horas y valor no pueden ser negativos, y admiten hasta 2 decimales.
- Las horas no pueden pasar de 9.999,99.
- El valor no puede pasar de 999.999.999.999,99.
- Si escribe 0 en horas y en valor, aparece *Escribe las horas o el valor.*

![Renglón](recursos/img/novedades/14-renglon-agregar-por-horas.png)

### Editar y eliminar un renglón

- **Editar:** en la fila, pulse **Editar**. Los datos pasan al editor. Cambie lo necesario y pulse **Guardar cambios**. Para salir sin guardar, pulse **Cancelar**.
- **Eliminar:** en la fila, pulse **Eliminar**. Confirme en **¿Eliminar el renglón de [empleado] · [concepto]?** con **Eliminar renglón**. El foco inicial está en **Cancelar**. Se muestra **Renglón eliminado.**

Solo se puede editar o eliminar en un período abierto y con el permiso correspondiente.

### Avisos por renglón

Algunos renglones muestran un aviso en la columna **Avisos**. **Los avisos solo informan: no impiden guardar.**

- **Repetido:** el mismo empleado y concepto aparecen más de una vez en el período. Revise que no sea un error, porque la prenómina podría contarlos dos veces.
- **Empleado inactivo:** el empleado ya no está activo en la compañía.
- **Sin valor hora:** el renglón tiene horas, pero el empleado no tiene valor hora registrado. Revise su valor hora antes de la prenómina.
- **Sin horas ni valor:** dato antiguo con horas y valor en cero.
- **Tipo distinto del concepto:** dato antiguo; el tipo guardado en el renglón ya no coincide con el del concepto. Se corrige al editar el renglón.

Cuando guarda un renglón con avisos, se muestra **Guardado con avisos** con la lista, y el aviso queda visible hasta su siguiente acción.

![Renglones con avisos](recursos/img/novedades/16-renglones-con-avisos.png)

### Tabla de renglones

La tabla muestra: **Cód. empleado**, **Empleado**, **Vr. hora**, **Cód. concepto**, **Concepto**, **Tipo** (Devengado, Deducible o No aplica), **Horas**, **Valor** y **Avisos**. Puede buscar por empleado o concepto, ordenar y cambiar de página.

Si el período no tiene renglones, la pantalla dice *Este período aún no tiene renglones* y le indica que use el formulario de arriba.

![Renglones](recursos/img/novedades/13-renglones.png)

---

## Eliminar un período

Solo se puede eliminar un período **abierto**, con permiso de eliminar. Puede hacerlo desde la fila del listado o desde la ficha con **Eliminar período**.

El diálogo dice cuántos renglones se borrarán:

*¿Eliminar el período {código}? Se borrarán el período y sus {n} renglones. Esta acción no se puede deshacer.*

Si el período no tiene renglones, dice que se borrará solo el período.

Pulse **Eliminar período** para confirmar, o **Cancelar** para salir sin cambiar nada. Se muestra **Período eliminado.** y vuelve al listado.

![Eliminar](recursos/img/novedades/17-eliminar-periodo.png)

### No se puede eliminar

- **El período está en uso en otros módulos:** *No se puede eliminar: tiene información relacionada en otros módulos. El período y sus renglones siguen intactos.* No se borra nada.
- **El período ya fue acumulado:** *El período ya fue acumulado y no se puede eliminar.* La pantalla se actualiza.

![Eliminar en uso](recursos/img/novedades/18-eliminar-en-uso.png)

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario crea, modifica o elimina períodos o renglones. No se pierde su trabajo: un cambio de otro usuario nunca reemplaza lo que usted está escribiendo sin avisarle.

- **En el listado:** los períodos nuevos o cambiados aparecen solos, con un resalte breve. Por ejemplo, *Otro usuario creó el período {código}.*
- **En la ficha:** si otro usuario modifica el período mientras lo edita, verá *Otro usuario modificó este período.* Con **Ver sus cambios** carga la versión nueva. Si tenía cambios sin guardar en el encabezado, se avisa antes de reemplazarlos.
- **Si otro usuario elimina el período:** *Otro usuario eliminó este período. Ya no se puede guardar.* **Guardar período** queda deshabilitado.
- **Si el período pasa a acumulado mientras lo edita:** la ficha pasa a solo lectura con el aviso de período acumulado.
- **En los renglones:** la tabla se actualiza en silencio. Si el renglón que está editando cambió, verá *Otro usuario cambió este renglón.* Si lo eliminaron, verá *Este renglón ya no existe* y **Guardar cambios** queda deshabilitado.

![Otro usuario modifica](recursos/img/novedades/19-otro-usuario-modifica.png)

![Editando y lo eliminaron](recursos/img/novedades/20-editando-y-lo-eliminaron.png)

### Conflicto con la prenómina

Si la prenómina acumula el período mientras usted guarda un cambio, el cambio no se guarda. Aparece el aviso: *El período fue acumulado mientras lo editabas. No se guardó este cambio.* La ficha pasa a solo lectura y los cambios no guardados se pierden. Revise el período antes de volver a intentarlo.

![Conflicto con la prenómina](recursos/img/novedades/21-conflicto-prenomina.png)

---

## Preguntas frecuentes

**¿Qué es un período y para qué sirve?**
Es el contenedor de las novedades de un corte de nómina. Sus renglones alimentan la prenómina (opción 113 (Prenómina)).

**¿Por qué primero se guarda el período y después los renglones?**
Porque cada renglón pertenece a un período que ya debe existir. Por eso el bloque de renglones se activa después de guardar el encabezado.

**¿Por qué no puedo cambiar un período acumulado?**
Porque la prenómina ya lo tomó. Por eso la pantalla lo deja solo para consulta.

**¿Por qué no puedo eliminar un período con nómina u otras operaciones?**
Porque tiene información relacionada en otros módulos. Borrarlo dejaría esos registros sin respaldo. El sistema lo impide y no borra nada.

**¿Por qué debo escribir horas o valor, pero no los dos?**
Cada renglón es una sola novedad: o son horas (que se valoran con el valor hora del empleado) o es un valor fijo. Escribir los dos mezclaría ambas formas.

**¿De dónde salen el tipo del concepto y el valor hora?**
El sistema los toma al guardar: el tipo del concepto que eligió y el valor hora vigente del empleado. Usted no los escribe.

**¿Qué pasa si el empleado está inactivo?**
El renglón se puede guardar, pero aparece el aviso *Empleado inactivo.* Revise si corresponde.

**¿Qué significan Extra, Liquidación y Nómina electrónica?**
*Extra* y *Liquidación* son casillas del encabezado que se muestran en el listado como Sí o No. *Nómina electrónica* se puede cambiar mientras el período esté abierto. [Pendiente de confirmar con el propietario: la descripción de cada casilla y su efecto en la prenómina.]

**¿Puedo exportar o importar los renglones?**
No. Esta pantalla no tiene exportar ni importar.

---

[Volver al índice de Talento Humano](readme.md) · [Volver a Conceptos permanentes](conceptos-permanentes.md)
