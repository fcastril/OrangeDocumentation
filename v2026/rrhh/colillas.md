[Regresar a Talento Humano](readme.md)

---


# Colillas de pago



---

## Para qué sirve

Colillas de pago permite **consultar las colillas de los períodos ya acumulados**, abrir cada una en PDF y **enviarla por correo** al empleado. Sirve para saber qué colillas se generaron, cuáles se enviaron y cuáles hay que volver a enviar.

Solo aparecen los **períodos acumulados**. Si el período sigue abierto, no aparece en la lista.

## Quién puede usarla

Por ahora la usan solo los **administradores** de Talento Humano.

- **Consultar** (opción 185): ve la lista, los estados de envío y las colillas en PDF. Ve las colillas de toda la compañía.
- **Actualizar** (opción 185): puede enviar y reenviar colillas por correo.
- Sin **Consultar**, la pantalla dice que no tiene permiso. Sin **Actualizar**, los botones de enviar y reenviar aparecen deshabilitados con el motivo: «Requiere permiso de actualizar Colillas».

## Consultar por período o rango

Elija **Desde** y **Hasta**, o elija un **Período**, y después pulse **Consultar**.

- El rango no puede pasar de **12 meses**. Si lo supera, el campo marca el error.
- La fecha desde no puede ser posterior a la fecha hasta.
- Si no elige fechas ni período, la pantalla pide elegir uno.
- Puede filtrar por **Empleado** y por **Estado de envío**.
- **Buscar por nombre o documento:** escriba al menos 2 letras. **Limpiar filtros** deja la pantalla como al inicio.

La lista muestra una fila por empleado y período, con documento, nombre, período, **neto a pagar** y **estado de envío**.

![Lista: Inicial](recursos/img/colillas/01-inicial.png)

![Lista: PorRango](recursos/img/colillas/02-por-rango.png)

![Lista: Busqueda](recursos/img/colillas/03-busqueda.png)

![Estados: RangoMayor12Meses](recursos/img/colillas/04-rango-mayor-12-meses.png)


## Ver una colilla

Pulse el icono de la fila para abrir la colilla en PDF. Se abre en una pestaña nueva. La pantalla confirma: «Se abrió la colilla de … en una pestaña nueva.»

![Lista: PorEmpleado](recursos/img/colillas/05-por-empleado.png)


## Enviar por correo

**Enviar a un empleado.** En la fila del empleado, pulse **Enviar por correo**. Aparece una confirmación: «Se enviará el PDF de la colilla de … del período … a su correo registrado.» Confirme para enviar. La pantalla avisa: «Se encoló el envío de la colilla de …». El envío no es inmediato.

**Enviar a todo el período.** Solo es posible cuando elige **un solo período**. La confirmación indica cuántas colillas se enviarán, cuántas no tienen correo y cuántas se reenviarán. Si elige varios períodos, no aparece el envío masivo: envíe por empleado.

![Enviar y reenviar: DialogoEnviar](recursos/img/colillas/06-dialogo-enviar.png)

![Enviar y reenviar: EnviarFila](recursos/img/colillas/07-enviar-fila.png)

![Enviar y reenviar: DialogoPeriodo](recursos/img/colillas/08-dialogo-periodo.png)

![Enviar y reenviar: EnviarPeriodo](recursos/img/colillas/09-enviar-periodo.png)


Cuando termina el envío, la pantalla dice: «El envío terminó y la lista se actualizó.» Para ver el estado al momento, pulse **Actualizar**; la pantalla no cambia sola al terminar.

## Reenviar con motivo

Para volver a enviar una colilla ya enviada, pulse **Reenviar** y escriba el **motivo del reenvío**. El motivo es obligatorio y puede tener hasta **120 caracteres**. Sin motivo, el botón de confirmar no se habilita.

Cada colilla tiene un límite de reenvíos. Si lo alcanzó, la fila muestra el botón deshabilitado con la explicación: «Se alcanzó el límite de … reenvíos de esta colilla».

![Enviar y reenviar: DialogoReenviar](recursos/img/colillas/10-dialogo-reenviar.png)

![Enviar y reenviar: ReenviarSinMotivo](recursos/img/colillas/11-reenviar-sin-motivo.png)

![Enviar y reenviar: ReenviarLimite](recursos/img/colillas/12-reenviar-limite.png)

![Enviar y reenviar: FilaEnLimite](recursos/img/colillas/13-fila-en-limite.png)


## Estados del envío

- **Enviada:** el correo salió al servidor de correo.
- **Reenviada:** se volvió a enviar con motivo.
- **En proceso:** el envío está en curso. Pulse **Actualizar** más tarde.
- **Fallida:** el correo no salió. La fila dice el motivo (por ejemplo, dirección no válida o el servidor de correo no respondió). Corrija el dato o avise al administrador, y vuelva a enviar.
- **Sin correo:** el empleado no tiene un correo registrado. Regístrelo en Empleados y vuelva a enviar.
- **No enviada:** todavía no se ha enviado.

Con el filtro **Estado de envío** puede ver solo las fallidas, por ejemplo, para reenviarlas.

![Lista: SoloFallidas](recursos/img/colillas/14-solo-fallidas.png)


## Mensajes de error

- **No tiene permiso para enviar colillas por correo:** pida el permiso de actualizar Colillas a un administrador.
- **El período o el empleado ya no está disponible:** recargue la lista; puede que haya cambiado.
- **El empleado no tiene un correo válido registrado:** corríjalo en Empleados.
- **La selección no es válida:** revísela e inténtelo de nuevo.
- **No se pudo encolar el envío:** intente de nuevo. Si sigue igual, avise al administrador.
- **No pudimos consultar las colillas:** ocurrió un problema al cargar. Sus filtros se conservan; pulse **Reintentar**.
- **El rango no puede pasar de 12 meses:** acote las fechas.

![Enviar y reenviar: ErrorAlEnviar](recursos/img/colillas/15-error-al-enviar.png)

![Estados: ErrorDeCarga](recursos/img/colillas/16-error-de-carga.png)

![Estados: SinPermisoActualizar](recursos/img/colillas/17-sin-permiso-actualizar.png)


---

## Preguntas frecuentes

**¿Por qué no aparece un período?**
Solo aparecen los períodos acumulados. Si el período sigue abierto, no entra a la lista.

**¿Por qué no puedo enviar a todos los empleados de varios períodos?**
El envío a todo el período solo funciona con un único período elegido. Con varios períodos, envíe por empleado.

**¿Puedo reenviar una colilla sin motivo?**
No. El motivo del reenvío es obligatorio.

**¿Por qué la lista no se actualiza sola cuando termina un envío?**
Pulse **Actualizar** para ver el estado al momento.

---

[Volver al índice de Recursos humanos](readme.md)
