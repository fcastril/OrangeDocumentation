[Regresar a Talento Humano](readme.md)

---

# CONTRATOS

## Qué es

Los **contratos** son los tipos de contrato que se asignan a los empleados de la compañía, por ejemplo, **Término fijo** o **Término indefinido**. Cada contrato tiene un código y un nombre, y puede tener además el **código de nómina electrónica** que se reporta a la DIAN, un texto y un archivo.

Desde aquí consulta, crea, edita y elimina los contratos de su compañía.

## Cómo llegar

- Abra **Talento Humano** en el menú principal y luego **Maestros > Contratos**.
- Necesita permiso de **Consultar** sobre Contratos. Si no ve la opción, pida a su administrador que se lo asigne.

## Permisos

- **Consultar**: ve el listado. No puede abrir un contrato ni su archivo; para eso necesita **Actualizar**.
- **Crear**: ve el botón **Nuevo contrato**.
- **Actualizar**: puede abrir un contrato, cambiarlo y guardarlo.
- **Eliminar**: ve el botón **Eliminar** en cada fila.

Si solo tiene **Consultar**, no ve los botones de crear, editar ni eliminar.

## Pantalla principal

La pantalla muestra una tabla con las columnas **Código**, **Nombre**, **Código DIAN de nómina electrónica** y **Última modificación**. Si un contrato no tiene código DIAN, la celda muestra un guion (—). Al entrar, aparece primero el último contrato registrado.

![Listado de contratos](recursos/img/contratos/01-listado.png)

- **Buscar**: escriba parte del código, del nombre o del código DIAN. No importan las mayúsculas ni las tildes.
- **Ordenar**: pulse el encabezado de una columna.
- **Páginas**: la tabla se divide en páginas, con controles de abajo.

Estados de la pantalla:

- **Cargando**: mientras se obtiene la lista.
- **Vacío**: la compañía todavía no tiene contratos. Si tiene permiso de crear, verá el botón **Nuevo contrato**.
- **Sin resultados**: la búsqueda no encuentra nada. Cambie el texto para buscar de nuevo.
- **Error**: la lista no carga. Pulse **Reintentar**.

![Contratos vacíos](recursos/img/contratos/02-vacio.png)

## Crear un contrato

1. Pulse **Nuevo contrato**.
2. Escriba el **Código** y el **Nombre**.
3. Si lo sabe, elija el **Código DIAN de nómina electrónica**. Si no, déjelo en **Sin definir**.
4. Si lo necesita, escriba o pegue el **Texto del contrato** y elija el **Archivo del contrato**.
5. Pulse **Guardar**.

![Crear un contrato](recursos/img/contratos/03-crear.png)

Campos:

- **Código**: obligatorio, hasta 5 caracteres. Puede usar letras, números y guiones. Se guarda en mayúsculas.
- **Nombre**: obligatorio, hasta 50 caracteres. No admite comas ni punto y coma.
- **Código DIAN de nómina electrónica**: opcional. Es el tipo de contrato que se reporta a la DIAN en la nómina electrónica. Puede dejarlo sin definir. Las opciones son: 1 - Término fijo, 2 - Término indefinido, 3 - Obra o labor, 4 - Aprendizaje y 5 - Prácticas o pasantías.
- **Texto del contrato**: opcional.
- **Archivo del contrato**: opcional. Puede ser de tipo PDF, Word (.doc o .docx) o Excel (.xls). Hasta 5 MB.

Si un campo no cumple, el aviso aparece junto a ese campo y el diálogo conserva lo que escribió.

- El código no puede repetirse en la compañía. Si ya existe, la pantalla no guarda y le indica el error junto al código.

![Validación al guardar](recursos/img/contratos/04-crear-validacion.png)

## Editar un contrato

1. Busque el contrato y pulse **Editar** en su fila.
2. Cambie los datos que necesite.
3. Pulse **Guardar**.

Puede guardar un contrato que no tenga código DIAN sin tener que elegirlo.

Si no cambia nada, la pantalla no guarda nada.

Si cambia el código de un contrato que ya existía, la pantalla le muestra un aviso antes de guardar.

### Archivo del contrato

Si el contrato ya tiene archivo, el diálogo muestra **Adjunto actual**, con el enlace **Ver archivo**.

- Para cambiarlo, elija otro archivo. El nuevo reemplaza al actual, y el anterior no se borra del almacenamiento.
- Si no elige nada, se conserva el archivo actual.
- Por ahora no se puede quitar un archivo ya guardado. Solo se puede reemplazar.
- Si el archivo no está disponible, la pantalla muestra **Archivo no disponible**. Puede seguir editando el resto del contrato.

Si en este entorno no está configurada la carga de archivos, la pantalla deshabilita el campo de archivo y muestra un aviso. El resto del contrato sigue funcionando.

![Editar un contrato con archivo](recursos/img/contratos/05-editar-con-archivo.png)

## Eliminar un contrato

1. Pulse **Eliminar** en la fila del contrato.
2. Revise el código y el nombre en el diálogo y confirme.

![Confirmar eliminar](recursos/img/contratos/06-eliminar-confirmar.png)

Si el contrato ya se usa en otros módulos, por ejemplo porque otro módulo de la compañía lo está usando, no se elimina. La pantalla indica que el contrato **tiene información relacionada en otros módulos**, y el contrato sigue en la lista.

![Contrato en uso](recursos/img/contratos/07-eliminar-en-uso.png)

Esta pantalla no exporta ni importa archivos de Excel.

## Cambios de otros usuarios en vivo

Si otro usuario crea, cambia o elimina un contrato, la lista se actualiza sola, la fila cambiada se resalta por unos segundos y aparece un aviso. Su búsqueda, su orden y la página en que está se conservan.

Si tiene abierto el diálogo de un contrato que otro usuario cambió, verá el aviso **Otro usuario modificó este contrato mientras lo editabas. Si guardas, reemplazarás sus cambios.** Con el botón **Ver sus cambios** el diálogo se rehace con la versión nueva. Si el contrato fue eliminado mientras lo edita, el botón **Guardar** se deshabilita.

## Preguntas frecuentes

**¿Qué es el código DIAN de nómina electrónica?**
Es el tipo de contrato con el que se reporta el empleado en la nómina electrónica. Es opcional: si no lo conoce, déjelo en **Sin definir** y consúltelo con su contador.

**¿Por qué no veo el botón Nuevo contrato?**
Su usuario no tiene permiso para crear. Pida a su administrador que se lo asigne.

**¿Por qué no puedo eliminar un contrato?**
Otro módulo de la compañía lo está usando. Mientras esté en uso, no se elimina.

**¿Puedo quitar el archivo de un contrato?**
Por ahora no. Puede reemplazarlo por otro archivo.

**¿Qué significa Archivo no disponible?**
El archivo guardado no se encuentra en el almacenamiento. Puede reemplazarlo eligiendo otro archivo al editar el contrato.
