[Regresar a Talento Humano](readme.md)

---

# CARGOS

## Qué es

Los **cargos** son los puestos de trabajo de la compañía, por ejemplo, **Gerente general** o **Analista**. Cada cargo tiene un código y un nombre. Además, cada cargo puede tener **documentos**: los archivos que se entregan a quien ocupa ese cargo, como el manual de funciones.

Desde aquí consulta, crea, edita y elimina los cargos de su compañía, y administra sus documentos.

## Cómo llegar

- Abra **Talento Humano** en el menú principal y luego **Maestros > Cargos**.
- Necesita permiso de **Consultar** sobre Cargos. Si no ve la opción, pida a su administrador que se lo asigne.

## Permisos

- **Consultar**: ve el listado, los documentos de cada cargo y puede abrir los archivos.
- **Crear**: ve el botón **Nuevo cargo** y puede guardar un cargo nuevo.
- **Actualizar**: puede editar un cargo y agregar, editar o quitar sus documentos.
- **Eliminar**: ve el botón **Eliminar** en cada fila.

Si solo tiene **Consultar**, no ve los botones de crear, editar, agregar documentos, quitar documentos ni eliminar. Puede ver la lista, abrir cada cargo en modo **Ver cargo** (solo lectura) y abrir sus documentos.

## Pantalla principal

La pantalla muestra una tabla con las columnas **Código**, **Nombre**, **Documentos** (cuántos documentos tiene el cargo) y **Última modificación**. Al entrar, aparece primero el último cargo registrado.

![Listado de cargos](recursos/img/cargos/01-listado.png)

- **Buscar**: escriba parte del código o del nombre. No importan las mayúsculas ni las tildes.
- **Ordenar**: pulse el encabezado de una columna.
- **Páginas**: la tabla se divide en páginas, con controles de abajo.

Estados de la pantalla:

- **Cargando**: mientras se obtiene la lista.
- **Vacío**: la compañía todavía no tiene cargos. Si tiene permiso de crear, verá el botón **Nuevo cargo**.
- **Sin resultados**: la búsqueda no encuentra nada. Cambie el texto para buscar de nuevo.
- **Error**: la lista no carga. Pulse **Reintentar**.

![Cargos vacíos](recursos/img/cargos/02-vacio.png)

## Crear un cargo

1. Pulse **Nuevo cargo**.
2. Escriba el **Código** y el **Nombre**.
3. Pulse **Guardar**.

![Crear un cargo](recursos/img/cargos/03-crear.png)

Campos:

- **Código**: obligatorio, hasta 10 caracteres. Puede usar letras, números y guiones. Se guarda en mayúsculas.
- **Nombre**: obligatorio, hasta 100 caracteres. No admite comas ni punto y coma.

Si un campo no cumple, el aviso aparece junto a ese campo y el diálogo conserva lo que escribió.

- El código no puede repetirse en la compañía. Si ya existe, la pantalla no guarda y le indica el error junto al código.

![Validación al guardar](recursos/img/cargos/04-crear-validacion.png)

Los documentos se agregan después de guardar el cargo. Mientras el cargo es nuevo, la sección de documentos aparece deshabilitada con el aviso **Guarda el cargo para agregar documentos**.

Si tiene permiso de **Actualizar**, al guardar el cargo nuevo el diálogo se queda abierto en modo edición con el aviso **Cargo {nombre} creado. Ya puedes agregar documentos.** Si solo tiene **Crear**, el diálogo se cierra.

## Ver un cargo (solo Consultar)

Si su usuario tiene solo **Consultar**, en la fila de cada cargo verá el botón **Ver** en lugar de **Editar**. Al pulsarlo, se abre el cargo en modo **Ver cargo**:

- Los datos (**Código** y **Nombre**) se muestran, pero no se pueden cambiar.
- El botón de abajo dice **Cerrar**. No hay **Guardar**.
- La sección **Documentos del cargo** muestra la lista. Puede pulsar **Ver documento** para abrir cada archivo. No hay botones para agregar, editar ni quitar documentos.

![Ver un cargo en modo solo lectura](recursos/img/cargos/13-ver-cargo.png)

Si el perfil tiene **Actualizar**, el botón de la fila es **Editar** y el cargo se abre para cambiarlo.

## Editar un cargo

1. Busque el cargo y pulse **Editar** en su fila.
2. Cambie los datos que necesite.
3. Pulse **Guardar**. Este botón guarda solo los datos del cargo.

Si no cambia nada, la pantalla no guarda nada.

Si cambia el código de un cargo que ya existía, la pantalla le muestra un aviso antes de guardar.

![Editar un cargo](recursos/img/cargos/05-editar.png)

## Documentos del cargo

Los documentos están dentro del diálogo del cargo, debajo de sus datos.

**Los documentos se guardan al instante**, sin esperar a **Guardar** y sin deshacerse con **Cancelar**. La pantalla lo indica con una nota fija.

![Documentos del cargo](recursos/img/cargos/06-documentos-del-cargo.png)

Para cada documento verá su **Descripción**, si se **Adjunta al correo** (Sí o No) y los botones **Ver documento**, **Editar** y **Quitar**. Si el cargo no tiene documentos, la pantalla dice **Este cargo no tiene documentos**.

### Agregar un documento

1. En la sección de documentos, pulse **Nuevo documento**.
2. Escriba la **Descripción**.
3. Elija el **Archivo**.
4. Si el documento debe ir en el correo del empleado, marque **Adjuntar al correo del empleado**.
5. Pulse **Agregar documento**.

![Agregar un documento](recursos/img/cargos/07-documento-agregar.png)

Campos:

- **Descripción**: obligatoria.
- **Archivo**: obligatorio al agregar. Puede ser de tipo PDF, Word (.doc o .docx) o Excel (.xls o .xlsx). Hasta 5 MB.
- **Adjuntar al correo del empleado**: esta marca se guarda, pero por ahora el sistema **no envía correos** desde aquí.

Si el archivo no es de un tipo permitido o pesa más de 5 MB, la pantalla lo indica junto al archivo y no lo guarda.

### Editar un documento

1. Pulse **Editar** en la fila del documento.
2. Cambie la descripción o la marca del correo.
3. Si no elige un archivo nuevo, se conserva el actual. Si elige uno, reemplaza al anterior.
4. Pulse **Guardar documento**.

### Quitar un documento

1. Pulse **Quitar** en la fila del documento.
2. Confirme en la misma fila.

Al quitar un documento, se quita de la lista del cargo. **El archivo guardado no se elimina** del almacenamiento.

![Confirmar quitar un documento](recursos/img/cargos/08-documento-quitar-confirmar.png)

### Ver un documento

Pulse **Ver documento** para abrir el archivo. Se abre con un enlace de corta duración. Si el archivo ya no está en el almacenamiento, la pantalla muestra **Archivo no disponible**. Es un aviso normal y no cierra la pantalla.

### Almacenamiento no disponible

Si en este entorno no está configurada la carga de archivos, la pantalla muestra el aviso **La carga de archivos no está disponible en este entorno** y deshabilita la subida. Puede seguir viendo los documentos, editar su descripción y quitarlos.

![Documentos sin almacenamiento](recursos/img/cargos/09-documentos-sin-almacenamiento.png)

## Eliminar un cargo

1. Pulse **Eliminar** en la fila del cargo.
2. Revise el código y el nombre en el diálogo. Si el cargo tiene documentos, el diálogo indica cuántos se eliminarán con él.
3. Confirme.

![Confirmar eliminar](recursos/img/cargos/10-eliminar-confirmar.png)

Si el cargo ya se usa en otros módulos, por ejemplo porque hay empleados con ese cargo, no se elimina. La pantalla indica que el cargo **tiene información relacionada en otros módulos**. El cargo y sus documentos siguen intactos.

![Cargo en uso](recursos/img/cargos/11-eliminar-en-uso.png)

Esta pantalla no exporta ni importa archivos de Excel.

## Cambios de otros usuarios en vivo

Si otro usuario crea, cambia o elimina un cargo, la lista se actualiza sola, la fila cambiada se resalta por unos segundos y aparece un aviso. Su búsqueda, su orden y la página en que está se conservan.

Si tiene abierto el diálogo de un cargo que otro usuario cambió (incluidos sus documentos), verá el aviso **Otro usuario modificó este cargo mientras lo editabas. Si guardas, reemplazarás sus cambios.** Al pulsar **Ver sus cambios**, el diálogo se rehace con la versión nueva, incluida la lista de documentos. Si el cargo fue eliminado mientras lo edita, el botón **Guardar** se deshabilita.

## Preguntas frecuentes

**¿Por qué no veo el botón Nuevo cargo?**
Su usuario no tiene permiso para crear. Pida a su administrador que se lo asigne.

**¿Por qué no puedo agregar documentos?**
Agregar, editar y quitar documentos requiere permiso de **Actualizar**. Con solo **Consultar** puede ver la lista y abrir los documentos. Si el cargo es nuevo, guárdelo primero.

**¿Por qué el documento dice Archivo no disponible?**
El archivo no está en el almacenamiento. El registro del documento sigue en la lista. Para tenerlo disponible, pulse **Editar** en el documento y elija el archivo otra vez.

**¿Qué pasa si marco Adjuntar al correo del empleado?**
La marca se guarda, pero por ahora el sistema no envía correos desde esta pantalla.

**¿Por qué no puedo eliminar un cargo?**
Otro módulo de la compañía lo está usando, por ejemplo porque hay empleados con ese cargo. Mientras esté en uso, no se elimina.

**¿Se borra el archivo cuando quito un documento?**
No. Quitar un documento solo lo saca de la lista del cargo.
