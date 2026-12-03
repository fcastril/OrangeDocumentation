[Regresar a Producción](../readme.md)

---

# Trazabilidad de la Orden de Producción

![Pantalla de Trazabilidad con la consulta por orden y el mensaje inicial](../recursos/img/trazabilidad/01-consulta-inicial.png)

---

## Descripción

La **trazabilidad** es la ficha completa de una **Orden de Producción (OP)**. Desde una sola pantalla puede ver:

- El **estado** de la orden hoy y a una fecha de corte, y su **avance**.
- Sus **líneas**: cada referencia con sus variantes y cantidades.
- Sus **movimientos** de inventario.
- Sus **movimientos de producción** por operación, con sus saldos.
- Sus **observaciones**, y puede agregar una nueva.
- Su **explosión de materiales** y su **historial de estados**, cuando esas secciones estén disponibles en su compañía.

Use esta pantalla cuando necesite revisar a fondo una orden. Para el resumen de muchas órdenes, use [Estado de las Órdenes de Producción](estados-orden-produccion.md) o [Control de Órdenes de Producción](control-ordenes-produccion.md).

Esta pantalla **no tiene exportación**.

---

## Acceso

Hay tres caminos:

1. En el menú principal, haga clic en **Producción**, luego en **Consultas/Reportes** y después en **Trazabilidad**. Elija la orden y pulse **Consultar**.
2. En el listado de [Órdenes de Producción](../movimientos/ordenes-produccion.md), use el botón **Trazabilidad** de la fila. La orden llega ya elegida.
3. En el [Estado de las Órdenes de Producción](estados-orden-produccion.md), use el botón **Trazabilidad** de la fila. Se abre en otra pestaña.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** en Trazabilidad | Ver la pantalla. |
| **Consultar** en Órdenes de Producción | Ver la orden y las secciones de la ficha. |
| **Actualizar** en Órdenes de Producción | Usar los botones **Congelar**, **Descongelar** y **Agregar observación**. |

Cada pestaña se carga **solo cuando la abre**. Si su perfil no tiene permiso para una sección, verá en esa pestaña el aviso «No tienes acceso a esta sección» y las demás pestañas siguen disponibles.

---

## Consulta

1. Elija la **Orden de Producción**. Puede escribir su código o su consecutivo, o elegirla de la lista. Cuando la orden se elige desde otra pantalla, ya aparece seleccionada.
2. Elija la **Fecha** de corte, si quiere ver la orden a una fecha anterior. Por defecto es hoy.
3. Haga clic en **Consultar**.

Si no elige una orden, verá: «Debe seleccionar una Orden de Producción». Mientras no consulte, verá el mensaje «Elige una orden y pulsa Consultar».

Con una fecha de corte pasada, verá el aviso: «Con corte al …: se muestran los registros hasta esa fecha.». Si la orden todavía no existía en esa fecha, verá: «La OP aún no existía al corte: el avance queda en 0 % y no hay movimientos ni operaciones.».

![Consulta de una orden con su fecha de corte](../recursos/img/trazabilidad/02-consulta.png)

---

## Encabezado de la orden

El encabezado queda **fijo** mientras navega por las pestañas. Muestra:

- **Estado actual** de la orden, y el **Estado al corte** si eligió una fecha anterior.
- **Avance al corte**, con su semáforo de color y los días que faltan o de atraso.
- **Fecha Orden**, **Fecha de Entrega** y **Documento Referencia**.
- Si la orden está **Activa**, **Cancelada** o **Congelada**, y quién la creó (**Creada por**).
- **Operación actual**: la operación en la que está la orden.

Si el corte usa el estado actual, verá: «El estado y los saldos usan el estado actual de la orden: el historial de estados todavía no está disponible.».

### Botones del encabezado

Si su perfil tiene **Actualizar** en Órdenes de Producción, el encabezado muestra:

| Botón | Qué hace |
|-------|----------|
| **Congelar** | Congela la orden. Pide confirmación: «¿Está seguro de Congelar este registro? No podrá modificarlo.». |
| **Descongelar** | Aparece en una orden congelada. La vuelve a dejar activa, con confirmación. |
| **Agregar observación** | Abre el diálogo para agregar una observación a la orden. Las observaciones solo se agregan: no se editan ni se borran. |

Si un botón está apagado, al pasar el cursor verá el motivo.

Para **editar** la orden use [Órdenes de Producción](../movimientos/ordenes-produccion.md): esta pantalla no la edita.

---

## Pestañas

Las pestañas están en este orden. Haga clic en cada una para verla.

### Orden de Producción

Muestra las **líneas de la orden**: cada referencia con su código y nombre, sus atributos principal y secundario, su lote, su cantidad y la cantidad total.

### Movimientos

Muestra los **movimientos de inventario** de la orden, con su consecutivo, fecha, tercero, documento de referencia, observaciones, cantidad y valor total. Si toca una fila, se despliega su **detalle**: código, nombre, atributos, cantidad, valor unitario, descuento, subtotal y los **costos** de la orden (**Costos Totales** y **Costos Unitario**).

Si la orden no tiene movimientos, verá: «No hay movimientos de inventario de esta orden a la fecha de corte.».

### Operaciones

Muestra los **movimientos de producción por operación**: cuándo y quién entró y salió de cada operación, y si el movimiento está anulado.

Debajo aparece la tabla de **saldos al corte**, por operación y responsable, con el saldo pendiente de cada uno. Esta tabla es el origen de lo que puede trasladar: vea [Movimientos de Producción](../movimientos/traslados-produccion.md).

*[Captura pendiente: insignia de ocupación en Operaciones (07-insignia-operaciones)]*

**Insignia de ocupación del responsable.** Junto al nombre del responsable de cada operación puede aparecer una insignia con su ocupación de hoy, por ejemplo «Lleno · 118 %». Solo aparece si:

- tiene permiso para consultar **Capacidad de terceros y planta**;
- la operación **todavía tiene saldo pendiente** en esta orden;
- el responsable tiene capacidad cargada y no se asigna por orden de llegada.

Si no se cumplen estas condiciones, la fila no muestra insignia.

| Insignia | Qué significa |
|----------|---------------|
| **Libre · N %** | Tiene menos del límite de Casi lleno de su tiempo ocupado (80 % por defecto): tiene espacio para recibir más trabajo. |
| **Casi lleno · N %** | Está entre el límite de Casi lleno y el de Lleno (80 % y 100 % por defecto). |
| **Lleno · N %** | Llegó al límite de Lleno (100 % por defecto) o lo pasó. |

Los límites son los umbrales de su compañía (vea [Umbrales de las alertas](../capacidad-terceros.md#umbrales-de-las-alertas)).

**Ayuda de la insignia:** pase el cursor sobre ella, llegue con el teclado o tóquela, y verá una explicación, por ejemplo: «Taller Uno tiene ocupado el 118 % de su tiempo. Se muestra mientras la operación no ha terminado.». Para cerrarla, pulse Esc o toque fuera de ella. Para ver la capacidad completa, vea [Capacidad de terceros y planta](../capacidad-terceros.md).

Si la orden no tiene movimientos de producción, verá: «No hay movimientos de producción de esta orden a la fecha de corte.».

### Histórico de Observaciones

Muestra todas las observaciones de la orden, con su **fecha**, su **usuario**, su **relevancia** y su texto. La relevancia va de **Crítica** a **Informativa**.

Desde esta pestaña puede usar **Agregar observación**. Para el detalle de cómo se escribe, vea [Órdenes de Producción](../movimientos/ordenes-produccion.md).

Si la orden no tiene observaciones, verá: «La orden no tiene observaciones.».

### Explosión de Materiales

Muestra los **materiales** que requiere la orden, por tipo de material, con la **cantidad requerida** de cada uno.

Si su compañía todavía no tiene disponible esta sección, verá: «La explosión de materiales no está disponible todavía en esta compañía. No es un error: se activará cuando se verifique la función de consumos.». Si la orden no tiene hoja de consumos, verá: «Esta OP no tiene hoja de consumos.».

### Historial de estados

Muestra cada **cambio de estado** de la orden: el **Estado**, las fechas **Desde** y **Hasta** (en la fila vigente, **Hasta** dice **Vigente**), el **Usuario**, el **Motivo** y el **Origen del dato**. El origen puede ser **Aplicación** (cambio hecho en OrangeERP), **Sistema anterior** o **Carga inicial**.

Si su compañía todavía no tiene el historial disponible, verá: «El historial de estados todavía no está disponible para esta compañía. Cuando se active, aquí verá cada cambio con su fecha.». Si la orden no tiene cambios registrados, verá: «La orden no tiene cambios de estado registrados.».

### Modificaciones

Esta pestaña aparece **deshabilitada**: su contenido todavía no está disponible en esta versión.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «Debe seleccionar una Orden de Producción» | Elija una orden antes de consultar. |
| «No se pudo consultar la orden» | Inténtelo de nuevo. Si persiste, avise al administrador. |
| «No se pudo cargar esta sección» | Las demás pestañas siguen disponibles. Pulse **Reintentar** o vuelva a intentarlo. |
| «No tienes acceso a esta sección» | Su perfil no tiene permiso para esa pestaña. Pida acceso al administrador. |
| «La orden ya no existe o no pertenece a esta compañía.» | Busque la orden de nuevo. |
| «No hay conexión con el servidor. Revisa tu red e inténtalo de nuevo.» | Revise su conexión y vuelva a intentar. |

---

## Preguntas frecuentes

### ¿Por qué no veo el botón Congelar o Agregar observación?

Su perfil no tiene el permiso de **Actualizar** en Órdenes de Producción. Pida a su administrador que lo revise.

### ¿Por qué no puedo exportar esta pantalla?

La trazabilidad no tiene exportación. Para un resumen en Excel o PDF, use [Estado de las Órdenes de Producción](estados-orden-produccion.md) o [Control de Órdenes de Producción](control-ordenes-produccion.md).

### ¿Por qué la fecha de corte cambia lo que veo?

Porque el estado, el avance y los saldos se calculan **a esa fecha**. Con una fecha pasada, verá solo los registros hasta ese día. Si la orden todavía no existía, el avance queda en 0 %.

### ¿Qué significa «Avance al corte»?

Es el porcentaje de la orden que ya avanzó a la fecha de corte, con su semáforo. Vea la explicación del semáforo en [Estado de las Órdenes de Producción](estados-orden-produccion.md).

### ¿Por qué no veo la insignia de ocupación en Operaciones?

Puede faltar una de estas condiciones: permiso para consultar **Capacidad de terceros y planta**, saldo pendiente en la operación, capacidad cargada para ese responsable, o que el responsable se asigne por orden de llegada. Vea [Operaciones](#operaciones).

### ¿Por qué una pestaña dice que no hay acceso?

Su perfil no tiene permiso para esa sección. Las demás pestañas siguen disponibles. Pida a su administrador que revise sus permisos.

---

[Regresar a Producción](../readme.md)
