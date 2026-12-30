[Regresar a Talento Humano](readme.md)

---

# SOLICITUD DE PERMISOS

## Qué es

La solicitud de permisos registra el permiso que pide un empleado: el tipo, las fechas, las horas si las conoce y las observaciones. Está en la opción 186 (Solicitud de permisos), dentro de **Movimientos** de Talento Humano.

Una solicitud nueva queda **pendiente** hasta que alguien la responda en la opción 188 (Autorización de permisos). Cuando se responde, sale de esta pantalla y pasa a **Permisos autorizados** (opción 189).

Los tipos de permiso se eligen del catálogo de [Tipos de permiso](tipos-permiso.md).

### Qué ve cada permiso

- **Consultar:** ve el listado de solicitudes pendientes que le corresponden.
- **Crear:** ve el botón **Nueva solicitud** y puede registrar solicitudes.
- **Actualizar:** ve la acción **Editar** en cada solicitud pendiente y puede cambiarla.
- **Eliminar:** ve la acción **Eliminar** en cada solicitud pendiente y puede borrarla.

Con solo **Consultar**, no aparecen **Nueva solicitud**, **Editar** ni **Eliminar**.

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Quién ve qué solicitudes

- **Administrador de Talento Humano** (quien puede actualizar la opción Empleados): ve **todas** las solicitudes pendientes de la compañía y puede elegir a cualquier empleado.
- **Los demás usuarios:** ven solo las solicitudes pendientes de su propio empleado y las de los empleados cuyo jefe es usted. Solo pueden elegir a esas personas.
- **Usuario sin empleado vinculado:** la lista aparece vacía con el aviso *Su usuario no está vinculado a un empleado. Pida al área de Talento Humano que lo vincule.* No puede crear solicitudes.

### Pantalla principal

Arriba aparecen el título **Solicitud de permisos**, el indicador **En vivo**, el botón **Nueva solicitud** (solo con permiso de crear) y el buscador. El buscador encuentra por empleado o por tipo de permiso.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Tipo de permiso | El nombre del tipo. |
| Empleado | El código y el nombre del empleado. |
| Inicio | La fecha y la hora de inicio. |
| Fin | La fecha y la hora de fin. |
| Fecha de solicitud | La fecha en que se registró. |

El listado se ordena por fecha de solicitud, de la más antigua a la más reciente, y se pagina.

![Listado](recursos/img/permisos/solicitud-01-listado.png)

Si no hay solicitudes pendientes, la pantalla dice *No hay solicitudes pendientes* y, con permiso de crear, ofrece **Nueva solicitud**. Si la carga falla, aparece el aviso *No fue posible cargar la información* con el botón **Actualizar**.

Las acciones de cada fila están en la primera columna. Al pasar el cursor sobre un icono se lee qué hace, por ejemplo *Editar la solicitud de {empleado}*.

---

## Crear una solicitud

1. Pulse **Nueva solicitud**. Se abre la ventana **Nueva solicitud de permiso**.
2. Elija el **Tipo de permiso**.
3. Elija el **Empleado**. Escriba el código o el nombre para buscarlo; el listado muestra *código - nombre*.
4. Escriba la **Fecha inicial** y la **Fecha final**.
5. Si lo conoce, elija la **Hora inicial** y la **Hora final**. Son opcionales: si las deja vacías, se guardan como 00:00.
6. Escriba las **Observaciones** (hasta 4000 caracteres).
7. Pulse **Guardar**. Para salir sin guardar, pulse **Cancelar**.

Son obligatorios: tipo, empleado, fecha inicial, fecha final y observaciones. Si falta alguno, aparece el mensaje junto al campo y la solicitud no se guarda. Por ejemplo, *Elige el empleado.* o *Escribe las observaciones.*

Al guardar, la solicitud queda **pendiente** y aparece en esta pantalla y en **Autorización de permisos**. La fecha de solicitud la pone el sistema con la fecha de hoy; usted no la escribe.

Si la fecha final es anterior a la inicial, aparece el aviso *La fecha final es anterior a la inicial. Revísala; aun así puedes guardar.* Revise las fechas antes de guardar.

Después de guardar, el aviso dice *Solicitud guardada.* Si el correo está encendido en su compañía, puede añadir *El aviso por correo quedó en cola.* Si el correo está apagado, la pantalla no dice que avisó a nadie.

---

## Editar una solicitud

1. En la fila, pulse el icono **Editar**. Se abre la ventana **Editar solicitud de permiso**.
2. Cambie los datos que necesite y pulse **Guardar**.

Solo puede editar solicitudes **pendientes**. La fecha de solicitud aparece en la ventana y no se puede cambiar.

Si alguien respondió la solicitud mientras la edita, no se guarda su cambio. Aparece el aviso *Otra persona ya respondió esta solicitud. No se cambió nada.* La solicitud sale de esta pantalla y de la lista.

![Editar](recursos/img/permisos/solicitud-02-editar.png)

---

## Eliminar una solicitud

1. En la fila, pulse el icono **Eliminar**.
2. Confirme en la ventana **Eliminar solicitud** con **Eliminar**. Para no borrarla, pulse **Cancelar**.

Solo puede eliminar solicitudes **pendientes**. Una vez eliminada no se puede recuperar; el mensaje *Solicitud eliminada.* confirma la acción. Si la solicitud ya fue respondida, el sistema no la borra y avisa *Otra persona ya respondió esta solicitud. No se cambió nada.*

![Eliminar confirmacion](recursos/img/permisos/solicitud-03-eliminar-confirmacion.png)

---

## Avisos por correo

El correo es opcional y, en cada compañía, puede estar **apagado**. Mientras esté apagado, la solicitud se guarda igual y no se envía ningún correo. Cuando está encendido, al crear o editar una solicitud se programa un aviso al empleado, a su jefe y a los administradores de Talento Humano. Si no fue posible programarlo, el sistema lo dice con *No fue posible programar el aviso por correo.*

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario crea, modifica o responde una solicitud. Un cambio de otra persona nunca reemplaza lo que usted está escribiendo sin avisarle.

- **En el listado:** aparece el aviso *Otra persona actualizó la lista.* y los datos se refrescan.
- **En la ventana de edición:** si otra persona cambia la solicitud, verá *Otra persona cambió esta solicitud.* con **Ver sus cambios**, que carga la versión nueva.
- **Si la solicitud ya fue respondida o eliminada:** verá *Otra persona ya respondió o eliminó esta solicitud.* y **Guardar** queda deshabilitado.

<!-- Captura pendiente: 04-otro-usuario-cambia -->

---

## Preguntas frecuentes

**¿Por qué no veo algunas solicitudes?**
Solo ve las pendientes de su propio empleado y de los empleados cuyo jefe es usted. El administrador de Talento Humano ve todas.

**¿Por qué no aparece el empleado que busco en la lista?**
Usted solo puede elegir a su propio empleado y a los que dependen de usted. Si necesita registrar a otra persona, pida al administrador de Talento Humano que lo haga.

**¿Por qué no puedo crear solicitudes?**
Su usuario no tiene permiso de crear, o no está vinculado a un empleado. Pida a su administrador que revise los dos puntos.

**¿Puedo cambiar una solicitud que ya fue aprobada o anulada?**
No. Una vez respondida sale de esta pantalla. Para verla, use [Permisos autorizados](permisos-autorizados.md).

**¿Las horas son obligatorias?**
No. Si no las escribe, la solicitud se guarda con 00:00.

**¿Puedo tener fecha final anterior a la inicial?**
El sistema le avisa, pero le permite guardar. Revise las fechas antes de guardar.

**¿Quién responde la solicitud?**
La responde el jefe del empleado o un administrador de Talento Humano, desde [Autorización de permisos](autorizacion-permisos.md).

---

[Regresar a Talento Humano](readme.md)
