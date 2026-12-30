[Regresar a Talento Humano](readme.md)

---

# INTERRUPCIÓN DE VACACIONES

## Qué es

La interrupción de vacaciones registra que un empleado **regresó antes de terminar** su disfrute. Está en la opción 278 (Interrupción de vacaciones), dentro de **Movimientos** de Talento Humano.

Aquí solo se marca la vacación como interrumpida y se escribe el motivo. Esta pantalla **no cambia** las fechas, los días pagados ni las novedades de nómina de la vacación. Si esos datos deben cambiar, hágalo desde [Vacaciones](vacaciones.md) y revise las novedades en [Novedades](novedades.md).

### Qué ve cada permiso

- **Consultar:** ve el listado de vacaciones con su estado de interrupción.
- **Actualizar:** ve la acción **Interrumpir** en cada fila y puede marcar la vacación.
- **Eliminar:** ve la acción **Eliminar** en cada fila.

Esta pantalla no permite crear vacaciones ni editar sus fechas. Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Pantalla principal

Arriba aparecen el título **Interrupción de vacaciones** y el indicador **En vivo**. El buscador encuentra por empleado.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Empleado | El código y el nombre del empleado. |
| Fin de disfrute | La última fecha de vacaciones, según el registro. |
| Motivo | El motivo de la interrupción, si ya la hay. |
| Interrumpida | **Sí** o **No**. |

Cada fila muestra una vacación. Las acciones están en la primera columna y se aplican a la fila que elija.

![Listado](recursos/img/vacaciones/interrupcion-01-listado.png)

Si todavía no hay vacaciones, la pantalla dice *No hay vacaciones para interrumpir* y sugiere registrarlas primero en la opción Vacaciones. Si la carga falla, aparece *No fue posible cargar la información* con el botón **Actualizar**.

---

## Interrumpir una vacación

1. En la fila de la vacación, pulse **Interrumpir**. Se abre la ventana **Interrumpir vacaciones**.
2. Revise el empleado y el rango de disfrute.
3. Escriba la **Fecha de interrupción**. Como propuesta aparece la fecha de fin de disfrute; puede cambiarla.
4. Escriba el **Motivo**. Es obligatorio.
5. Pulse **Guardar**. Para salir sin guardar, pulse **Cancelar**.

Al guardar, el sistema calcula los días que el empleado sí disfrutó y los registra como la vacación interrumpida. El aviso *Interrupción guardada.* confirma la acción.

Si la fecha de interrupción queda fuera de los días de disfrute, aparece el aviso *La fecha de interrupción está fuera de los días de disfrute. Revísala; aun así puedes guardar.* Puede guardar, pero conviene revisar la fecha.

Si la vacación pertenece a un período de nómina que ya se acumuló, aparece *El período de nómina de estas vacaciones ya se acumuló. Puedes guardar la interrupción; la nómina no cambia.* La interrupción se guarda y la nómina no cambia.

Si el disfrute termina en domingo, el sistema no puede calcular la interrupción y responde *No se puede calcular la interrupción porque el disfrute termina un domingo.* En ese caso no se guarda nada.

![Interrumpir](recursos/img/vacaciones/interrupcion-02-interrumpir.png)

---

## Eliminar una vacación desde esta pantalla

1. En la fila, pulse **Eliminar**.
2. Confirme en la ventana **Eliminar vacaciones** con **Eliminar**. Para no borrarla, pulse **Cancelar**.

Eliminar borra el registro de la vacación. La ventana recuerda que las novedades de nómina **no se borran solas**: elimínelas en [Novedades](novedades.md). Si la vacación pertenece a un período de nómina ya acumulado, el sistema no la elimina.

![Eliminar confirmacion](recursos/img/vacaciones/interrupcion-03-eliminar-confirmacion.png)

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario registra, interrumpe o elimina vacaciones.

- **En el listado:** aparece *Otra persona actualizó la lista.* y los datos se refrescan.
- **Con la ventana abierta:** si la vacación cambia o se elimina mientras la revisa, verá el aviso correspondiente y no podrá guardar sobre datos que ya no están.

---

## Preguntas frecuentes

**¿Cambia esta pantalla las fechas de la vacación?**
No. Solo marca la vacación como interrumpida y guarda el motivo.

**¿Cambia esta pantalla la nómina?**
No. Las novedades de nómina no cambian. Si hay que corregirlas, hágalo en [Novedades](novedades.md).

**¿Por qué no puedo crear una vacación aquí?**
Las vacaciones se registran en [Vacaciones](vacaciones.md). Aquí solo se interrumpen.

**¿Por qué el sistema dice que el disfrute termina un domingo?**
Porque el cálculo de la interrupción no funciona con esa fecha de fin. Revise la vacación en [Vacaciones](vacaciones.md) antes de volver a intentar.

**¿Para qué sirve el motivo?**
Deja constancia de por qué la vacación se interrumpió. Es obligatorio.

---

[Regresar a Talento Humano](readme.md)
