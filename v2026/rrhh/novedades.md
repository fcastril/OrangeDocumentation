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

## Captura rápida

La **Captura rápida** sirve para registrar **el mismo concepto a muchos empleados a la vez**, por ejemplo las horas extra de toda una quincena o una bonificación general. Es una tabla que se maneja con el teclado, como una hoja de cálculo, y que también puede llenarse desde un archivo de Excel. Al guardar, todos los renglones se crean juntos o no se crea ninguno.

Para registrar un solo renglón, use el formulario de la sección [Renglones del período](#renglones-del-período).

### Requisitos

- El período debe estar **abierto**. En un período acumulado no aparece el botón **Captura rápida**.
- Permiso **Crear** de Novedades: para escribir en la tabla y guardar.
- Permiso **Exportar** de Novedades, además de Crear: para descargar la plantilla y para importar desde Excel. Sin él, esos dos botones no aparecen.
- Permiso **Consultar**: para ver las columnas **Valor hora** y **Valor estimado**.

### Abrir la captura

1. Abra el período desde el listado.
2. En la ficha del período, pulse **Captura rápida**.
3. Se abre la pantalla **Captura rápida**, con el período ya elegido. Sus datos (código, descripción y fechas) solo se leen.
4. Elija el **Concepto**: escriba el código o el nombre y elija de la lista. Al elegirlo se arma la tabla con los empleados del período.
5. Elija **Capturar por**: **Horas** o **Valor**. Por defecto está en **Horas**. El modo se elige para toda la captura, no para cada fila.

![Captura rápida: sin concepto](recursos/img/novedades/23-captura-rapida-sin-concepto.png)


### Quién aparece en la tabla

- Aparecen los empleados **activos** que no se retiraron antes del inicio del período, ordenados por código.
- Si el empleado ya tiene ese concepto en el período, su fila muestra el valor existente con la marca **Ya registrado**. La fila queda bloqueada: no se puede cambiar aquí y no se envía. Para corregirla, use la tabla de renglones de la ficha del período.

Columnas de la tabla:

| Columna | Qué muestra |
|---------|-------------|
| Código y Empleado | Identifican al empleado. |
| Valor hora | Solo en modo **Horas** y con permiso de consulta. |
| Horas o Valor | La columna que usted escribe, según el modo elegido. |
| Valor estimado | Solo en modo **Horas** y con permiso de consulta (vea más abajo). |
| Estado | Icono y texto: **Sin dato**, **Con dato**, **Error**, **Aviso**, **Ya registrado** o **Guardada**. |

![Captura rápida: por horas](recursos/img/novedades/24-captura-rapida-por-horas.png)


### Digitar en la tabla

- Escriba la cantidad en la celda de **Horas** (o de **Valor**).
- **Enter** baja a la fila siguiente y **Mayús + Enter** sube. Las flechas **↓** y **↑** también mueven entre filas.
- **Tab** pasa a la celda siguiente.
- **Esc** restaura el valor de la celda.
- Al moverse con el teclado, las filas **Ya registrado** se saltan.
- Para buscar, escriba en **Buscar filas** el código o el nombre. El filtro **Todas**, **Con dato** o **Con error** reduce la lista. El contador muestra cuántas filas tienen dato.

### Cálculos en la celda

En la celda puede escribir una operación que empiece con `=`, por ejemplo:

- `=8*1,25`
- `120000/30*4`
- `8+2,5`

Puede usar los signos `+`, `-`, `*` y `/`, y paréntesis. Los decimales pueden escribirse con coma o con punto. No se admiten referencias a otras celdas ni funciones como SUMA.

- Al salir de la celda queda el **resultado**, redondeado a 2 decimales.
- Para ver o cambiar la operación, pulse **F2** o vuelva a entrar en la celda.
- Solo se guarda el resultado: al guardar, el sistema recibe el número, no la operación.
- Si la operación no es válida, divide entre cero o da un resultado negativo, la fila muestra un error y no se guarda.

### Valor estimado y totales

- En modo **Horas**, la columna **Valor estimado** es horas × valor hora. Es solo informativa: el importe real lo calcula la Prenómina con el porcentaje del concepto. Bajo la tabla aparece el texto *Informativo: el importe lo calcula la Prenómina con el % del concepto.*
- La fila **Totales**, al pie, muestra la suma de la columna que se captura, la suma del valor estimado y el número de filas con dato.

![Captura rápida: cálculos](recursos/img/novedades/25-captura-rapida-calculos.png)


### Rellenar hacia abajo

Para repetir el mismo valor o la misma operación en varias filas:

1. Escriba el valor (o la operación) en la primera celda.
2. Pulse **Ctrl+D**, o el botón **Rellenar hacia abajo**.

Si antes selecciona varias celdas (con **Mayús + flechas** o **Mayús + clic**), se rellenan solo esas. Si no hay selección, se rellena hasta la última fila visible. Las filas **Ya registrado** no se tocan. Al terminar, la pantalla indica cuántas celdas se rellenaron y cuántas no eran válidas.

![Captura rápida: rellenar hacia abajo](recursos/img/novedades/26-captura-rapida-rellenar-hacia-abajo.png)


### Pegar desde Excel

Copie un bloque de celdas de Excel y péguelo en la columna editable, empezando por la celda activa. Los valores se reparten hacia abajo y las filas bloqueadas no se modifican. Si algún valor no es válido (texto, negativo o con más de 2 decimales), esa celda se marca con error y el resto sí se pega. Si hay valores que no caben en la tabla, el contador lo indica. Las operaciones con `=` también funcionan al pegar.

### Guardar

1. Pulse **Guardar** (el botón indica cuántas filas tienen dato, por ejemplo *Guardar (12 filas)*).
2. Solo se envían las filas con cantidad mayor que 0. Las vacías se ignoran sin error.
3. Mientras se guarda, el botón muestra *Guardando…*.

Si no hay ninguna fila con dato, **Guardar** queda deshabilitado con la pista *Digita al menos una cantidad*. Si hay más de 1.000 filas con dato, aparece el aviso *Son más de 1.000 filas con dato. Guarda en partes.*

**Resultado:**

- **Éxito:** aparece *N renglones creados* y las filas pasan a **Ya registrado**.
- **Aviso sin bloqueo:** si un empleado no tiene valor hora registrado, el renglón se guarda igual y su fila muestra **Aviso** con el texto *Se guardó sin valor hora del empleado: revísalo.*
- **Error:** aparece *Corrige N filas antes de guardar. No se creó ningún renglón.* Cada fila con problema muestra **Error** y su motivo, y el foco va a la primera fila con error. Todo lo digitado se conserva: corrija esas filas y vuelva a guardar.

**Cómo leer los errores por fila:**

| Mensaje | Qué hacer |
|---------|-----------|
| *Escribe una cantidad mayor que 0 con hasta 2 decimales.* | Corrija la cantidad. |
| *El empleado no existe en la compañía.* | Quite la fila o revise el empleado. |
| *El empleado está inactivo o se retiró antes del período.* | Quite la fila: no es elegible para este período. |
| *El empleado está repetido en la captura.* | Deje una sola fila para ese empleado. |
| *El empleado ya tiene este concepto en el período.* | Quite la fila: ya está registrado. |
| *No se pudo guardar. No se creó ningún renglón.* | Intente guardar de nuevo. |

![Captura rápida: guardar con errores](recursos/img/novedades/27-captura-rapida-errores.png)


![Captura rápida: guardado](recursos/img/novedades/28-captura-rapida-guardado.png)


### Importar desde Excel

Requiere el permiso **Exportar**.

1. Pulse **Descargar plantilla**. Se descarga un Excel con las columnas **Documento**, **Código**, **Nombre** y la columna **Horas** o **Valor**, según el modo elegido, con los empleados que pueden capturarse.
2. Llene la columna de Horas o Valor. Las filas vacías se ignoran.
3. Pulse **Importar** y elija el archivo `.xlsx`. Puede tener hasta **1 MB** y **1.000 filas**. El archivo se lee en su navegador.
4. Revise la **vista previa**: muestra *N filas con dato · V válidas · E con error*. Las filas con error aparecen en la tabla **Filas con error (no se cargan)**, con la fila del Excel, el documento y el motivo.
5. Pulse **Cargar en la tabla**. Solo se cargan las filas válidas: reemplazan el valor de esas filas en la tabla, y las demás quedan como estaban.
6. Revise la tabla y pulse **Guardar**.

**Importar no guarda nada.** Solo llena la tabla; los renglones se crean únicamente al pulsar **Guardar**.

Mensajes del archivo:

- *El archivo pesa más de 1 MB.* / *El archivo trae más de 1.000 filas.*
- *0 filas con dato*: el archivo no tiene cantidades. **Cargar en la tabla** queda deshabilitado.
- *El archivo no es .xlsx o no trae el encabezado «Código del empleado» y la columna del modo.* Use la plantilla que descargó.
- *No se pudo validar el archivo. La tabla no cambió.* Inténtelo de nuevo.

Motivos de error por fila en la vista previa:

| Motivo | Qué hacer |
|--------|-----------|
| *El documento del empleado no existe entre los elegibles.* | Revise el documento. Si el empleado no aparece en la tabla, no puede capturarse en este período. |
| *El documento coincide con más de un empleado elegible.* | Revise la fila; no se puede saber a cuál empleado corresponde. |
| *El empleado está repetido en la captura.* | Deje una sola fila por documento. |
| *Escribe una cantidad mayor que 0 con hasta 2 decimales.* | Corrija el valor en el Excel. |
| *El empleado ya tiene este concepto en el período.* | Quite la fila: ya está registrada. |

![Captura rápida: Excel, elegir archivo](recursos/img/novedades/29-captura-rapida-excel-elegir.png)


![Captura rápida: Excel, vista previa con errores](recursos/img/novedades/30-captura-rapida-excel-vista-previa.png)


### Si otro usuario registra al mismo tiempo

La pantalla se actualiza sola:

- Si otro usuario registra el mismo concepto para empleados de la tabla, esas filas pasan a **Ya registrado** y **Sin guardar**. Su valor sigue a la vista, pero no se envía. Aparece el aviso *Otro usuario ya registró a N empleados de este concepto. Tus valores sin guardar siguen a la vista y no se enviarán.*
- Si el período se acumula mientras captura, lo digitado se conserva, pero ya no se puede guardar: *El período fue acumulado. Lo digitado se conserva, pero ya no se puede guardar.*
- Si aun así se envía una fila que ya estaba registrada, el sistema no escribe nada y responde *El empleado ya tiene este concepto en el período.*

![Captura rápida: tiempo real](recursos/img/novedades/31-captura-rapida-tiempo-real.png)


### Confirmaciones

- **Cambiar de concepto o de modo** con valores digitados: aparece *Descartar lo digitado*. Los botones son **Descartar y cambiar** y **Seguir capturando**. Si cambia el modo, la tabla se arma de nuevo.
- **Cancelar** o **Volver a la ficha del período** con valores sin guardar: aparece *Hay valores sin guardar*. Los botones son **Seguir capturando** y **Salir sin guardar**.

![Captura rápida: confirmar cambio de concepto](recursos/img/novedades/32-captura-rapida-confirmar.png)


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
*Extra* y *Liquidación* son casillas del encabezado que se muestran en el listado como Sí o No. *Nómina electrónica* se puede cambiar mientras el período esté abierto.

**¿Puedo cargar muchos renglones a la vez desde Excel?**
Sí, desde la **Captura rápida**, con el permiso de exportar. Descargue la plantilla, llénela e impórtela; antes de cargar la tabla verá la vista previa. Nada se guarda hasta que pulse **Guardar**. Vea la sección [Captura rápida](#captura-rápida).

**¿Por qué un empleado no aparece en la Captura rápida?**
Solo aparecen los empleados activos que no se retiraron antes del inicio del período. Si ya tiene ese concepto en el período, aparece marcado como **Ya registrado**.

**¿Por qué no se creó ningún renglón si solo una fila tenía error?**
Porque el guardado es todo o nada: si una fila tiene un error, la captura completa no se guarda. Corrija las filas marcadas y guarde de nuevo.

---

[Volver al índice de Talento Humano](readme.md) · [Volver a Conceptos permanentes](conceptos-permanentes.md)
