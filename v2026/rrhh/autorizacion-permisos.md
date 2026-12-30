[Regresar a Talento Humano](readme.md)

---

# AUTORIZACIÓN DE PERMISOS

## Qué es

La autorización de permisos es la bandeja donde se responden las solicitudes de permiso que están pendientes. Está en la opción 188 (Autorización de permisos), dentro de **Procesos** de Talento Humano.

Responder una solicitud es decidir si se **aprueba** o se **anula**. La decisión queda registrada con quien respondió, la fecha de hoy y la observación que escriba. Después, la solicitud sale de esta bandeja y pasa a [Permisos autorizados](permisos-autorizados.md).

Las solicitudes se crean en [Solicitud de permisos](solicitud-permisos.md).

### Qué ve cada permiso

- **Consultar:** ve la bandeja de solicitudes pendientes que le corresponden.
- **Actualizar:** ve la acción **Resolver** en cada solicitud y puede aprobarla o anularla.

Esta pantalla no permite crear ni eliminar solicitudes. Con solo **Consultar**, la bandeja se lee, pero no aparece **Resolver**.

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Quién ve qué solicitudes

- **Administrador de Talento Humano** (quien puede actualizar la opción Empleados): ve **todas** las solicitudes pendientes de la compañía.
- **Los demás usuarios:** ven solo las solicitudes pendientes de los empleados cuyo jefe es usted.

Para responder necesita tener un empleado vinculado a su usuario.

### Pantalla principal

Arriba aparecen el título **Autorización de permisos**, el indicador **En vivo** y el buscador. El buscador encuentra por empleado o por tipo de permiso.

Columnas de la bandeja (las mismas que en la solicitud de permisos):

| Columna | Qué muestra |
|---------|-------------|
| Tipo de permiso | El nombre del tipo. |
| Empleado | El código y el nombre del empleado. |
| Inicio | La fecha y la hora de inicio. |
| Fin | La fecha y la hora de fin. |
| Fecha de solicitud | La fecha en que se registró. |

Cada fila tiene una sola acción: **Resolver**.

![Bandeja](recursos/img/permisos/autorizacion-01-bandeja.png)

Si no hay solicitudes por resolver, la pantalla dice *No tienes solicitudes por resolver* y explica que las solicitudes nuevas de su equipo aparecerán ahí. Si la carga falla, aparece *No fue posible cargar la información* con el botón **Actualizar**.

---

## Resolver una solicitud

1. En la fila de la solicitud, pulse **Resolver**. Se abre la ventana **Resolver solicitud de permiso**.
2. Revise los datos de solo lectura: tipo de permiso, empleado, fechas y fecha de solicitud.
3. Elija la **Respuesta**: **Aprobada** o **Anulada**. No viene elegida por defecto; debe elegir una.
4. Escriba las **Observaciones**. Son obligatorias.
5. Pulse **Guardar**. Para salir sin responder, pulse **Cancelar**.

Al guardar, la solicitud queda con la respuesta elegida, con su nombre como quien autorizó y con la fecha de hoy. El mensaje *Solicitud aprobada.* o *Solicitud anulada.* confirma la acción, y la solicitud sale de la bandeja.

![Resolver](recursos/img/permisos/autorizacion-02-resolver.png)

Si su usuario no está vinculado a un empleado, el sistema no permite responder y lo indica en la ventana. Lo mismo ocurre con el administrador de Talento Humano si su usuario no tiene empleado vinculado.

---

## Si otra persona responde primero

Si dos personas responden la misma solicitud al mismo tiempo, solo queda la primera respuesta. A la segunda aparece el aviso *Otra persona ya respondió esta solicitud. No se cambió nada.* La ventana se cierra y la lista se actualiza.

## Cambios de otros usuarios en vivo

La bandeja se actualiza sola cuando otro usuario registra o responde una solicitud.

- **En la bandeja:** aparece el aviso *Otra persona actualizó la lista.* y las solicitudes se refrescan.
- **Con la ventana abierta:** si la solicitud cambia mientras la revisa, verá *Otra persona cambió esta solicitud.* y **Guardar** queda deshabilitado.
- **Si ya fue respondida:** verá *Otra persona ya respondió o eliminó esta solicitud.* y **Guardar** queda deshabilitado.

![Otro usuario responde](recursos/img/permisos/autorizacion-03-otro-usuario-responde.png)

---

## Preguntas frecuentes

**¿Por qué no veo ninguna solicitud en la bandeja?**
Puede que no haya solicitudes pendientes de sus empleados, o que su usuario no esté vinculado a un empleado. El administrador de Talento Humano ve todas las pendientes de la compañía.

**¿Por qué no aparece el botón Resolver?**
Su usuario tiene permiso de consulta, pero no de actualizar en esta opción. Pida a su administrador que lo revise.

**¿Por qué la respuesta no tiene un valor por defecto?**
Aprobar y anular son decisiones distintas, y la pantalla quiere que la elija a propósito.

**¿Tengo que escribir observaciones para aprobar?**
Sí. Las observaciones son obligatorias para aprobar y para anular.

**¿Puedo cambiar la respuesta después de guardarla?**
No desde esta pantalla. Una vez guardada, la solicitud sale de la bandeja. Lo registrado queda visible en [Permisos autorizados](permisos-autorizados.md).

**¿Se avisa por correo cuando respondo?**
Solo si el envío de correo está encendido en su compañía. Si está apagado, la pantalla no dice que se avisó a nadie.

---

[Regresar a Talento Humano](readme.md)
