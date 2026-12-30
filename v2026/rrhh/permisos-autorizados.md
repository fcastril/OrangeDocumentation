[Regresar a Talento Humano](readme.md)

---

# PERMISOS AUTORIZADOS

## Qué es

Permisos autorizados es la consulta de las solicitudes de permiso que ya fueron respondidas: **aprobadas** o **anuladas**. Está en la opción 189 (Permisos autorizados), dentro de **Consultas** de Talento Humano.

Aquí solo se lee. Para cambiar o responder una solicitud use [Solicitud de permisos](solicitud-permisos.md) o [Autorización de permisos](autorizacion-permisos.md). Desde esta pantalla solo se puede volver a enviar el correo de una solicitud respondida, si el correo está encendido.

### Qué ve cada permiso

- **Consultar:** ve el listado de permisos respondidos que le corresponden y puede abrir el detalle de cada uno.
- **Actualizar:** ve la acción **Enviar correo** en cada fila, para volver a enviar el aviso de la respuesta.

Esta pantalla no permite editar ni eliminar. Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

### Quién ve qué permisos

- **Administrador de Talento Humano** (quien puede actualizar la opción Empleados): ve **todos** los permisos respondidos de la compañía, incluidos los anulados.
- **Los demás usuarios:** ven los permisos de su propio empleado y los de los empleados cuyo jefe es usted.

### Pantalla principal

Arriba aparecen el título **Permisos autorizados**, el botón **Actualizar** y el buscador. El buscador encuentra por empleado o por tipo de permiso.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Tipo de permiso | El nombre del tipo. |
| Empleado | El código y el nombre del empleado. |
| Inicio | La fecha de inicio, sin hora. |
| Fin | La fecha de fin, sin hora. |
| Fecha de autorización | La fecha en que se respondió. |
| Autorizó | Quien respondió la solicitud. |
| Estado | **Aprobada** o **Anulada**, siempre con texto. |

Cada fila tiene dos acciones, en la primera columna: **Ver** y **Enviar correo**.

![Listado](recursos/img/permisos/autorizados-01-listado.png)

Si todavía no hay permisos respondidos, la pantalla dice *Todavía no hay permisos respondidos* y explica que aquí verá los permisos aprobados o anulados. Si la carga falla, aparece *No fue posible cargar la información* con el botón **Actualizar**.

---

## Ver el detalle de un permiso

1. En la fila, pulse **Ver**. Se abre la ventana **Detalle del permiso**.
2. Lea los datos. La ventana es de solo lectura: no tiene **Guardar**.
3. Pulse **Cerrar**.

![Detalle](recursos/img/permisos/autorizados-02-detalle.png)

---

## Enviar de nuevo el correo

1. En la fila, pulse **Enviar correo**. También puede hacerlo desde la ventana de detalle, con el botón **Enviar correo**.
2. El sistema pone el correo en cola. El mensaje *El correo quedó en cola para enviarse.* confirma la acción.

Quien tiene permiso de consulta sin permiso de actualizar no ve el botón **Enviar correo**.

El correo sale a las personas interesadas: el empleado, quien respondió la solicitud y los administradores de Talento Humano. Quien no tenga correo registrado no lo recibe.

Si el envío de correo está **apagado** en su compañía, la pantalla muestra el aviso *El envío de correo está apagado, así que no se puede reenviar.* y el botón **Enviar correo** queda deshabilitado con ese mismo motivo.

<!-- Captura pendiente: 03-correo-apagado -->

---

## Cambios de otros usuarios en vivo

La lista se actualiza sola cuando otro usuario responde una solicitud o envía un correo. Si aparece un permiso nuevo, verá el aviso *Otra persona actualizó la lista.* Si intenta enviar el correo de un permiso que ya no está disponible, verá *La solicitud ya no está disponible. Se actualizó la lista.*

---

## Preguntas frecuentes

**¿Por qué no veo el botón Enviar correo?**
Su usuario tiene permiso de consulta, pero no de actualizar en esta opción. Pida a su administrador que lo revise.

**¿Por qué el botón Enviar correo está deshabilitado?**
Porque el envío de correo está apagado en su compañía. La pantalla muestra el motivo. Pida a su administrador que revise la configuración de correo.

**¿Puedo cambiar una fecha o una respuesta desde aquí?**
No. Esta pantalla solo consulta. Los cambios se hacen en [Solicitud de permisos](solicitud-permisos.md) mientras la solicitud esté pendiente.

**¿Por qué no veo un permiso que sé que se respondió?**
Solo ve los permisos de su propio empleado y de los empleados cuyo jefe es usted. El administrador de Talento Humano ve todos los de la compañía.

**¿Los permisos anulados aparecen aquí?**
Sí. Aparecen con el estado **Anulada**, igual que los aprobados.

**¿Puedo exportar el listado a Excel o PDF?**
No desde esta pantalla por ahora.

---

[Regresar a Talento Humano](readme.md)
