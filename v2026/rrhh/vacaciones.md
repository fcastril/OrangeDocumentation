[Regresar a Talento Humano](readme.md)

---

# VACACIONES

## Qué es

Vacaciones registra el disfrute de vacaciones de cada empleado: cuándo empieza y termina, cuándo regresa, cuántos días disfruta y cuántos se pagan en dinero. Está en la opción 280 (Vacaciones), dentro de **Movimientos** de Talento Humano.

Al registrar un disfrute, el sistema puede crear las **novedades de nómina** que pagan las vacaciones en el período elegido. Si el empleado ya tomó las vacaciones antes de usar el sistema, puede registrarlas sin novedades.

Para marcar una vacación como interrumpida use [Interrupción de vacaciones](interrupcion-vacaciones.md). Para ver quién tiene vacaciones pendientes use [Reporte de vacaciones](reporte-vacaciones.md).

### Qué ve cada permiso

- **Consultar:** ve el listado de vacaciones registradas.
- **Crear:** ve los botones **Registrar vacaciones** y **Registrar vacaciones ya tomadas**.
- **Actualizar:** ve la acción **Editar** en cada fila y puede cambiar una vacación.
- **Eliminar:** ve la acción **Eliminar** en cada fila.

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Pantalla principal

Arriba aparecen el título **Vacaciones**, el indicador **En vivo** y, con permiso de crear, los botones **Registrar vacaciones ya tomadas** y **Registrar vacaciones**. El buscador encuentra por empleado.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Empleado | El código y el nombre del empleado. |
| Inicio de disfrute | La primera fecha de vacaciones. |
| Fin de disfrute | La última fecha de vacaciones. |
| Período de nómina | El período en que se pagan. |

Las acciones están en la primera columna.

![Listado](recursos/img/vacaciones/vacaciones-01-listado.png)

Debajo del listado aparece el panel **Vacaciones pendientes**: los empleados activos que tienen días de vacaciones pendientes según las reglas de la compañía. Si no hay ninguno, dice *Nadie tiene vacaciones pendientes*. Solo lo ve un administrador de Talento Humano. Quien no tiene ese perfil ve el aviso *Solo un administrador de Talento Humano puede ver quién tiene vacaciones pendientes.*

Si no hay vacaciones registradas, la pantalla dice *No hay vacaciones registradas*. Si la carga falla, aparece *No fue posible cargar la información* con el botón **Actualizar**.

---

## Registrar vacaciones

1. Pulse **Registrar vacaciones**. Se abre la ventana **Registrar vacaciones**.
2. Elija el **Empleado** y el **Período de nómina**. Solo aparecen períodos que todavía no se han acumulado.
3. Escriba la **Inicio de disfrute**.
4. Si el empleado va a recibir algunos días en dinero, escriba los **Días pagados en dinero**. Déjelo vacío si disfruta todos los días.
5. Pulse **Calcular fechas**. El sistema llena el **Fin de disfrute**, la **Fecha de regreso** y los **Días disfrutados**.
6. Revise los datos. Puede cambiar el fin, el regreso y los días si hace falta.
7. Pulse **Guardar**.

El sistema calcula las fechas con las reglas de la compañía. Si cambia el empleado, la fecha de inicio o los días pagados después de calcular, verá el aviso *Cambiaste datos: vuelve a calcular las fechas.* Vuelva a pulsar **Calcular fechas** antes de guardar.

Si el empleado todavía no cumple el tiempo para tomar estas vacaciones, aparece el aviso *El empleado aún no cumple el tiempo para estas vacaciones. Puedes continuar como adelanto.* Puede continuar si lo decide.

Al guardar, el sistema registra la vacación y crea las novedades de nómina que correspondan a los días disfrutados y a los días pagados. Todo se guarda junto: si algo falla, no queda nada escrito. El aviso *Vacaciones guardadas.* aparece con el número de novedades creadas, por ejemplo *Se crearon 2 novedades de nómina.*

Si el período de nómina ya se acumuló o tiene movimientos, el sistema no guarda y dice *El período de nómina ya se acumuló o tiene movimientos.*

![Registrar](recursos/img/vacaciones/vacaciones-02-registrar.png)

### Si falta configurar algo

- Si la compañía no tiene configurados los conceptos de vacaciones, aparece *La empresa no tiene configurados los conceptos de vacaciones. Pide que los configuren antes de guardar.* Ese caso no guarda nada.
- Si el empleado no tiene valor hora, la vacación se guarda **sin novedades de nómina** y aparece el aviso *El empleado no tiene valor hora: se guardó sin novedades de nómina.*
- Si el empleado está inactivo, aparece *El empleado está inactivo.* como aviso.

---

## Registrar vacaciones ya tomadas

Use esta opción cuando el empleado ya disfrutó las vacaciones antes de registrarlas en el sistema.

1. Pulse **Registrar vacaciones ya tomadas**. Se abre la ventana **Vacaciones ya tomadas**.
2. Elija el empleado, el período causado (inicio y fin), las fechas de disfrute y los días.
3. Pulse **Guardar**.

Esta opción solo deja el registro: **no genera novedades de nómina ni valores**. Por eso no cambia lo que se paga.

![Ya tomadas](recursos/img/vacaciones/vacaciones-03-ya-tomadas.png)

---

## Editar vacaciones

1. En la fila, pulse **Editar**. Se abre la ventana **Editar vacaciones**.
2. Cambie los datos y pulse **Calcular fechas** si cambió el empleado, la fecha de inicio o los días pagados.
3. Pulse **Guardar**.

Al guardar una vacación editada, el sistema **reemplaza** las novedades de nómina de esa vacación: borra las anteriores y crea las nuevas. No quedan duplicadas. Antes de guardar, la pantalla le pide confirmar.

Si el sistema no puede reconocer con certeza cuáles novedades son de esa vacación (por ejemplo, porque ya había duplicadas), no guarda nada y se lo dice. En ese caso, borre las sobrantes en [Novedades](novedades.md) y vuelva a guardar.

Tampoco se puede registrar un disfrute que se cruce con otro del mismo empleado.

Si la vacación está interrumpida, no se puede editar y aparece *Una vacación interrumpida no se puede editar.* Si el período de nómina ya se acumuló, la pantalla no permite cambiar la vacación.

---

## Eliminar vacaciones

1. En la fila, pulse **Eliminar**.
2. Confirme en la ventana **Eliminar vacaciones** con **Eliminar**. Para no borrarla, pulse **Cancelar**.

La ventana recuerda que las novedades de nómina **no se borran solas**: elimínelas en [Novedades](novedades.md). Después de eliminar, el mensaje dice *Vacaciones eliminadas. Las novedades siguen en nómina.*

No se puede eliminar una vacación si su período de nómina ya se acumuló.

![Eliminar confirmacion](recursos/img/vacaciones/vacaciones-05-eliminar-confirmacion.png)

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario registra, cambia o elimina vacaciones.

- **En el listado:** aparece *Otra persona actualizó la lista.* y los datos se refrescan.
- **En la ventana de edición:** si otra persona cambia la vacación, verá *Otra persona cambió estas vacaciones.* con **Ver sus cambios**.
- **Si la eliminó otra persona:** verá *Otra persona eliminó estas vacaciones.* y no podrá guardar.

---

## Preguntas frecuentes

**¿Por qué las fechas no coinciden con lo que yo cuento?**
El sistema calcula el disfrute con las reglas de la compañía: días de disfrute, días de causación, sábados y domingos no laborales y festivos cargados. Si algo no le cuadra, revise con su contador antes de guardar. Puede cambiar el fin, el regreso y los días a mano.

**¿Qué diferencia hay entre Registrar vacaciones y Registrar vacaciones ya tomadas?**
La primera crea novedades de nómina y valores. La segunda solo deja el registro, sin novedades ni valores.

**¿Por qué no aparece el período que busco?**
Solo aparecen los períodos que todavía no se han acumulado en la prenómina.

**¿Por qué no puedo guardar?**
Puede faltar el concepto de vacaciones de la compañía, el empleado o el período, o el período ya fue acumulado. El aviso le dice cuál es el caso.

**¿Por qué debo borrar las novedades a mano al eliminar?**
Porque al eliminar una vacación las novedades siguen en nómina y usted decide qué se paga. Al editar, en cambio, el sistema las reemplaza.

**¿Quién ve el panel de vacaciones pendientes?**
Solo un administrador de Talento Humano.

---

[Regresar a Talento Humano](readme.md)
