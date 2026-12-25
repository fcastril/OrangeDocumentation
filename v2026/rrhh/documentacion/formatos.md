[Regresar a Talento Humano](../readme.md)

---

# 📘 Formatos

Esta pantalla guarda los **formatos** de Talento Humano de su empresa. Cada documento tiene un **código**, una **descripción** y uno o varios **archivos de versión**, para que todo el equipo use siempre la versión vigente.

> 💡 Cada pestaña del navegador trabaja con **una empresa**. El nombre de la empresa se ve en la barra superior.

> 📘 Pulse el botón **?** junto al título para abrir esta ayuda desde la misma pantalla.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Talento Humano**.
2. Abra el grupo **Documentación** y haga clic en **Formatos**.

Si su usuario no tiene el permiso **Consultar**, la pantalla muestra el aviso **No tienes acceso a esta sección**.

![Sin acceso](recursos/img/documentacion/05-sin-acceso.png)

Permisos de la pantalla:

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver la lista y abrir o descargar los archivos. Sin este permiso la pantalla muestra "No tienes acceso a esta sección". |
| **Crear** | Ver el botón **Nuevo documento** y guardar un formato nuevo. |
| **Actualizar** | Editar la descripción y el código del formato, agregar versiones y editar versiones. |
| **Eliminar** | Quitar una versión y eliminar el formato completo. Sin este permiso esas acciones no aparecen. |

Con solo **Consultar**, la pantalla muestra los documentos en modo de lectura.

---

## 🖥️ Pantalla principal

La pantalla muestra una tabla con un renglón por formato.

| Columna | Qué significa |
|---------|---------------|
| **Acciones** (primera) | Botones de cada renglón: **Editar** (o **Ver**, si no tiene Actualizar), **Abrir archivo** y **Eliminar** (solo con ese permiso). |
| **Código** | Identificador del formato. Siempre va en mayúsculas. |
| **Descripción** | Para qué sirve el formato. |
| **Última versión** | Número de la versión más reciente. Si el formato aún no tiene versiones, aparece la marca **Sin versión**. |
| **Archivo** | Nombre y extensión del archivo de la última versión. |
| **Usuario** | Quién guardó la última versión. |
| **Fecha** | Cuándo se guardó, en la zona horaria de su empresa. |

Arriba de la tabla encontrará:

- **Nuevo documento** (verde): abre el formulario para guardar un formato nuevo. Solo aparece con el permiso **Crear**.
- **Buscar**: escriba una parte del código, de la descripción o del nombre del documento. La tabla se filtra mientras escribe.
- **Versiones**: filtro con dos opciones, **Todos** y **Solo sin versión**. Use **Limpiar filtros** para volver a ver todo.
- El contador de documentos de la sección y el indicador de actualización en vivo.

![Lista de formatos](recursos/img/documentacion/03-lista-formatos.png)

Si la sección no tiene formatos todavía, verá el mensaje **Aún no hay documentos**. Con el permiso **Crear** le indica que guarde el primero.

---

## ➕ Crear un formato

1. Con el permiso **Crear**, haga clic en **Nuevo documento**.
2. En **Datos del documento**, escriba:
   - **Código** (hasta 40 caracteres). Se guarda en mayúsculas y no puede repetirse en la misma sección. Por ejemplo, FOR-001.
   - **Descripción** (hasta 300 caracteres). Por ejemplo, "Formato de solicitud interna".
3. En **Primera versión**, escriba:
   - **Número de versión**: un número entero mayor que cero, por ejemplo 1.
   - **Nombre del documento**: el nombre con el que se identifica el archivo, por ejemplo "Solicitud interna v1".
   - **Archivo**: arrastre el archivo al recuadro o haga clic para elegirlo. Puede ser Word, Excel o PDF, de hasta 20 MB.
4. Haga clic en **Guardar**.

> 💡 Puede guardar el formato **sin archivo** y subirlo después desde **Editar**. El formato aparecerá en la lista con la marca **Sin versión**.

![Nuevo formato](recursos/img/documentacion/07-dialogo-crear.png)

Si deja campos obligatorios vacíos, la pantalla los marca antes de guardar.

![Faltan datos](recursos/img/documentacion/08-dialogo-faltan-datos.png)

Si el código ya existe en la sección, verá el aviso de código repetido. Use otro código o abra el existente con **Editar**.

![Código repetido](recursos/img/documentacion/09-codigo-duplicado.png)

---

## ✏️ Editar el formato

1. En la fila del formato, haga clic en **Editar** (con el permiso **Actualizar**). Si solo tiene **Consultar**, el botón se llama **Ver** y no permite cambios.
2. Cambie la **Descripción** si lo necesita.
3. Si cambia el **Código**, la pantalla le pide confirmar el cambio. Las versiones y sus archivos **no se renombran**.
4. Revise la tabla **Versiones**. Las más recientes aparecen primero.
5. Haga clic en **Guardar** para confirmar los cambios.

![Editar formato](recursos/img/documentacion/11-dialogo-editar.png)

El diálogo muestra un aviso con el resultado. Si otra persona cambió el formato mientras lo tenía abierto, verá el aviso y puede revisar los datos antes de guardar.

---

## 🗂️ Agregar, editar y quitar versiones

Una versión es un archivo con su número, su nombre y la fecha en que se guardó. Un formato puede tener varias versiones; la lista siempre muestra la última.

**Agregar una versión**

1. Abra el formato con **Editar**.
2. En **Versiones**, haga clic en **Agregar versión**.
3. Escriba el **Número de versión** (no puede repetir uno que ya existe), el **Nombre** y elija el **Archivo**.
4. Haga clic en **Guardar versión**. El aviso confirma que la versión quedó guardada.

![Agregar versión](recursos/img/documentacion/12-agregar-version.png)

**Editar una versión**

1. En la fila de la versión, haga clic en **Editar versión**.
2. Cambie el número, el nombre o el archivo. Si no elige otro archivo, se conserva el que ya estaba guardado.
3. Haga clic en **Guardar versión**.

**Quitar una versión**

1. En la fila de la versión, haga clic en **Quitar versión** (con el permiso **Eliminar**).
2. Confirme en el aviso. Se quitan la versión y su archivo; **las demás versiones no cambian**.

> ⚠️ Quitar una versión no se puede deshacer. Si necesita el archivo, descárguelo antes.

---

## 👁️ Ver y descargar los archivos

- **PDF**: haga clic en **Abrir archivo** en la lista (o en **Ver** de la versión, en el diálogo). El PDF se abre en una pestaña nueva del navegador.
- **Word y Excel**: no se abren en el navegador. Haga clic en **Descargar versión** para guardarlos en su equipo.

Si su navegador bloquea la pestaña, verá el aviso **Tu navegador bloqueó la pestaña**. Permita las ventanas emergentes para este sitio o use el botón **Descargar**.

---

## 🗑️ Eliminar el formato

1. En la fila del formato, haga clic en **Eliminar** (con el permiso **Eliminar**).
2. Lea el aviso: se borran el formato, **todas** sus versiones y sus archivos.
3. Confirme con **Eliminar**.

![Eliminar formato](recursos/img/documentacion/13-eliminar-documento.png)

> ⚠️ Esta acción **no se puede deshacer**. Si solo quiere quitar una versión vieja, use **Quitar versión** en su lugar.

---

## 📐 Límites de los archivos

| Qué | Límite |
|-----|--------|
| Tipos de archivo | Word (**.doc**, **.docx**), Excel (**.xls**, **.xlsx**) y PDF (**.pdf**) |
| Tamaño | Hasta **20 MB** por archivo |

El sistema revisa el contenido del archivo, no solo su extensión. Un archivo renombrado (por ejemplo, un Word con extensión .pdf) será rechazado.

![Archivo no permitido](recursos/img/documentacion/10-archivo-no-permitido.png)

---

## 🔁 Cambios hechos por otras personas

La lista se actualiza sola cuando otra persona crea, cambia o elimina un formato. Verá un aviso breve y la fila cambiada se resalta.

Si otra persona elimina el formato que usted tiene abierto, el diálogo le avisa y no le deja guardar. Cierre el diálogo para volver a la lista.

Si la conexión se corta, la pantalla indica que está reconectando. Cuando vuelva la conexión, la lista se actualiza.

---

## ⚠️ Mensajes frecuentes y qué hacer

| Mensaje | Qué significa | Qué hacer |
|---------|---------------|-----------|
| **Escribe el código del documento.** | Falta el código. | Escriba el código y guarde de nuevo. |
| **El código admite hasta 40 caracteres.** | El código es demasiado largo. | Use un código más corto. |
| **La descripción admite hasta 300 caracteres.** | La descripción es demasiado larga. | Resuma la descripción. |
| **Indica el número de versión.** | Falta el número de versión. | Escriba el número (por ejemplo, 1). |
| **El número de versión debe ser un entero mayor que 0.** | El número no es válido. | Use 1, 2, 3… |
| **Ya existe un documento con ese código en esta sección.** | Otro formato ya usa ese código. | Use otro código o abra el existente con **Editar**. |
| **Este documento ya tiene esa versión. Usa otro número.** | Ya existe esa versión. | Use el siguiente número disponible. |
| **El archivo pesa más de 20 MB.** | El archivo es demasiado grande. | Reduzca el archivo o guárdelo en un formato más liviano. |
| **Solo se aceptan archivos Word, Excel o PDF.** | El tipo de archivo no está permitido. | Convierta el archivo a Word, Excel o PDF. |
| **El contenido no corresponde al tipo de archivo.** | El archivo está dañado o tiene otra extensión. | Abra el archivo en su programa y guárdelo de nuevo. |
| **El almacenamiento de archivos no está disponible por ahora.** | El sistema no puede guardar archivos en este momento. | Guarde sin archivo y súbalo más tarde. |
| **El documento ya no existe.** | Otra persona lo eliminó. | Cierre el diálogo y revise la lista. |
| **Esta versión no tiene archivo disponible.** | La versión no tiene archivo guardado. | Agregue el archivo con **Editar versión**. |
| **No tienes permiso para hacer esto.** | Su usuario no tiene el permiso necesario. | Pida a un administrador que le dé el permiso. |
| **No pudimos guardar. Inténtalo de nuevo.** | Hubo un problema al guardar. Nada quedó a medias. | Espere un momento e intente de nuevo. |
| **No pudimos cargar los documentos** | La lista no llegó desde el servidor. | Revise su conexión y haga clic en **Reintentar**. |
| **No tienes acceso a esta sección.** | No tiene permiso de **Consultar**. | Pida a un administrador que se lo dé. |

---

## ❓ Preguntas frecuentes

**¿Por qué no veo el botón Nuevo documento?**
Su usuario no tiene el permiso **Crear** en esta sección. Pida el permiso a un administrador.

**¿Qué hago si me equivoqué en el código?**
Abra el formato con **Editar**, corrija el **Código** y confirme en el aviso **Cambiar el código**. Las versiones y sus archivos conservan su nombre.

**¿Qué significa «Sin versión»?**
El formato existe, pero todavía no tiene ningún archivo guardado. Use **Editar** y **Agregar versión** para subirlo.

**¿Qué pasa con las versiones anteriores cuando agrego una nueva?**
Se conservan. La lista muestra la más reciente en la columna **Última versión**.

**¿Puedo dejar varias versiones con el mismo número?**
No. Cada número de versión es único dentro del formato.

**¿Puedo recuperar un formato o una versión eliminados?**
No. Antes de eliminar, descargue los archivos que necesite.

**¿Por qué el PDF no se abre?**
Su navegador probablemente bloqueó la pestaña. Permita las ventanas emergentes para este sitio o use el botón **Descargar**.

**¿Se ve lo que cambian otras personas?**
Sí. La lista se actualiza en vivo. Si el formato que tiene abierto fue eliminado, el diálogo se lo avisa.

**¿Las fechas están en mi hora local?**
Se muestran en la zona horaria de su empresa.

---

[Regresar a Talento Humano](../readme.md)
