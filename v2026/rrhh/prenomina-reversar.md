[Regresar a Talento Humano](readme.md)

---


# Reversar la acumulación de la prenómina

> **Función aún no habilitada.** Este manual describe cómo va a funcionar la reversa. Mientras la empresa no la habilite, el botón no aparece y las correcciones se hacen en el sistema anterior.



---

## Para qué sirve

Reversar sirve para **corregir un error en un período ya acumulado**. Deshace la acumulación para que pueda revisar los datos, recalcular y volver a acumular.

Reversar **no borra nada del historial**: los asientos contables se anulan, pero siguen visibles con su número y su motivo.

## Quién puede reversar

- Necesita el permiso **Anular** sobre la opción Prenómina (113).
- Con solo **Actualizar** no puede reversar. El botón no aparece.
- El administrador debe habilitar la función. Si no está habilitada, el botón no aparece.

## Dónde está

Abra el período en la lista de Prenómina y entre a la pestaña **Acumulado**. El botón **Reversar acumulación** aparece ahí, solo cuando el período está acumulado.

![Reversar acumulación: BotonDisponible](recursos/img/prenomina-reversar/01-boton-disponible.png)

![Reversar acumulación: OcultoSinPermiso](recursos/img/prenomina-reversar/02-oculto-sin-permiso.png)


## Paso a paso

1. **Pulse Reversar acumulación.** La ventana revisa qué se puede deshacer y muestra la previsualización: cuántos renglones se eliminan, cuántos empleados vuelven a estar sin acumular y qué números de asiento se anulan.
2. **Lea las advertencias.** Si ya se enviaron colillas por correo, si se aplicaron conceptos permanentes o si es posible que ya se hayan hecho pagos, la ventana lo dice. Marque cada casilla para confirmar que la entiende. Sin marcarlas todas, el botón de confirmar no se habilita.
3. **Escriba el motivo.** Debe tener entre **10 y 120 caracteres**, en una sola línea y sin caracteres especiales. El motivo queda en la bitácora.
4. **Escriba el código del período** tal como aparece en la ventana. Debe coincidir exactamente.
5. **Pulse Reversar acumulación.** No cierre la ventana ni vuelva a pulsar mientras dice «Reversando la acumulación…».

![Reversar acumulación: Previsualizacion](recursos/img/prenomina-reversar/03-previsualizacion.png)

![Reversar acumulación: MotivoInvalido](recursos/img/prenomina-reversar/04-motivo-invalido.png)

![Reversar acumulación: Confirmando](recursos/img/prenomina-reversar/05-confirmando.png)


Al terminar, la pantalla muestra: «Acumulación del período … reversada. El período quedó abierto para corregirlo y volver a acumular.» El período vuelve a **Abierto** sin recargar la página.

![Reversar acumulación: Exito](recursos/img/prenomina-reversar/06-exito.png)


## Qué deshace y qué conserva

**Se deshace:**

- Los valores acumulados de cada empleado del período.
- Los asientos de nómina y de provisiones pasan a **anulados**. Quedan con su número, sus líneas, el motivo, el usuario y la fecha de anulación.
- El período vuelve a quedar abierto.

**Se conserva:**

- El registro de los asientos anulados, para auditoría.
- Un respaldo de los renglones reversados.
- La bitácora: cada intento queda registrado (éxito, rechazo, fallo o ensayo), con usuario, período, motivo y resultado.

Si vuelve a acumular, se crean dos asientos nuevos con números nuevos.

## Cuándo no se puede reversar

Si el sistema no puede reversar, no cambia nada y muestra el motivo antes de confirmar o al intentarlo:

- **El período contable está cerrado:** «El período contable de los asientos está cerrado, por eso no se puede reversar. Pide que lo reabran si corresponde.»
- **Hay períodos posteriores ya acumulados con empleados de este período:** «Reversa primero esos períodos.»
- **Ya se transmitió como nómina electrónica:** «Este período ya se transmitió como nómina electrónica y no se puede reversar.»
- **Es un período extra:** «Los períodos extra no se pueden reversar desde esta aplicación.»
- **La función está apagada:** «Reversar acumulaciones desde esta aplicación aún no está habilitado.»
- **Otra persona está reversando el mismo período:** «Espera un momento y vuelve a intentar.»

![Reversar acumulación: BloqueadoPeriodoContableCerrado](recursos/img/prenomina-reversar/07-bloqueado-periodo-contable-cerrado.png)

![Reversar acumulación: ErrorPeriodoContableCerrado](recursos/img/prenomina-reversar/08-error-periodo-contable-cerrado.png)


## Otros mensajes

- **No tiene permiso para anular acumulaciones de la prenómina:** pida el permiso Anular a un administrador.
- **No hay conexión con el servidor. No se reversó nada:** intente de nuevo.
- **El servidor no pudo reversar la acumulación. No se cambió nada:** avise al administrador. Lo mismo si aparece que la verificación detectó diferencias y se revirtió todo.
- **El período ya no está acumulado:** otra persona lo reversó antes. La pantalla se actualiza sola.

![Reversar acumulación: ErrorSinPermiso](recursos/img/prenomina-reversar/09-error-sin-permiso.png)


## Cambios de otros usuarios en vivo

Si otro usuario reversa la acumulación mientras usted mira el período, la ficha se actualiza sola y muestra: «Otro usuario reversó la acumulación de este período. La pantalla se actualizó.»

![Reversar acumulación: OtroUsuarioReverso](recursos/img/prenomina-reversar/10-otro-usuario-reverso.png)


---

## Preguntas frecuentes

**¿Puedo reversar y volver a acumular sin perder nada?**
Sí. Se conservan los asientos anulados y el respaldo. Al volver a acumular, se crean asientos nuevos.

**¿Por qué el botón no aparece?**
Revise que tenga el permiso **Anular** de Prenómina, que el período esté acumulado y que la función esté habilitada.

**¿Por qué pide escribir el código del período?**
Para confirmar que está reversando el período correcto.

---

[Volver al índice de Recursos humanos](readme.md)
