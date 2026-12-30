[Regresar a Producción](../readme.md)

---

# Movimientos de Producción

![Listado de movimientos de producción con filtros y filas de traslado](../recursos/img/traslados/01-listado.png)

---

## Descripción

Un **movimiento de producción** (traslado) registra que una cantidad de una Orden de Producción **pasó de una operación a otra**, por ejemplo, de corte a costura, y quién la tiene en cada punto.

Cada fila del listado reúne la **salida** de la operación de origen y la **entrada** de la operación de destino. Así sabe cuánto se ha producido en cada paso y cuánto falta por trasladar.

Desde esta opción puede:

- Ver el listado de movimientos y filtrarlo.
- Registrar un movimiento nuevo.
- **Iniciar producción** de una orden que todavía no ha empezado.
- Editar un movimiento, si se puede.
- **Anular** un movimiento.
- **Imprimir** un movimiento.
- Consultar los **saldos disponibles** de una orden.

Para ver todo lo que tiene una orden, use la [Trazabilidad de la orden](../consultas/trazabilidad-orden-produccion.md). Para crear o editar la orden de producción, use [Órdenes de Producción](ordenes-produccion.md).

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Movimientos**, haga clic en **Movimientos de Producción**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el listado, la ficha de cada movimiento y los saldos. |
| **Crear** | Registrar un movimiento nuevo y **Iniciar producción**. |
| **Actualizar** | Editar un movimiento. |
| **Anular** | Anular un movimiento. |
| **Imprimir** | Imprimir un movimiento. |

Si falta un permiso, **el botón no aparece**. Por ejemplo, sin **Crear** no verá **Nuevo traslado** ni **Iniciar producción**. Si el permiso falta al guardar, verá: «No tienes permiso para registrar traslados.» o «No tienes permiso para editar traslados.».

---

## Pantalla principal (listado)

### Qué ve cada perfil

- **Con permiso para consultar:** ve los filtros, el listado y las acciones de cada fila según sus permisos.
- **Sin permiso para consultar:** la pantalla indica que su perfil no tiene acceso. No se carga ningún dato.

### Filtros

Escriba o elija los filtros y haga clic en **Aplicar filtros**. Para quitarlos todos, haga clic en **Limpiar**.

| Filtro | Qué hace |
|--------|----------|
| **Buscar** | Busca por orden, operación, responsable o fecha. Escriba al menos 2 caracteres. |
| **Orden de Producción** | Muestra solo los movimientos de esa orden. |
| **Operación (origen o destino)** | Muestra los movimientos que salen o entran a esa operación. |
| **Responsable (origen o destino)** | Muestra los movimientos de ese responsable. |
| **Fecha desde** y **Fecha hasta** | Rango de fechas del movimiento. La fecha desde no puede ser posterior a la fecha hasta. |
| **Estado** | **Todos**, **Activo** o **Anulado**. |
| **Solo inconsistentes** | Muestra solo los pares heredados incompletos. |

### Cómo leer el listado

| Columna | Qué significa |
|---------|---------------|
| **Orden de Producción** | Orden a la que pertenece el movimiento. |
| **Operación (origen → destino)** | Operación de donde sale y operación a donde llega. Si no hay origen, verá **Inicio de producción**. Si no hay destino, verá **Sin entrada**. |
| **Responsable (origen → destino)** | Quién entrega y quién recibe. |
| **Fecha Mvto** | Fecha del movimiento. |
| **Fecha Entrega** | Fecha de entrega de la operación de destino. |
| **Fecha Entrega Real** | Fecha en que la operación de origen entregó el lote. Se registra en el movimiento que puso el lote en esa operación (ver «Entrega real»). |
| **Cantidad** | Cantidad trasladada. |
| **Estado** | **Activo** o **Anulado**. |
| **Tipo** | **Traslado** (de una operación a otra), **Inicio** (la primera entrada de la orden) o **Heredado** (un par que viene del sistema anterior). |
| **Acciones** | Botones de la fila (ver abajo). |

Si un par está incompleto, verá la marca **Inconsistente** y su motivo:

| Motivo | Qué significa |
|--------|---------------|
| La salida no tiene entrada en la operación destino. | Falta la entrada. |
| La entrada no tiene salida en la operación origen. | Falta la salida. |
| La salida y la entrada no tienen el mismo estado. | Una está anulada y la otra no. |
| La salida tiene más de una entrada. | Hay una entrada de más. |
| El par heredado está incompleto. | Revise el movimiento con su administrador. |

Los movimientos inconsistentes **no se pueden editar**, solo anular. Use el filtro **Solo inconsistentes** para encontrarlos.

Si no hay movimientos, verá: «No hay traslados.». Si los filtros no encuentran nada, verá: «Ningún traslado coincide con los filtros.».

![Listado con un movimiento marcado como inconsistente y su motivo](../recursos/img/traslados/02-inconsistente.png)

### Acciones por fila

| Botón | Permiso | Qué hace |
|-------|---------|----------|
| **Ver el traslado** | Consultar | Abre la ficha del movimiento. |
| **Editar el traslado** | Actualizar | Abre el formulario para cambiar el movimiento. |
| **Anular el traslado** | Anular | Anula el movimiento. Pide confirmación. |
| **Imprimir el traslado** | Imprimir | Muestra la vista previa del comprobante. |
| **Ver la trazabilidad de la orden** | Consultar en Trazabilidad | Abre la [trazabilidad](../consultas/trazabilidad-orden-produccion.md) de la orden. |

---

## Ficha del traslado

La ficha muestra:

- **Traslado**: número del movimiento.
- **Par**: la salida y la entrada. Si es el inicio, dice que es la entrada de inicio de producción, sin salida.
- **Origen** y **Destino**: operación (con su ícono y su color) y responsable de cada lado.
- **Fechas**: movimiento, entrega y entrega real.
- **Estado** y **Tipo**.
- **Líneas por variante**: cada referencia y variante con su atributo principal, su atributo secundario, su cantidad y el total.

Si el movimiento viene de un **documento de inventario**, verá: «Este traslado viene de un documento de inventario (n.º …): se gestiona desde el documento.». En ese caso no se edita ni se anula aquí.

Desde la ficha puede usar **Editar**, **Anular**, **Imprimir**, **Ver la orden** (la orden de producción) y **Trazabilidad**.

![Ficha del movimiento con el origen, el destino y las líneas por variante](../recursos/img/traslados/03-ficha.png)

---

## Imprimir

**Imprimir** abre una **vista previa** del comprobante dentro de la pantalla. Desde ella:

- **Imprimir** envía el comprobante a su impresora.
- **Ver PDF** abre el comprobante en una pestaña nueva del navegador, desde donde puede imprimirlo o guardarlo.
- **Cerrar** vuelve a la pantalla.

Un movimiento anulado no se imprime: verá «El traslado está anulado y no se imprime.».

---

## Registrar un movimiento

1. Haga clic en **Nuevo traslado**.
2. Elija la **Orden de Producción**. Se consultan sus saldos («Consultando los saldos…»). Si la orden no tiene saldos, verá: «La orden no tiene saldos para trasladar.».
3. Elija el **Origen**:
   - **Operación de origen**.
   - **Responsable de origen**: solo aparecen responsables con saldo en esa operación.
4. Elija el **Destino**:
   - **Operación de destino**: debe ser distinta del origen y estar en la ruta de la orden.
   - **Responsable de destino**.
5. Escriba la **Fecha del movimiento** y la **Fecha de Entrega**. La fecha de entrega debe ser posterior a la fecha del movimiento. Vea [Fecha de entrega sugerida](#fecha-de-entrega-sugerida).
6. Si la operación de origen ya entregó el lote, escriba la **Entrega real de la operación de origen** (opcional). Vea «Entrega real».
7. En **Cantidades a mover**, escriba cuánto mover de cada variante. Cada fila muestra su **Saldo** disponible; el máximo aparece como «Máximo …».
   - Haga clic en **Mover todo el saldo** para pasar todo lo disponible de la variante.
   - Haga clic en **Limpiar cantidades** para empezar de nuevo.
8. Haga clic en **Guardar traslado**. Verá «Traslado … guardado.».

Debe mover al menos una variante con cantidad mayor que cero. Las operaciones de origen y destino se muestran con su **ícono** y su **color**, igual que en el resto de la pantalla.

![Formulario de nuevo traslado con origen, destino y cantidades por variante con su saldo](../recursos/img/traslados/04-formulario.png)

### Capacidad del taller destino

*[Captura pendiente: resumen de capacidad del taller destino en Lleno (01-traslado-sobrecarga)]*

Si el responsable de destino es un taller o un área con **capacidad registrada** en [Capacidad de terceros y planta](../capacidad-terceros.md), verá debajo de la tarjeta **Destino** un resumen de su carga. Aparece solo cuando ya eligió la operación y el responsable de destino, y escribió al menos una cantidad. No tiene botón: se actualiza sola al cambiar el destino o las cantidades.

El resumen muestra:

- **Capacidad**: lo que el taller puede producir, por ejemplo «252 unidades por día». La unidad es la de su compañía. Si el taller tiene una **capacidad propia para la operación de destino** (la excepción por operación de [Capacidad de terceros y planta](../capacidad-terceros.md#excepción-por-operación)), el resumen mide con esa; si no la tiene, usa la capacidad general del taller. Cuando mide con la de la operación, la unidad de tiempo es la de esa operación.
- **Carga actual**: lotes y unidades que tiene en proceso.
- **Días de carga** y **Libre después de este traslado**: cuándo queda libre el taller si recibe este traslado.
- **Ocupado**: por ejemplo, «52 % → 71 %» (antes y después de este traslado), con dos barras. El texto dice lo mismo que las barras.
- **Este traslado suma** las unidades y los días que agrega.

Los umbrales de Casi lleno y Lleno son los de su compañía (vea [Umbrales de las alertas](../capacidad-terceros.md#umbrales-de-las-alertas)).

Si hay algo que revisar, verá **advertencias** debajo. Cada advertencia tiene su severidad, escrita con texto:

| Severidad | Cuándo aparece |
|-----------|----------------|
| **Importante** | El taller queda en **Lleno** (desde el umbral de Lleno de su compañía, 100 % por defecto). |
| **Aviso** | **Casi lleno** (desde el umbral de Casi lleno, 80 % por defecto); el taller queda ocupado después de la fecha de entrega de la orden; más lotes de los que admite a la vez; un lote fuera de lo normal; la capacidad venció. |
| **Información** | La unidad de la capacidad cambió; el taller no tiene capacidad; no hay historia suficiente para sugerir valores; o es un recurso interno en modo cola. |

Se muestran hasta tres advertencias. Pulse **Ver N más** para ver el resto.

**Las advertencias informan: no impiden guardar el traslado.** Puede guardarlo aunque aparezcan.

Otros estados del resumen:

- **Sin advertencias de capacidad.**: el taller está **Libre**.
- **Recurso sin capacidad**: aparece con el aviso y el botón **Configurar capacidad** (solo si tiene permiso para cambiarla).
- **Modo cola** (área interna, que recibe el trabajo **por orden de llegada**): no muestra porcentaje. Dice, por ejemplo, «101 lotes en cola, el más viejo 47 días».
- **Calculando la capacidad del taller…**: mientras calcula.
- **No pudimos calcular la capacidad ahora. Puedes guardar el traslado igual.**: pulse **Reintentar** o guarde sin esperar.

Si su perfil no tiene permiso para consultar la capacidad, el resumen no aparece y el traslado funciona como siempre.

### Fecha de entrega sugerida

La fecha de entrega es obligatoria y puede escribirla a mano. Para ayudarle, el sistema puede **sugerirla**:

- Se sugiere **una vez**, cuando ya hay orden, operación de destino, fecha del movimiento y al menos una cantidad, y el campo de fecha de entrega está vacío. Si usted ya escribió una fecha, no la cambia.
- Puede también pulsar **Calcular fecha sugerida** en cualquier momento.

La sugerencia indica la regla que usó:

- **Por plazo**: el plazo normal de la operación de destino. Por ejemplo: «Entrega sugerida: 10/12/26. Por plazo de la operación: 10/12/26.».
- **Por capacidad**: el taller termina su carga después del plazo normal, así que la fecha espera a que se libere. Por ejemplo: «Entrega sugerida: 18/12/26», con la fecha por plazo (10/12/26) y la fecha en que el taller queda libre después de este traslado (18/12/26), y el botón **Usar la fecha sugerida**.
- **Por plazo, con el taller libre antes**: si el taller queda libre antes de esa fecha, lo verá escrito, por ejemplo: «El taller queda libre el 07/12/26, antes de esa fecha».

Si la sugerencia es por capacidad, el campo **no se cambia solo**: para usar la fecha combinada pulse **Usar la fecha sugerida**. Si ya escribió una fecha, solo verá el botón; no se reemplaza su fecha. Puede cambiar cualquier fecha sugerida.

Si no hay capacidad para calcular, verá la sugerencia por plazo de siempre, sin avisos extra.

**Cómo se calcula el plazo:**

- Usa solo la **operación de destino** de la ruta.
- Por cada referencia, las operaciones con unidad **días** aportan su plazo fijo por lote: el plazo no se multiplica por la cantidad. Las operaciones con unidad **horas** o **minutos** multiplican el tiempo por la cantidad y lo convierten en días con los **minutos productivos por día** de su compañía (con redondeo hacia arriba).
- El movimiento toma los días de la referencia que más tarde.
- La fecha sugerida es la **fecha del movimiento más esos días hábiles**. Los días hábiles y los días no laborables son los de la [configuración de producción](../configuracion/configuracion-produccion.md) de su compañía.
- Pulse **Ver cómo se calculó** para ver el detalle por referencia.

La sugerencia es **solo una ayuda**: nunca bloquea el guardado ni cambia lo que usted escribió. Si la fecha sugerida no es posterior a la del movimiento, verá: «La fecha sugerida no es posterior a la del movimiento: no se aplicó. Escribe la fecha de entrega.».

Si no hay datos para sugerir, verá qué falta: elegir la orden, la operación de destino, la fecha del movimiento o una cantidad. Si el cálculo falla, verá: «No se pudo calcular la fecha sugerida; puedes escribirla a mano.».

### Entrega real de la operación de origen

Use este campo cuando la operación de origen ya entregó el lote y quiere dejar registrada la fecha real de esa entrega.

- Es **opcional**. No puede ser anterior a la fecha del movimiento.
- La fecha se guarda en el **movimiento que puso el lote en la operación de origen**, no en el movimiento nuevo. Por eso el movimiento nuevo queda sin entrega real, y la ficha y el listado muestran la fecha real en la fila de origen.
- Si después **edita o borra** esa entrega, se actualiza el movimiento de origen. Si **anula** el movimiento que la registró y ningún otro movimiento activo sale de esa misma entrada, la entrega real vuelve a quedar vacía.
- Un **inicio de producción** no tiene operación de origen: no hay entrega real que registrar.

### Mensajes al guardar

| Mensaje | Qué hacer |
|---------|-----------|
| «Indica la cantidad a mover de al menos una variante.» | Escriba una cantidad en al menos una variante. |
| «La cantidad debe ser mayor que cero, con hasta 2 decimales y hasta 9.999.999,99.» | Corrija la cantidad. |
| «Los traslados con decimales todavía no están habilitados: usa una cantidad entera.» | Use cantidades enteras. |
| «La cantidad supera el saldo disponible del origen (…).» | Baje la cantidad al saldo que aparece. |
| «El destino debe ser una operación de la ruta, distinta del origen.» | Elija otra operación de destino. |
| «El responsable no es un tercero activo de la compañía.» | Elija otro responsable. |
| «La Fecha de Entrega debe ser mayor a la Fecha del movimiento» | Escriba una fecha de entrega posterior a la del movimiento. |
| «El origen es la última operación de la ruta: no hay a dónde trasladar.» | Esa operación no tiene destino. Revise la orden. |
| «La operación de destino depende de otra que aún no ha producido lo suficiente.» | Traslade primero la operación anterior. |
| «Otra persona está modificando esta orden. Espera unos segundos y reintenta; no se guardó nada.» | Espere unos segundos y guarde otra vez. |
| «Ese intento ya se había enviado con otros datos. Vuelve a guardar: se usará una clave nueva.» | Vuelva a guardar. |
| «El registro, la edición y la anulación de traslados aún no está habilitado para esta compañía. No se guardó nada.» | Pida a su administrador que lo habilite. |

---

## Iniciar producción

Use **Iniciar producción** cuando la orden **todavía no ha empezado** a producirse. Aparece en el listado de órdenes y en la ficha de la orden, y el aviso es: «Esta orden aún no inició producción.».

1. Elija el **Responsable del inicio**.
2. Revise la **Fecha del movimiento**.
3. Revise la **Fecha Entrega** (obligatoria). Viene con la fecha sugerida si la hay.
4. Haga clic en **Iniciar producción**. Verá «Producción iniciada: … traslado(s) de inicio.».

El inicio crea el saldo de la **primera operación** de la ruta, con las cantidades de la orden. No hay salida: el movimiento aparece con el tipo **Inicio**.

Para iniciar necesita el permiso **Crear** en esta opción.

Si la orden ya tiene movimientos, verá: «La orden ya tiene movimientos: el inicio de producción ya se registró.».

![Diálogo de Iniciar producción con el responsable y la fecha de entrega](../recursos/img/traslados/05-iniciar.png)

---

## Editar un movimiento

- Solo puede editar movimientos **activos**, que **no vengan de un documento de inventario** y que **no sean pares heredados incompletos**.
- **Las operaciones no se editan.** Si la operación de origen o de destino es incorrecta, **anule** este movimiento y cree uno nuevo.
- Si otra persona cambió el movimiento mientras lo edita, verá: «Otra persona modificó este traslado mientras lo editabas y no se guardó nada.». Puede **Ver lo vigente** (se descartan sus cambios, tras confirmar) o **Conservar lo escrito** sin guardar.
- Si el movimiento no se puede editar, verá **El traslado no se puede editar**, con el motivo.

---

## Anular un movimiento

Anular deja el movimiento sin efecto. Su **salida y su entrada se anulan juntas** y el saldo vuelve a la operación de origen.

1. Haga clic en **Anular el traslado** en la fila o en la ficha.
2. Revise la confirmación: «Se anulan juntas la salida y la entrada, y el saldo vuelve al origen. Esta acción no se puede deshacer desde aquí.».
3. Escriba un **Motivo** si quiere (opcional, hasta 400 caracteres). Queda en el registro.
4. Haga clic en **Anular traslado**. Verá «Traslado … anulado.».

Casos especiales:

- **Inicio de producción**: al anularlo se retira el saldo de la primera operación.
- **Par heredado incompleto**: se anula la fila que sigue vigente.
- **Saldo ya consumido**: si la operación de destino ya trasladó parte de ese saldo hacia adelante, verá: «El destino ya trasladó parte de este saldo hacia adelante. Anula o ajusta primero los traslados posteriores.», con el movimiento posterior que lo consumió y cuánto falta por variante. Anule primero ese movimiento posterior.
- **Ya anulado**: verá «El traslado ya está anulado.».

Un movimiento anulado no se borra: queda en el listado con estado **Anulado**.

---

## Saldos disponibles

En la misma pantalla de **Movimientos de Producción**, la sección **Saldos disponibles** muestra **qué hay para trasladar** de una orden, por operación, responsable y variante. Esta vista **no muestra la última operación**.

1. Elija la **Orden de Producción**.
2. Haga clic en **Consultar saldos**.
3. Verá la tabla con **Secuencia**, **Operación**, **Responsable**, **Referencia**, **Atributo principal**, **Atributo secundario** y **Saldo**.

Si la orden no tiene saldos, verá: «La orden no tiene saldos para trasladar.». Si la orden no admite movimientos, verá el motivo:

- Cancelada: «La orden está cancelada: no admite traslados.».
- Inactiva: «La orden está inactiva: no admite traslados.».
- Congelada: «La orden está congelada: no admite traslados.».

Según la configuración de su compañía, los movimientos admiten cantidades enteras o hasta 2 decimales (vea [Configuración de producción](../configuracion/configuracion-produccion.md)).

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No encontramos el traslado. Puede que ya no exista.» | Vuelva al listado y búsquelo de nuevo. |
| «La fecha desde no puede ser posterior a la fecha hasta.» | Corrija el rango de fechas. |
| «No se pudo guardar el traslado» | Revise los mensajes en rojo, corrija y guarde otra vez. |
| «No pudimos consultar los saldos de la orden.» | Inténtelo de nuevo. |
| «No se pudo completar la operación. Inténtalo de nuevo.» | No se guardó nada. Inténtalo otra vez. |
| «No hay conexión con el servidor. Revisa tu red e inténtalo de nuevo.» | Revise su conexión y vuelva a intentar. |

---

## Cambios de otros usuarios (en vivo)

Si otra persona registra, anula o cambia un movimiento mientras usted mira el listado, la lista se actualiza sola. Si está editando un movimiento que cambió, vea la sección [Editar un movimiento](#editar-un-movimiento).

---

## Preguntas frecuentes

### ¿Por qué no veo el botón Nuevo traslado?

Su perfil no tiene el permiso de **Crear**. Pida a su administrador que lo revise.

### ¿Por qué no puedo editar un movimiento?

Puede ser un par inconsistente (solo se puede anular), un movimiento que viene de un documento de inventario, un movimiento anulado o un conflicto de edición. Lea el mensaje en la ficha.

### ¿Cómo corrijo una operación equivocada?

Las operaciones no se editan. **Anule** el movimiento y cree uno nuevo con la operación correcta.

### ¿Por qué aparece «Sin entrada» o «Inicio de producción»?

- **Sin entrada**: la salida no tiene entrada en la operación de destino.
- **Inicio de producción**: es la primera entrada de la orden, sin operación de origen.

### ¿Por qué el saldo no me deja trasladar?

Revise la columna **Saldo** en **Saldos disponibles** o en el formulario. Si el saldo es cero, o la orden está cancelada, inactiva o congelada, no se puede trasladar.

### ¿Por qué la fecha sugerida no aparece?

Revise que tenga la orden, la operación de destino, la fecha del movimiento y al menos una cantidad. Si falta la configuración de minutos productivos por día, el mensaje se lo indicará. Escriba la fecha a mano: el movimiento se puede guardar igual.

---

[Regresar a Producción](../readme.md)
