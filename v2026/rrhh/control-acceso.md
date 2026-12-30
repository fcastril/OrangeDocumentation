[Regresar a Talento Humano](readme.md)

---

# CONTROL DE ACCESO

## Qué es

Control de acceso guarda las **marcaciones** de los empleados: la hora en que entraron y la hora en que salieron. Está en la opción 211 (Control de acceso), dentro de **Movimientos** de Talento Humano.

Las marcaciones son la base del [Cálculo de horas](calculo-horas.md): a partir de ellas se calculan las horas extra y los recargos del rango de fechas que elija.

### Qué ve cada permiso

- **Consultar:** ve el listado de marcaciones de la compañía.
- **Crear:** ve el botón **Nueva marcación** y puede registrar marcaciones.
- **Actualizar:** ve la acción **Editar** en cada fila y puede cambiar una marcación.
- **Eliminar:** ve la acción **Eliminar** en cada fila.

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Pantalla principal

Arriba aparecen el título **Control de acceso**, el indicador **En vivo** y, con permiso de crear, el botón **Nueva marcación**. Debajo están los filtros **Desde** y **Hasta**, para ver solo las marcaciones de un rango de fechas, y el buscador, que encuentra por documento o nombre.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Empleado | El código y el nombre del empleado. |
| Entrada | La fecha y la hora de entrada. |
| Salida | La fecha y la hora de salida. |

El listado muestra primero las marcaciones más recientes.

![Listado](recursos/img/control-acceso/01-listado.png)

Si no hay marcaciones en el rango, la pantalla dice *No hay marcaciones* y sugiere cambiar las fechas o registrar una marcación. Si la carga falla, aparece *No fue posible cargar la información* con el botón **Actualizar**.

---

## Registrar una marcación

1. Pulse **Nueva marcación**. Se abre la ventana **Nueva marcación**.
2. Elija el **Empleado**.
3. Escriba la **Fecha de entrada** y la **Hora de entrada**.
4. Escriba la **Fecha de salida** y la **Hora de salida**.
5. Pulse **Guardar**. Para salir sin guardar, pulse **Cancelar**.

Todos los campos son obligatorios. Si falta uno, aparece el mensaje junto al campo, por ejemplo *Escribe la hora.*

La salida debe ser **posterior** a la entrada. Si no lo es, el sistema no guarda y dice *La salida debe ser posterior a la entrada.* Una hora de 00:00 se guarda tal cual, sin cambios.

Al guardar aparece *Marcación guardada.*

![Crear](recursos/img/control-acceso/02-crear.png)

---

## Editar una marcación

1. En la fila, pulse **Editar**. Se abre la ventana **Editar marcación**.
2. Cambie los datos y pulse **Guardar**.

Las mismas reglas de la ventana de registro aplican: la salida debe ser posterior a la entrada.

---

## Eliminar una marcación

1. En la fila, pulse **Eliminar**.
2. Confirme en la ventana **Eliminar marcación** con **Eliminar**. Para no borrarla, pulse **Cancelar**.

La marcación se elimina y no se puede deshacer. El mensaje *Marcación eliminada.* confirma la acción. Si quiere volver a calcular las horas de ese rango, hágalo de nuevo en [Cálculo de horas](calculo-horas.md).

![Eliminar confirmacion](recursos/img/control-acceso/03-eliminar-confirmacion.png)

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario registra, cambia o elimina marcaciones.

- **En el listado:** aparece *Otra persona actualizó la lista.* y los datos se refrescan.
- **En la ventana de edición:** si otra persona cambia la marcación, verá *Otra persona cambió esta marcación.* con **Ver sus cambios**.
- **Si la eliminó otra persona:** verá *Otra persona eliminó esta marcación.* y no podrá guardar.

---

## Preguntas frecuentes

**¿Por qué no veo las marcaciones de hace varios años?**
El listado muestra el rango de fechas que tenga elegido en **Desde** y **Hasta**. Cambie esas fechas para ver otros períodos.

**¿Por qué no me deja guardar?**
Revise que la salida sea posterior a la entrada y que el empleado esté elegido.

**¿Cambiar una marcación cambia la nómina?**
No directamente. Cambia lo que calcule después en [Cálculo de horas](calculo-horas.md). Lo que ya se calculó y se guardó no cambia hasta que vuelva a calcularlo.

**¿Cómo registro un turno que cruza la medianoche?**
Escriba la fecha de salida del día siguiente, con su hora. La salida siempre debe ser posterior a la entrada.

---

[Regresar a Talento Humano](readme.md)
