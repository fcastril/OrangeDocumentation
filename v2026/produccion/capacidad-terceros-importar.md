[Regresar a Capacidad de terceros y planta](capacidad-terceros.md)

---

# Importar capacidad desde Excel

*[Captura pendiente: importar, paso 1 (09-importar-paso1)]*

---

## Descripción

Sirve para cargar **muchas capacidades a la vez** desde un archivo de Excel. Es útil cuando hay talleres que no tienen historial y hay que registrar su capacidad a mano.

El proceso tiene **tres pasos**. Nada se guarda hasta que usted confirma en el paso 2.

---

## Acceso

1. Entre a **Producción** › **Maestros** › **Capacidad de terceros y planta**.
2. Haga clic en **Importar capacidad**.

El botón solo aparece si tiene el permiso **Exportar** de esta pantalla.

---

## Antes de empezar

- Use un archivo **.xlsx** (Excel). No sirven otros formatos.
- El archivo no puede pesar más de **1 MB** ni tener más de **1.000 filas**.
- Para cruzar cada fila con su recurso use:
  - **NIT**, para los talleres externos.
  - **Código**, para los recursos internos de planta.
- Use la plantilla que descarga en el paso 1. Así tendrá las columnas correctas.

---

## Paso 1 de 3: descargar la plantilla y elegir el archivo

1. Haga clic en **Descargar plantilla**. Se descarga un archivo de Excel con las columnas.
2. Llene la plantilla y guárdela como **.xlsx**.
3. Haga clic en **Elegir otro archivo** (o en la zona de archivo) y seleccione su archivo.

El archivo se lee en su navegador. Mientras lo lee, verá «Leyendo el archivo…».

### Columnas de la plantilla

| Columna | Qué escribir |
|---------|--------------|
| **NIT o código** | El NIT del taller externo, o el código del recurso interno. Es obligatorio. |
| **Rendimiento** | Unidades que produce por unidad de tiempo (la de su compañía). |
| **Eficiencia** | De 1 a 100. Si la deja vacía, se toma 100. |
| **Capacidad de trabajo** | Solo si el trabajo se mide por tiempo estándar. |
| **Lotes máximos** | Número entero de lotes a la vez. |
| **Unidades pendientes máx.** | Tope de unidades pendientes (opcional). |
| **Vigente desde** | Fecha desde la que rige la capacidad. Use aaaa-mm-dd; si la deja vacía, se toma hoy. |
| **Motivo** | Por qué se carga (opcional). |

Debe haber al menos **rendimiento** o **lotes máximos** en cada fila. Los decimales pueden llevar coma o punto.

### Si el archivo no se puede usar

Verá el aviso **No se pudo leer el archivo** con la razón:

- «El archivo no es un Excel (.xlsx) válido.»
- «El archivo pesa más de 1 MB.»
- «El archivo no tiene filas con datos.»
- La columna obligatoria no está, o hay más de 1.000 filas.

Corrija el archivo y elija otra vez.

---

## Paso 2 de 3: revisar antes de importar

*[Captura pendiente: vista previa con errores por fila (10-importar-vista-previa)]*

Después de leer el archivo, el sistema la valida **sin escribir nada**. Verá un resumen:

- **N se crean**: recursos nuevos.
- **N se actualizan**: recursos que ya existen y recibirán una versión nueva de su capacidad.
- **N con error**: filas que no se pueden importar.

Use el filtro **Filas a mostrar** para ver **Todas** o solo las **Con error**. En la columna **Qué corregir** verá el motivo de cada fila. Por ejemplo:

- «El NIT no existe en Terceros: créalo primero.»
- «Falta el rendimiento o los lotes simultáneos.»
- «La fecha no se entiende: «…». Usa aaaa-mm-dd.»

Para corregir las filas con error, haga clic en **Descargar errores**. Se descarga un Excel solo con esas filas y su motivo. Corríjalas en su archivo y vuelva a elegirlo.

Haga clic en **Importar N filas** para continuar. Las filas con error no se importan.

### Si los datos cambiaron mientras revisaba

Si otra persona cambió recursos o capacidades mientras usted revisaba, verá: «Los datos cambiaron desde la vista previa». **No se guardó nada.** Haga clic en **Volver a validar** para revisar el archivo de nuevo.

---

## Paso 3 de 3: resultado

*[Captura pendiente: resultado de la importación (11-importar-resultado)]*

Verá el resumen de lo que pasó:

> Se importaron: 4 creadas y 2 actualizadas; 2 quedaron sin importar.

Si alguna fila quedó sin importar, use **Descargar errores** para verla con su motivo. Use **Importar otro archivo** para cargar otro.

---

## Cambios de otros usuarios (en vivo)

El listado de la pantalla se actualiza solo cuando otra persona cambia un recurso. Si ocurre mientras importa, el sistema le avisa y le pide volver a validar.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No se pudo leer el archivo» | Guárdelo como .xlsx, con menos de 1 MB y 1.000 filas. Use la plantilla. |
| «Falta el NIT o el código de la fila.» | Escriba el NIT (externos) o el código (internos) en esa fila. |
| «El NIT no existe en Terceros: créalo primero.» | Cree el tercero en Terceros y vuelva a validar. |
| «Los datos cambiaron desde la vista previa» | Pulse **Volver a validar**. |

---

## Preguntas frecuentes

### ¿Puedo importar el mismo archivo dos veces?

Sí, pero cada importación crea una **versión nueva** de la capacidad de los recursos que aparecen en el archivo. Revise antes de volver a importar.

### ¿Por qué una fila dice «Se actualiza»?

Porque el recurso ya existe. La capacidad anterior se conserva como versión anterior.

### ¿Qué pasa con los talleres que no están en el archivo?

No cambian.

---

[Regresar a Capacidad de terceros y planta](capacidad-terceros.md)
