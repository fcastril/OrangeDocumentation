[Regresar a Talento Humano](readme.md)

---

# INCAPACIDADES

## Qué es

Las incapacidades registran los días que un empleado no puede trabajar por enfermedad. Cada una tiene el empleado, la fecha inicial y la fecha final, el concepto de incapacidad y un motivo opcional. Están en la opción 282 (Incapacidades), dentro de **Movimientos** de Talento Humano.

**Importante:** una incapacidad **no crea novedades de nómina**. La [prenómina](prenomina.md) lee las incapacidades directamente. Por eso, cada vez que registra, cambia o elimina una incapacidad, puede cambiar la nómina que calcule después.

### Qué ve cada permiso

- **Consultar:** ve el listado de incapacidades de la compañía.
- **Crear:** ve el botón **Nueva incapacidad** y puede registrar incapacidades.
- **Actualizar:** ve la acción **Editar** en cada fila y puede cambiarla, según el bloqueo que se explica abajo.
- **Eliminar:** ve la acción **Eliminar** en cada fila, cuando la incapacidad no está bloqueada.

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Pantalla principal

Arriba aparecen el título **Incapacidades**, el indicador **En vivo** y, con permiso de crear, el botón **Nueva incapacidad**. El buscador encuentra por documento, nombre o motivo.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Empleado | El empleado de la incapacidad. |
| Fecha inicial | El primer día de la incapacidad. |
| Fecha final | El último día de la incapacidad. |
| Concepto | El concepto de incapacidad que se usó. |
| Motivo | El motivo, si se escribió. |

Las acciones están en la primera columna.

Si el empleado o el concepto de una incapacidad antigua ya no existe, la columna muestra *Ya no existe* con su número interno. Puede eliminar el registro o avisar a soporte.

![Listado](recursos/img/incapacidades/01-listado.png)

Si no hay incapacidades, la pantalla dice *No hay incapacidades registradas*. Si la carga falla, aparece *No fue posible cargar la información* con el botón **Actualizar**.

### Bloqueo de cada incapacidad

El sistema decide cuánto se puede cambiar cada incapacidad, según si su período de nómina ya se acumuló:

- **Sin bloqueo:** puede editar todos los datos y eliminar la incapacidad.
- **Bloqueo parcial:** una parte ya se acumuló en la nómina. Solo puede cambiar el **Motivo** y la **Fecha final**, y no puede eliminarla. Aparece el aviso *Una parte ya se acumuló en la nómina. Solo puedes cambiar el motivo y la fecha final.*
- **Bloqueo total:** la incapacidad ya se acumuló. No se puede editar ni eliminar. La acción aparece deshabilitada con el motivo *El período de nómina de esas fechas ya se acumuló.*

---

## Registrar una incapacidad

1. Pulse **Nueva incapacidad**. Se abre la ventana **Nueva incapacidad**.
2. Elija el **Empleado**. Escriba el código o el nombre para buscarlo.
3. Elija el **Concepto de incapacidad**. Solo aparecen los conceptos marcados como incapacidad de la compañía.
4. Escriba la **Fecha inicial** y la **Fecha final**.
5. Si lo desea, escriba el **Motivo**.
6. Pulse **Guardar**. Para salir sin guardar, pulse **Cancelar**.

El empleado, el concepto, la fecha inicial y la fecha final son obligatorios. Si falta uno, aparece el mensaje junto al campo, por ejemplo *Elige el concepto.*

Si la fecha final es anterior a la inicial, el sistema no guarda y dice *La fecha final no puede ser anterior a la inicial.* Si las dos fechas son iguales, la incapacidad es de un solo día y se guarda.

Al guardar, aparece *Incapacidad guardada.*

Si la incapacidad se cruza con otra del mismo empleado, se guarda igual y aparece el aviso *Se guardó, pero se cruza con otra incapacidad del mismo empleado.* Revise las fechas.

Si parte de las fechas ya se acumuló en la nómina, aparece el aviso *Parte de las fechas ya se acumuló: lo acumulado no se recalcula.* La parte acumulada no cambia; solo la parte nueva entra en la próxima prenómina.

Si todas las fechas caen en un período ya acumulado, el sistema no guarda y dice *El período de nómina de esas fechas ya se acumuló.*

![Crear](recursos/img/incapacidades/02-crear.png)

---

## Editar una incapacidad

1. En la fila, pulse **Editar**. Se abre la ventana **Editar incapacidad**.
2. Cambie los datos que permita el bloqueo y pulse **Guardar**.

Si la incapacidad tiene bloqueo parcial, solo puede cambiar el motivo y la fecha final; el resto aparece deshabilitado. Si tiene bloqueo total, la acción **Editar** no está disponible.

![Editar bloqueo parcial](recursos/img/incapacidades/03-editar-bloqueo-parcial.png)

---

## Eliminar una incapacidad

1. En la fila, pulse **Eliminar**.
2. Confirme en la ventana **Eliminar incapacidad** con **Eliminar**. Para no borrarla, pulse **Cancelar**.

La ventana advierte: *La prenómina que calcules después ya no la tendrá en cuenta.* Antes de confirmar, revise si el período ya tiene una prenómina calculada que deba volver a calcular.

Una incapacidad con bloqueo parcial o total no se puede eliminar. El mensaje *Incapacidad eliminada.* confirma la acción.

![Eliminar confirmacion](recursos/img/incapacidades/04-eliminar-confirmacion.png)

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario registra, cambia o elimina incapacidades.

- **En el listado:** aparece *Otra persona actualizó la lista.* y los datos se refrescan.
- **En la ventana de edición:** si otra persona cambia la incapacidad, verá *Otra persona cambió esta incapacidad.* con **Ver sus cambios**.
- **Si la eliminó otra persona:** verá *Otra persona eliminó esta incapacidad.* y no podrá guardar.

---

## Preguntas frecuentes

**¿Por qué la incapacidad no aparece en Novedades?**
Porque las incapacidades no son novedades. La prenómina las lee directamente de esta pantalla.

**¿Por qué no puedo editar o eliminar una incapacidad?**
Porque parte de sus fechas o todas ya se acumularon en la nómina. El bloqueo de la fila le dice el motivo.

**¿Por qué no aparece el concepto que busco?**
Solo aparecen los conceptos marcados como incapacidad en la compañía. Pida a su administrador que revise el concepto en la configuración de Talento Humano.

**¿Qué pasa con la nómina si cambio una incapacidad?**
La prenómina que calcule después toma los datos nuevos. Lo que ya quedó acumulado no se recalcula. Revise la prenómina antes de cerrar el período.

**¿Puedo subir el soporte de la incapacidad aquí?**
No. Hoy la pantalla no guarda soportes adjuntos.

---

[Regresar a Talento Humano](readme.md)
