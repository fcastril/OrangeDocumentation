[Regresar a Talento Humano](readme.md)

---

# CONCEPTOS PERMANENTES

## Qué es

Los conceptos permanentes son los descuentos y devengos que se repiten en cada período para cada empleado, por ejemplo una cuota fija de préstamo. Están en la opción 112 (Conceptos permanentes), dentro de **Movimientos** de Talento Humano.

La prenómina toma estos conceptos en cada período y los aplica al empleado. Usted los crea y los mantiene aquí; no hace falta volver a digitarlos cada mes.

> La pantalla no calcula el descuento final. El valor que se descuenta en cada período lo calcula la prenómina.

### Qué ve cada permiso

- **Consultar:** ve el listado. Los importes solo aparecen con este permiso.
- **Crear:** ve el botón **Nuevo concepto permanente** y puede crear conceptos.
- **Actualizar:** puede abrir un concepto con **Abrir** y cambiarlo.
- **Eliminar:** ve la acción de eliminar en cada fila.

Si solo tiene **Consultar**, la fila muestra **Ver** en lugar de **Abrir**, el diálogo aparece con todos los campos deshabilitados y no hay botón **Guardar**.

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para ver los conceptos permanentes.*

### Pantalla principal

Arriba aparecen el título **Conceptos permanentes**, el indicador **En vivo**, el botón **Nuevo concepto permanente** (solo con permiso de crear) y dos filtros:

- **Activo:** Todos, Activos, Inactivos.
- **Permanente:** Todos, Permanentes, No permanentes.

Ambos filtros vienen en **Todos**. Use el buscador para encontrar un concepto por empleado o por concepto; no distingue mayúsculas ni tildes. El listado empieza ordenado por fecha de inicio, de la más reciente a la más antigua.

Columnas del listado:

| Columna | Qué muestra |
|---------|-------------|
| Consecutivo | El número del concepto. Un número repetido es válido y no se marca. |
| Fecha de inicio | Desde cuándo existe el concepto. |
| Inicio de deducción | Desde cuándo la prenómina empieza a descontar. |
| Empleado | Código y nombre del empleado. |
| Concepto | Código y nombre del concepto. |
| Valor base | El importe, o **No aplica** si el concepto es permanente. |
| Valor de descuento | El importe que se descuenta en cada período. |
| Permanente | **Sí** o **No**. |
| Activo | **Activo** o **Inactivo**. |

En pantallas pequeñas, cada concepto se muestra como una tarjeta: el empleado y el estado en la primera línea, el concepto y el valor de descuento en la segunda.

![Listado](recursos/img/conceptos-permanentes/01-listado.png)

Si no hay conceptos todavía, la pantalla dice *Aún no hay conceptos permanentes* y, con permiso de crear, ofrece el botón **Nuevo concepto permanente**. Si el filtro no encuentra nada, dice que no hay resultados para esa búsqueda o filtro. Si la carga falla, aparece el botón **Reintentar**.

### Permanente y no permanente

- **Permanente:** el concepto se descuenta siempre, en cada período. No lleva valor base.
- **No permanente:** el concepto tiene un valor base y va dejando saldo a medida que se descuenta. Cuando el saldo se termina, deja de descontar.

Al marcar **Permanente**, el campo **Valor base** se deshabilita, muestra 0 y dice *Un concepto permanente no lleva valor base.* Al desmarcarlo, el valor base vuelve a ser obligatorio y debe ser mayor que 0.

### Fecha de inicio y de inicio de deducción

- **Fecha de inicio:** la fecha de inicio del concepto.
- **Inicio de deducción:** la fecha desde la que la prenómina empieza a descontar. **La prenómina usa esta fecha.**

Si la fecha de inicio de deducción es anterior a la fecha de inicio, el sistema lo muestra como dato histórico por revisar (ver abajo).

---

## Crear un concepto permanente

1. Pulse **Nuevo concepto permanente**.
2. Se abre el diálogo **Nuevo concepto permanente**, con una sola sección: **Datos del concepto permanente**. El cursor queda en **Empleado**.
3. Elija el **Empleado**. Escriba el código o el nombre y elija de la lista.
4. Elija el **Concepto**. Escriba el código o el nombre y elija de la lista.
5. Escriba la **Fecha de inicio** y el **Inicio de deducción**.
6. Escriba el **Valor de descuento**, con hasta 2 decimales.
7. Marque **Permanente** si el concepto no lleva valor base. Si no, escriba el **Valor base** (mayor que 0).
8. Revise **Activo**. Viene marcado; desmárquelo solo si el concepto no debe aplicarse.
9. Pulse **Guardar**.

Al guardar se muestra **Concepto permanente creado.**

### Consecutivo

El campo **Consecutivo** viene con el número siguiente de su compañía: *Consecutivo sugerido: 15.* Puede cambiarlo. **Repetir un consecutivo es válido**: el sistema no lo rechaza ni lo marca en el listado.

Si la sugerencia no llega, el campo queda vacío con el aviso *No pudimos sugerir el consecutivo; escríbelo.* Escriba el número y siga con el resto de los datos.

El consecutivo debe ser un número entero mayor que 0.

### Valor base en 0

Cuando el concepto está marcado como **Permanente**, el valor base queda en 0. Al guardar, el sistema lo deja en 0 aunque lo haya escrito antes.

### Avisos que no impiden guardar

Algunos datos no impiden guardar, pero conviene revisarlos. Aparecen debajo del campo y, al guardar, el mensaje **Guardado con avisos** indica que el concepto quedó guardado:

- **El descuento es mayor que el valor base:** la prenómina descontará solo lo que quede de saldo.
- **El valor base es menor que lo ya acumulado:** el saldo ya descontado supera el nuevo valor base.

![Crear](recursos/img/conceptos-permanentes/06-crear.png)

![Aviso de descuento mayor](recursos/img/conceptos-permanentes/10-aviso-descuento-mayor.png)

### Datos históricos por revisar

Cuando abre un concepto que se creó antes, puede aparecer el recuadro **Datos históricos por revisar**. Son avisos informativos; no le impiden guardar ni cambiar nada:

- *La fecha de inicio de la deducción es anterior a la fecha de inicio.*
- *Hay otro concepto permanente activo del mismo empleado y concepto.*

Si corrige un dato, el aviso desaparece. Solo se revisan los datos que usted cambia.

![Datos históricos](recursos/img/conceptos-permanentes/11-datos-historicos.png)

### Errores al escribir

Si falta un dato o no es válido, el sistema no guarda y muestra el resumen **Revisa estos datos antes de guardar:** con un enlace a cada campo. Los mensajes indican qué corregir, por ejemplo:

- *Elige el empleado.* / *Elige el concepto.*
- *Elige la fecha de inicio.* / *Elige la fecha en que empieza la deducción.*
- *Escribe un valor mayor que 0, con hasta 2 decimales.*
- *Escribe el valor base (mayor que 0).*
- *El valor no puede superar 999.999.999.999,99.*

![Errores al guardar](recursos/img/conceptos-permanentes/09-errores-al-guardar.png)

Si el guardado falla por otra razón, aparece *No se pudo guardar. Inténtalo de nuevo. No se guardó nada.* Ningún dato queda a medias: o se guarda todo o no se guarda nada.

---

## Editar un concepto permanente

1. En la fila, pulse **Abrir** (con permiso de actualizar) y cambie los datos.
2. Pulse **Guardar**. Se muestra **Concepto permanente guardado.**

Puede cambiar el valor de descuento, el valor base, las fechas, el consecutivo, **Permanente** y **Activo**.

### Con descuentos acumulados

Si el concepto ya tiene descuentos aplicados en la prenómina, aparece el aviso **Este concepto ya tiene descuentos acumulados: no se puede cambiar el empleado ni el concepto. Si ya no se debe aplicar, desactívalo.** En ese caso:

- **Empleado** y **Concepto** aparecen deshabilitados, con su valor. No se pueden cambiar.
- Los demás campos siguen editables.

Esta regla evita que el historial de descuentos quede mezclado entre personas o conceptos. Si el concepto ya no debe aplicarse, use **Activo** (ver abajo) en vez de cambiar el empleado o el concepto.

Si el valor base queda por debajo de lo ya descontado, aparece el aviso *El valor base es menor que lo ya acumulado.*

![Con historia - campos bloqueados](recursos/img/conceptos-permanentes/12-con-historia-campos-bloqueados.png)

### Ver sin permiso de actualizar

Con solo **Consultar**, la fila dice **Ver**. El diálogo muestra *Concepto permanente* con todos los campos deshabilitados y sin botón **Guardar**. Use **Cerrar** para salir.

![Ver solo lectura](recursos/img/conceptos-permanentes/13-ver-solo-lectura.png)

---

## Eliminar un concepto permanente

1. En la fila, pulse **Eliminar** (con permiso de eliminar).
2. Confirme en el diálogo **¿Eliminar el concepto permanente de [empleado] · [concepto]?** El aviso *Esta acción no se puede deshacer* aparece debajo.
3. Pulse **Eliminar concepto permanente**. Se muestra **Concepto permanente eliminado.**

Use **Cancelar** para salir sin cambiar nada. El foco inicial del diálogo queda en **Cancelar**.

![Eliminar](recursos/img/conceptos-permanentes/14-eliminar.png)

### Concepto con descuentos acumulados

Si el concepto ya tiene descuentos acumulados, **no se elimina**. El diálogo muestra:

*No se puede eliminar: tiene descuentos acumulados. Puedes desactivarlo.*

Para dejar de aplicar el concepto, **desactívelo**:

1. Pulse **Desactivar en su lugar** (requiere permiso de actualizar).
2. Se guarda el concepto con **Activo** desmarcado. Se muestra **Concepto permanente desactivado.**

Con solo permiso de consulta o sin permiso de actualizar, el diálogo muestra el aviso pero no el botón **Desactivar en su lugar**. Pida a un administrador de Talento Humano que lo desactive o cambie su perfil.

![Eliminar con historia](recursos/img/conceptos-permanentes/15-eliminar-con-historia.png)

![Desactivar en su lugar](recursos/img/conceptos-permanentes/16-desactivar-en-su-lugar.png)

### Otros mensajes al eliminar

- *Este concepto permanente ya no existe.* El diálogo se cierra y el listado se actualiza.
- *No tienes permiso para eliminar. Pide a un administrador que cambie tu perfil.* No se borra nada.
- *No se pudo eliminar. Inténtalo de nuevo. No se borró nada.* Vuelva a intentarlo.

---

## Activo

- **Activo:** el concepto se aplica en la prenómina de cada período.
- **Inactivo:** el concepto queda guardado pero no se aplica. Úselo cuando el descuento ya no debe hacerse, sobre todo si tiene descuentos acumulados y no se puede eliminar.

El filtro **Activo** del listado ayuda a encontrar los inactivos. Un concepto inactivo se muestra con el texto **Inactivo**, no solo con color.

---

## Cambios de otros usuarios en vivo

La pantalla se actualiza sola cuando otro usuario de la compañía crea, modifica o elimina un concepto permanente. No tiene que recargar la página.

Si está editando un concepto que otro usuario cambió o eliminó, verá un aviso:

- **Otro usuario modificó este concepto permanente.** Pulse **Ver sus cambios** para cargar la versión nueva. Si tenía cambios sin guardar, se reemplazarán por los del otro usuario.
- **Otro usuario eliminó este concepto permanente. Ya no se puede guardar.** El botón **Guardar** queda deshabilitado.
- **Otro usuario ya eliminó este concepto permanente.** Cierre el diálogo y revise el listado.

Si la conexión se corta, el indicador **En vivo** cambia para avisarlo. Los datos que ya están en pantalla siguen visibles hasta que se restablezca la conexión.

![Otro usuario modifica](recursos/img/conceptos-permanentes/17-otro-usuario-modifica.png)

![Editando y lo eliminaron](recursos/img/conceptos-permanentes/18-editando-y-lo-eliminaron.png)

---

## Preguntas frecuentes

**¿En qué se diferencia un concepto permanente de una novedad?**
Una novedad (opción 111 (Novedades)) aplica solo al período en que se registra. Un concepto permanente se aplica en cada período hasta que lo desactive o, si no es permanente, se agote su saldo.

**¿Por qué el listado muestra «No aplica» en el valor base?**
Porque el concepto es permanente y no lleva valor base.

**¿Por qué no puedo cambiar el empleado de un concepto?**
Porque ya tiene descuentos acumulados. Para dejar de aplicarlo, desactívelo y cree un concepto nuevo para el empleado o el concepto correcto.

**¿Puedo repetir un consecutivo?**
Sí. El consecutivo se sugiere, pero repetirlo es válido.

**¿Qué hago si el descuento aparece como 0 en la prenómina?**
Revise que el concepto esté **Activo**, que la fecha de inicio de deducción ya haya llegado y que el valor base tenga saldo disponible (para los no permanentes).

**¿Cuánto se va a descontar exactamente?**
Lo calcula la prenómina en cada período. Esta pantalla guarda el concepto y su valor de descuento; no muestra el saldo.

**¿Por qué no veo los importes en el listado?**
Los importes solo aparecen con permiso de consulta. Pida a un administrador de Talento Humano que revise sus permisos.

**¿Puedo exportar o importar la lista?**
No. Esta pantalla no tiene exportar ni importar.

---

[Volver al índice de Talento Humano](readme.md) · [Volver a Novedades](novedades.md)
