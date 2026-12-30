[Regresar a Producción](../readme.md)

---

# Órdenes de Producción

![Listado de órdenes de producción con su buscador y las acciones de cada fila](../recursos/img/ordenes/01-listado.png)

---

## Descripción

Una **Orden de Producción (OP)** lanza la producción de una o varias referencias semielaboradas: qué se produce, cuánto de cada variante, en qué fechas y con qué observaciones.

Desde esta opción puede:

- Ver el listado de órdenes, buscarlas y ver su estado.
- Crear una orden nueva eligiendo las referencias y las cantidades de cada variante.
- Editar una orden, congelarla o descongelarla.
- Agregar observaciones a la orden.
- Iniciar la producción de una orden que todavía no ha empezado.
- Eliminar una orden que no tenga producción.

Para seguir una orden (sus movimientos, sus operaciones y su historial), use la [Trazabilidad de la orden](../consultas/trazabilidad-orden-produccion.md). Para registrar la producción entre operaciones, use [Movimientos de Producción](traslados-produccion.md).

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Movimientos**, haga clic en **Órdenes de Producción**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el listado, la ficha de cada orden y sus observaciones. |
| **Crear** | Crear órdenes nuevas. |
| **Actualizar** | Editar la orden, congelar, descongelar, agregar observaciones y usar las acciones de la trazabilidad. |
| **Eliminar** | Eliminar una orden. |

Para **iniciar la producción** necesita el permiso **Crear** de [Movimientos de Producción](traslados-produccion.md), además de **Consultar** en esta opción.

Si falta un permiso, **el botón no aparece**. Si el botón aparece pero está apagado, al pasar el cursor sobre él verá el motivo.

Crear y editar órdenes solo funciona si su compañía tiene habilitada esta función. Si no lo está, el formulario muestra: «La creación y edición de órdenes de producción aún no está habilitada para esta compañía.». En ese caso no se guarda nada.

---

## Pantalla principal (listado)

### Qué ve cada perfil

- **Con permiso para consultar:** ve el buscador, el listado y las acciones de cada fila según sus permisos.
- **Sin permiso para consultar:** la pantalla indica que su perfil no tiene permiso para ver las órdenes. No se carga ningún dato.
- **Sin permiso para crear:** no aparece el botón **Crear orden de producción**.

### Buscar

Escriba en el buscador para encontrar una orden por **código-consecutivo**, **consecutivo**, **documento de referencia** o **fecha** (dd/mm/aaaa). Escriba al menos 2 caracteres.

Si ninguna orden coincide, verá: «Ninguna orden coincide con la búsqueda.».

### Cómo leer el listado

| Columna | Qué significa |
|---------|---------------|
| **Tipo de Movimiento** | Tipo de documento de la orden. |
| **Consecutivo** | Número de la orden dentro de su tipo. |
| **Fecha Orden** | Fecha en que se creó la orden. |
| **Fecha Entrega** | Fecha de entrega comprometida. |
| **Doc. Referencia** | Documento de referencia que escribió al crear la orden. |
| **Cantidad** | Cantidad total de la orden. |
| **Estado** | **Activa**, **Congelada** o **Cancelada**. Si no hay estado, verá «Sin estado». |
| **Con movimientos** | Indica si la orden ya tiene producción registrada. Con movimientos la orden no se puede editar. |
| **Última observación** | La observación más reciente de la orden. |
| **Acciones** | Botones de la fila (ver abajo). |

Si no hay órdenes, verá: «No hay órdenes de producción.». Si otra persona cambia una orden mientras usted mira el listado, verá el aviso «La lista se actualizó porque otro usuario cambió una orden.».

![Listado con varias órdenes y su columna de estado](../recursos/img/ordenes/02-listado-estados.png)

### Acciones por fila

| Botón | Permiso | Qué hace |
|-------|---------|----------|
| **Ver la ficha** | Consultar | Abre la ficha de la orden: cabecera, detalle por referencia y observaciones. |
| **Editar** | Actualizar | Abre el formulario de la orden. Aparece solo si la orden se puede editar. |
| **Agregar observación** | Actualizar | Abre el diálogo para agregar una observación. |
| **Iniciar producción** | Crear | Aparece solo si la orden aún no ha empezado a producirse. Ver «Iniciar producción». |
| **Congelar** / **Descongelar** | Actualizar | Congela o descongela la orden. Pide confirmación. |
| **Eliminar** | Eliminar | Elimina la orden y su detalle. Pide confirmación. |
| **Trazabilidad** | Consultar en Trazabilidad | Abre la [trazabilidad](../consultas/trazabilidad-orden-produccion.md) de la orden. |

---

## Ficha de la orden

La ficha muestra la **cabecera** de la orden (tipo, consecutivo, documento de referencia, fecha de la orden, fecha de entrega, estado y si tiene movimientos), el **detalle por referencia** y las **observaciones**.

- En el **detalle por referencia** ve cada referencia con sus variantes, sus cantidades y un total. Puede expandir o colapsar cada referencia.
- Las **observaciones** se muestran por páginas. Use los botones de página y el selector **Por página** para moverse por ellas. Cada observación muestra su fecha y hora en la hora de Colombia, y su usuario y su relevancia.

Desde la ficha puede usar los mismos botones de acción de la fila: **Iniciar producción**, **Congelar** o **Descongelar**, **Editar**, **Eliminar** y **Agregar observación**. Si la orden está congelada, verá: «La orden está congelada: no se ofrece a traslados.». Si tiene movimientos, verá: «La orden tiene movimientos: no se edita ni se elimina.».

Use **Regresar al listado** para volver.

---

## Crear una orden

1. Haga clic en **Crear orden de producción**.
2. Elija el **Tipo de Movimiento**. Solo aparecen los tipos que su perfil puede usar. Si el tipo está ligado a otros movimientos, verá: «Este tipo de movimiento genera movimientos ligados y todavía no se puede usar para crear órdenes. Elige otro tipo.».
3. Escriba la **Fecha Orden** (la fecha de creación). Es obligatoria.
4. Escriba el **Consecutivo**, si el tipo lo permite. Si no, el número definitivo se asigna al guardar. Si el número ya existe, no se guarda nada y la orden existente no se modifica.
5. Escriba la **Fecha de Entrega**. Es **obligatoria** y la escribe a mano. Puede pedir una **fecha sugerida** (ver [Fecha de entrega sugerida](#fecha-de-entrega-sugerida)). No puede ser anterior a la fecha de la orden.
6. Opcional: escriba el **Doc. Referencia** (hasta 100 caracteres) y las **Observaciones** (hasta 400 caracteres).
7. En **Referencia**, busque y elija un producto. El selector muestra **solo las referencias semielaboradas**, que es lo que se produce con una orden.
8. Escriba la cantidad de cada variante que quiere producir. Las celdas vacías o en cero no se incluyen.
9. Agregue más referencias con **Nueva referencia** si la orden las necesita.
10. Revise el **Resumen de la orden**, con las referencias, las variantes con cantidad y la cantidad total.
11. Haga clic en **Guardar**.

### Matriz de variantes y detalle por referencia

Cada referencia tiene su propio bloque, con:

- Su **código y nombre**, y cuántas variantes tienen cantidad.
- Una **matriz** con las variantes y la columna de cantidad. Escriba la cantidad de cada variante. Admite hasta 2 decimales, si la compañía tiene habilitados los decimales; si no, solo cantidades enteras.
- Un **estado** del bloque: **Con cantidades**, **Sin cantidades**, **Con errores** o **Sin ruta** (la referencia no tiene operaciones de ruta).

Puede **buscar referencia** por código o nombre, y **expandir** o **colapsar** cada bloque, o usar **Expandir todo** y **Colapsar todo**.

La cantidad debe ser mayor que cero y no puede superar 9,999,999.99. No se redondea ni se trunca en silencio.

![Formulario de orden con dos referencias y sus matrices de variantes](../recursos/img/ordenes/03-formulario.png)

### Mensajes al guardar

| Mensaje | Qué hacer |
|---------|-----------|
| «La orden necesita al menos una línea con cantidad mayor que cero.» | Escriba la cantidad de al menos una variante. |
| «La cantidad debe ser mayor que cero, con máximo 2 decimales y hasta 9,999,999.99. No se redondea ni se trunca.» | Corrija la cantidad. |
| «Las cantidades con decimales no están habilitadas para esta compañía…» | Use cantidades enteras. |
| «La fecha estimada de entrega no puede ser anterior a la fecha de la orden.» | Escriba una fecha de entrega igual o posterior a la fecha de la orden. |
| «Ya existe una orden con ese tipo y consecutivo. No se modificó ninguna orden.» | Cambie el consecutivo. La orden existente no se modifica. |
| «Una referencia, variante o tipo de movimiento no existe o no pertenece a esta compañía. No se guardó nada.» | Vuelva a elegir la referencia, la variante o el tipo. |
| «El documento de referencia admite hasta 100 caracteres y las observaciones hasta 400. No se recorta nada en silencio.» | Acorte el texto. |
| «El consecutivo debe ser un número entero mayor que cero.» | Escriba un número entero positivo. |
| «No se pudo guardar la orden» | Revise los mensajes en rojo, corrija los campos y guarde otra vez. |

---

## Fecha de entrega sugerida

La **fecha de entrega es obligatoria** y la escribe usted. El sistema **no la cambia** por usted: la sugerencia es solo una ayuda.

1. Haga clic en **Calcular fecha sugerida**. Necesita la fecha de la orden y al menos una línea con cantidad.
2. Aparece la **fecha sugerida** y cuántos días hábiles tomaría.
3. Si le sirve, haga clic en **Usar**: la fecha sugerida pasa al campo de fecha de entrega. Puede cambiarla después.
4. Si no le sirve, escriba su propia fecha.

### Cómo se calcula

- Se calcula **por referencia**. Cada operación de la ruta aporta su **tiempo estándar**. Si la unidad del tiempo es **días**, el plazo se toma tal cual, en días. Si es **horas** o **minutos**, el tiempo se multiplica por la cantidad y se convierte en días con los **minutos productivos por día** de su compañía (con redondeo hacia arriba).
- La orden toma los días de la referencia que más tarde.
- La fecha sugerida es la **fecha de la orden más esos días hábiles**. Los días hábiles y los días no laborables son los de la **configuración de producción** de su compañía (ver [Configuración de producción](../configuracion/configuracion-produccion.md)).
- Pulse **Cómo se calculó** para ver el detalle por referencia y por operación.

Si el cálculo trae advertencias, las verá en **Cómo se calculó**:

| Advertencia | Qué significa |
|-------------|---------------|
| «Una operación no tiene tiempo estándar y no suma días.» | Esa operación no aporta días al cálculo. |
| «Una operación tiene tiempo en cero y no suma días.» | Esa operación no aporta días al cálculo. |
| «Una operación tiene un tiempo atípico (más de 960): revísalo.» | Revise el tiempo estándar de la operación. |
| «Una referencia no tiene ruta de operaciones y no suma días.» | Configure la ruta de la referencia. |

Si no se puede calcular, verá uno de estos mensajes. En todos los casos puede escribir la fecha a mano y guardar:

| Mensaje | Qué hacer |
|---------|-----------|
| «Falta configurar los minutos productivos por día de la compañía. Puedes escribir la fecha de entrega a mano.» | Pida al administrador que revise la [configuración de producción](../configuracion/configuracion-produccion.md). |
| «Ninguna operación de las referencias tiene tiempo estándar.» | Escriba la fecha a mano. |
| «No se pudo calcular la fecha sugerida. Puedes escribir la fecha de entrega a mano y guardar igual.» | Escriba la fecha y guarde. |

---

## Planeación de la orden

Antes de lanzar una orden puede **planearla**: escribir una fecha de arranque futura y revisar si la planta tiene lugar y si alcanzan los materiales. Una orden **planeada** no usa la planta ni los materiales todavía; **empieza a caminar cuando se lanza** (con **Iniciar producción**).

En el formulario de la orden aparecen dos pestañas:

- **Detalle**: el formulario de siempre, sin cambios.
- **Planeación**: la revisión. Aparece solo con permiso de **Consultar** en Órdenes de Producción y en Capacidad de terceros y planta; el acordeón de **Materiales** requiere, además, Consultar en Disponibilidad de Inventarios.

En la pestaña **Planeación** encuentra:

- **¿Cuándo piensas arrancarla?**: es la **Fecha Orden** del Detalle y se guarda con la orden. Tiene los atajos **Hoy** y **Próximo lunes**.
- **El veredicto**: una frase que resume si se puede producir a tiempo.
- **Cuándo conviene lanzarla**: la fecha más temprana desde la que la orden tiene todo disponible.
- Tres acordeones: **Planta** (ocupación de cada operación), **Materiales** (qué alcanza, qué llega por compra a tiempo y qué falta) y **Entrega** (la fecha de entrega sugerida con la planta).

La revisión es una ayuda: **nunca impide guardar la orden**.

Para leer cada parte, sus estados, los límites de la primera versión y las preguntas frecuentes, vea [Planeación de la orden](planeacion-orden.md).

---

## Ver y editar una orden

Puede **editar** una orden si se cumplen **las tres condiciones**:

- Tiene permiso de **Actualizar**.
- La orden **no está congelada**.
- La orden **no tiene movimientos de producción**, ni activos ni anulados.

Si no se cumple alguna, el botón **Editar** no aparece o aparece apagado. Si la orden está congelada, verá: «La orden está congelada: descongélala para editarla o eliminarla.». Si tiene movimientos, verá: «La orden ya tiene movimientos de producción (activos o anulados) y no se puede editar.».

Al editar, el **tipo de movimiento no cambia** y el consecutivo ya asignado tampoco.

### Conflicto de edición: «otra persona modificó esta orden»

Si otra persona guarda cambios en la misma orden mientras usted la edita, al guardar verá: «Otra persona modificó esta orden mientras la editabas y no se guardó nada.». Tiene dos opciones:

- **Ver lo vigente**: el formulario se recarga con la versión que quedó guardada. Se descartan sus cambios (le pedirá confirmar).
- **Conservar lo escrito**: cancela la recarga y sigue con lo que escribió, sin guardar. Puede copiarlo antes de decidir.

Ningún cambio se guarda hasta que haga clic en **Guardar** y no haya conflicto.

---

## Congelar y descongelar

- **Congelar** deja la orden sin posibilidad de cambios. Pregunta: «¿Está seguro de Congelar este registro? No podrá modificarlo.». Responda **Sí** para congelar o **No** para cancelar. Al terminar verá «Registro congelado correctamente.».
- **Descongelar** vuelve a dejar la orden activa. Verá «Registro descongelado correctamente.». Después podrá modificarla y registrar movimientos de producción.

Con la orden congelada puede seguir **agregando observaciones**.

---

## Agregar observación

1. Haga clic en **Agregar observación** en la fila o en la ficha.
2. Escriba el texto (entre 1 y 4.000 caracteres) y elija la **relevancia**: **Crítica**, **Alta**, **Normal** (la que viene por defecto), **Baja** o **Informativa**.
3. Haga clic en **Agregar**. Verá «Observación agregada.».

Las observaciones **solo se agregan**: no se editan ni se borran. Cada observación queda con su fecha y su hora en la hora de Colombia.

![Diálogo para agregar una observación a la orden](../recursos/img/ordenes/04-observacion.png)

---

## Iniciar producción

Use **Iniciar producción** cuando la orden **todavía no ha empezado** a producirse. Aparece en el listado y en la ficha solo para las órdenes que aún no han iniciado.

1. Haga clic en **Iniciar producción**.
2. En el diálogo, elija el **Responsable del inicio** y revise la **Fecha del movimiento**.
3. Revise la **Fecha Entrega** del inicio. Es obligatoria y viene con la **fecha sugerida** si la hay; puede cambiarla.
4. Haga clic en **Iniciar producción** del diálogo. Verá «Producción iniciada en la orden …».

El inicio crea el saldo de la **primera operación** de la ruta, con las cantidades de la orden. Después, ese saldo se traslada con [Movimientos de Producción](traslados-produccion.md).

Si la referencia de la orden no tiene ruta de operaciones, verá: «La referencia de la orden no tiene ruta de operaciones: no se puede iniciar la producción.». Configure la ruta de la referencia y vuelva a intentar.

![Diálogo de Iniciar producción con la fecha de entrega sugerida](../recursos/img/ordenes/05-iniciar-produccion.png)

---

## Eliminar una orden

Eliminar borra la orden y su detalle. Las observaciones **se conservan**. Pide confirmación: «Se borrarán la orden y su detalle; sus observaciones se conservan. Esta acción no se puede deshacer.». Responda **Sí, eliminar** para confirmar. Verá «Orden eliminada correctamente.».

No se puede eliminar si la orden:

- Tiene **producción o insumos descargados**: verá «No se puede eliminar: la orden tiene producción o insumos descargados. No se borró nada.».
- Está **congelada**: primero descongélela.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No encontramos la orden. Puede que ya no exista.» | La orden fue eliminada o no pertenece a su compañía. Vuelva al listado. |
| «La orden ya no existe o no pertenece a esta compañía.» | Vuelva al listado y busque la orden de nuevo. |
| «No se pudo completar la operación. Inténtalo de nuevo.» | No se guardó nada. Inténtelo otra vez. |
| «Ocurrió un error inesperado. No se guardó nada; inténtalo de nuevo. Código de seguimiento: …» | Anote el código de seguimiento que aparece y avise al administrador. |
| «Tu perfil no tiene permiso para esta acción.» | Pida a su administrador que revise sus permisos. |
| «No hay conexión con el servidor. Revisa tu red e inténtalo de nuevo.» | Revise su conexión y vuelva a intentar. |

---

## Cambios de otros usuarios (en vivo)

Si otra persona crea, cambia o congela una orden mientras usted mira el listado, la lista se actualiza sola y verá el aviso «La lista se actualizó porque otro usuario cambió una orden.». Si está editando esa orden, use la sección «Conflicto de edición».

---

## Preguntas frecuentes

### ¿Por qué no veo el botón Crear orden de producción?

Su perfil no tiene el permiso de **Crear**. Pida a su administrador que lo revise.

### ¿Por qué no puedo editar una orden que sí es mía?

Revise tres cosas: que tenga **Actualizar**, que la orden **no esté congelada** y que **no tenga movimientos de producción**. Si tiene movimientos, la orden ya no se puede editar.

### ¿Por qué el consecutivo ya existe?

Cada tipo de orden tiene sus consecutivos. Si escribe uno ya usado, el sistema no guarda nada y no cambia la orden existente. Escriba otro consecutivo. Si el tipo no permite escribir el consecutivo, el número se asigna solo al guardar.

### ¿Puedo cambiar la fecha de entrega después?

Sí, mientras la orden se pueda editar. La fecha sugerida es solo una ayuda: lo que se guarda es lo que usted escribió.

### ¿Por qué no aparece la fecha sugerida?

Revise el mensaje que aparece junto al botón. Casi siempre falta la configuración de minutos productivos por día, o las operaciones no tienen tiempo estándar. Escriba la fecha a mano: la orden se puede guardar igual.

### ¿Por qué no veo la pestaña Planeación?

Necesita el permiso de **Consultar** en Órdenes de Producción y en Capacidad de terceros y planta. Si además falta **Disponibilidad de Inventarios**, verá la planta pero no el acordeón de Materiales. Vea [Planeación de la orden](planeacion-orden.md#preguntas-frecuentes).

### ¿Por qué no aparece el botón Iniciar producción?

Aparece solo en órdenes que aún no han iniciado producción, si su perfil tiene **Crear** en Movimientos de Producción. Si la orden ya inició, use [Movimientos de Producción](traslados-produccion.md).

---

[Regresar a Producción](../readme.md)
