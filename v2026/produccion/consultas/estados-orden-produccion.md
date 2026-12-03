[Regresar a Producción](../readme.md)

---

# Estado de las Órdenes de Producción

![Pantalla de Estado de las Órdenes de Producción con los filtros y el mensaje inicial](../recursos/img/estados/01-consulta-inicial.png)

---

## Descripción

Este informe muestra **cuánto falta por producir en cada Orden de Producción (OP)**, por operación y responsable, **a una fecha de corte** que usted elige.

Le sirve para responder preguntas como:

- ¿Qué órdenes están atrasadas o a punto de vencer?
- ¿Cuánto saldo tiene cada operación o responsable?
- ¿Cuántos días lleva abierta una orden?

Desde el informe también puede **congelar** o **descongelar** una orden, **agregar una observación**, abrir su **trazabilidad** y **exportar** el resultado a Excel o PDF.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Consultas/Reportes**, haga clic en **Estado Órdenes de Producción**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** en esta opción | Ver el informe y consultarlo. Sin este permiso la pantalla no carga datos. |
| **Exportar** | Botón **Exportar a Excel**. |
| **Imprimir** | Botón **Exportar a PDF**. |
| **Consultar** en Órdenes de Producción | Botón **Ver detalles** de cada fila. |
| **Actualizar** en Órdenes de Producción | Botones **Congelar**, **Descongelar** y **Agregar observación**. |
| **Consultar** en Trazabilidad | Botón **Trazabilidad** de cada fila. |

Si falta un permiso, **el botón no aparece**. Si el permiso existe pero la acción no se puede hacer en esa orden, el botón aparece apagado y, al pasar el cursor, le dice el motivo.

Mensajes de permisos que puede ver:

- «Tu perfil no tiene permiso de Consultar sobre Órdenes de Producción.»
- «Tu perfil no tiene permiso de Actualizar sobre Órdenes de Producción.»
- «Tu perfil no tiene permiso de Consultar sobre Trazabilidad (274).»
- «Tu perfil no tiene permiso para exportar este informe.»

---

## Pantalla principal

### Filtros

Los filtros están en un panel que puede **ocultar** con **Ocultar filtros** y mostrar de nuevo con **Mostrar filtros**. Así gana espacio para la tabla.

Cambiar un filtro **no consulta**. Después de elegirlos, haga clic en **Consultar**.

| Filtro | Qué hace |
|--------|----------|
| **Fecha Corte** | Fecha en que se mide el saldo. Por defecto es hoy. No puede ser posterior a hoy. |
| **Orden de Producción** | Opcional. Si la deja vacía, trae todas las órdenes. Verá «Orden: todas» o «Orden: una seleccionada» en el resumen de filtros. |
| **Más filtros** | Despliega los filtros avanzados: **Estado de la OP al corte**, **Agrupar por**, **Responsable**, **Operación**, **Solo talleres externos** y **Ordenar por retraso**. |

Los filtros avanzados que tenga aplicados aparecen resumidos como «Filtros avanzados».

#### Agrupar por

- **Orden y operación** (vista por defecto): una fila por orden y operación, con el detalle completo.
- **Responsable (saldo por taller)**: una fila por responsable, con el saldo que tiene cada taller o persona.

#### Ocupado por responsable

*[Captura pendiente: columna Ocupado al agrupar por responsable (05-estados-utilizacion)]*

Cuando agrupa **por responsable** y su perfil puede consultar la [capacidad de terceros y planta](../capacidad-terceros.md), aparece la columna **Ocupado** justo después de **Responsable**:

- Muestra una barra con el porcentaje de uso de la capacidad, con su estado escrito: **Libre**, **Casi lleno** o **Lleno**. Los límites son los umbrales de su compañía (80 % y 100 % mientras no los cambie en [Umbrales](../capacidad-terceros.md#umbrales-de-las-alertas)).
- Debajo de la barra verá, por ejemplo, «7,4 días de carga · libre el 11/12/26»: cuántos días de trabajo tiene el responsable y cuándo queda libre.
- Si el responsable **no tiene capacidad** registrada, la celda dice **Sin capacidad**.
- Si es un área interna en **modo cola**, no verá porcentaje. Verá, por ejemplo, «101 lotes en cola · el más viejo 47 d».

Sobre la tabla aparece una línea de resumen con el conteo de todo el filtro, no solo de la página que ve. Por ejemplo: «Lleno: 1 · Casi lleno: 1 · Sin capacidad: 1».

Si el ocupado no está disponible en este momento, verá: «La utilización no está disponible ahora; el reporte se muestra completo.». El resto del informe sigue igual.

Sin el permiso de capacidad, la columna no aparece y el informe se ve como siempre. La agrupación **Orden y operación** no cambia.

El archivo de Excel no incluye la columna Ocupado.

### Primera consulta y consultas siguientes

- **La primera vez** la pantalla no consulta sola. Verá el mensaje «Define los filtros y pulsa Consultar». Mientras no consulte, exportar está deshabilitado.
- Después de consultar, verá **Actualizado a las HH:mm**: la hora de esa consulta. Los datos que ve son de esa hora.
- **Actualizar** pide los datos más recientes al servidor.
- Si al consultar no hay filas, verá «Sin resultados» y «No hay filas con estos filtros. Prueba con otra fecha de corte o quita filtros.».

### Resumen por operación

Encima de la tabla aparece el **Resumen por operación**: una tarjeta por operación, con su ícono y su color, la **cantidad** («Cant») y el número de **lotes** («Lotes»), que es el número de filas de esa operación.

Con el botón **Ampliar** de cada tarjeta ve el porcentaje que representa de la cantidad del informe. Pulse **Cerrar ampliación** para volver.

![Resumen por operación encima de la tabla, con sus tarjetas de color](../recursos/img/estados/02-resumen-operacion.png)

### Cómo leer la tabla

Con la agrupación por defecto (**Orden y operación**), la tabla muestra estas columnas, en este orden:

| Columna | Qué significa |
|---------|---------------|
| **Estado** | Semáforo de avance de la orden (ver abajo). |
| **Acciones** | Botones de la fila (ver «Acciones por fila»). |
| **OP** | Código de la orden, con su consecutivo. |
| **F. OP** | Fecha en que se creó la orden. |
| **F. E. Entrega** | Fecha de entrega comprometida de la orden. |
| **Días OP** | Días transcurridos desde la fecha de la orden hasta el corte. |
| **Responsable** | Taller o persona que tiene el saldo. |
| **F. Operación** | Fecha de inicio de la operación. |
| **F.E. Operación** | Fecha de entrega de la operación. |
| **Operación** | Nombre de la operación, con su ícono y su color. |
| **Cantidad** | Saldo pendiente de la operación. |
| **Observaciones** | Última observación registrada en la orden. |
| **Días de retraso** | Días de atraso respecto de la fecha de entrega. |
| **Tiempo pendiente** | Tiempo que falta en la operación (ver abajo). |
| **Marca** | Indica si el estado al corte es aproximado (ver abajo). |

Con la agrupación **Responsable (saldo por taller)**, la tabla muestra: **Responsable**, **Días OP**, **Días de retraso**, **Saldo**, **Tiempo pendiente** y **Marca**.

![Tabla de estados con el semáforo, las acciones y las columnas de tiempo](../recursos/img/estados/03-tabla.png)

#### Semáforo de avance

El semáforo compara los días transcurridos con los días totales del plazo de la orden (desde la fecha de la orden hasta la fecha de entrega).

| Color | Avance | Significado |
|-------|--------|-------------|
| Verde | Menos de 33 % | En plazo. |
| Amarillo | De 33 % a menos de 66 % | Atención. |
| Rojo | De 66 % a 100 % | Crítico: se acerca o llegó la fecha de entrega. |
| Negro | Más de 100 % | Vencida: ya pasó la fecha de entrega. |

- Junto al color ve el porcentaje, por ejemplo «Avance 32,5 %: en plazo», y cuántos días faltan («Faltan N días para la entrega») o cuántos días de atraso tiene («N días de atraso»).
- El porcentaje se muestra con un decimal y el color se decide con el valor exacto. Por eso un avance de 32,99 % se ve verde con «32,9 %», y nunca se muestra como 100,0 % un avance mayor que 100 %.
- Si la orden **no tiene fecha de entrega**, la celda dice **Sin plazo** y no tiene color, porque no se puede calcular el avance. Verá la explicación: «Sin plazo de entrega definido: no se calcula el avance.».

#### Tiempo pendiente y su unidad

La columna **Tiempo pendiente** muestra el tiempo que falta en la operación, en la **unidad de tiempo configurada** para esa operación: **días**, **horas** o **minutos**. El encabezado indica la unidad, por ejemplo «Tiempo pendiente (días)».

- Si todas las filas usan la misma unidad, el encabezado la muestra y las cifras no llevan sufijo.
- Si hay filas con unidades distintas, cada cifra lleva su unidad (por ejemplo, `12,5 d`, `3 h` o `180 min`) y el sistema **no suma** tiempos de unidades distintas.

La unidad se configura en [Configuración de producción](../configuracion/configuracion-produccion.md) y en cada [Operación](../maestros/operaciones.md).

#### Marca de estado aproximado

Cuando el estado de una orden al corte se infiere, la fila lleva la marca **Marca** (en Excel, la columna «Aproximado»). Un estado es aproximado cuando el historial de estados todavía no existe para esa fecha: el sistema lo deduce de fechas de modificación o de la carga inicial.

Si la consulta trae filas aproximadas, verá un aviso con la cantidad de filas aproximadas y de las filas sin fecha de creación.

Si el corte usa el estado actual de la orden, verá: «El corte usa el estado actual de la orden: el historial de estados todavía no está disponible. Con corte de hoy el resultado coincide con el sistema anterior…». Con fechas pasadas puede faltar alguna orden que en ese momento estaba vigente.

### Totales del filtro completo

En la esquina inferior derecha aparece el panel **Totales del filtro completo**, con el **Total Cantidad** y el número de **# Registros**. Los totales se calculan sobre **todo el filtro**, no solo sobre la página que ve.

- Pulse **Cerrar resúmenes** para ocultarlo. Queda el botón **Mostrar totales** para volver a abrirlo.

---

## Acciones por fila

| Botón | Permiso | Qué hace |
|-------|---------|----------|
| **Ver detalles** (ojo) | Consultar en Órdenes | Abre la ventana **Detalles de la Orden**: tipo de movimiento, consecutivo, documento de referencia, fechas, si está activa o cancelada, observaciones y el detalle por variante con sus cantidades. Solo lectura. |
| **Congelar** | Actualizar en Órdenes | Congela la orden. Pide confirmación: «¿Está seguro de Congelar este registro? No podrá modificarlo.». Responda **Sí** o **No**. Al terminar verá «Registro congelado correctamente.». |
| **Descongelar** | Actualizar en Órdenes | Aparece en las órdenes congeladas. Pide confirmación: «La orden volverá a estar activa y se podrá modificar y trasladar.». Verá «Registro descongelado correctamente.». |
| **Trazabilidad** (gráfico) | Consultar en Trazabilidad | Abre la [trazabilidad](trazabilidad-orden-produccion.md) de la orden **en otra pestaña**. |
| **Agregar observación** (comentario) | Actualizar en Órdenes | Abre el mismo diálogo de la orden para agregar una observación. Al guardar, el listado se actualiza sin perder sus filtros ni su página. Ver [Órdenes de Producción](../movimientos/ordenes-produccion.md). |

Esta pantalla no tiene la opción de editar la orden: para cambiar una orden, use [Órdenes de Producción](../movimientos/ordenes-produccion.md).

![Columna de acciones con los botones de una fila](../recursos/img/estados/04-acciones.png)

![Confirmación para congelar la orden](../recursos/img/estados/05-congelar.png)

---

## Exportar

Los botones de exportación usan **los mismos filtros** de la consulta que tiene en pantalla. Están apagados hasta que haga una consulta.

| Botón | Permiso | Resultado |
|-------|---------|-----------|
| **Exportar a Excel** | Exportar | Archivo de Excel con las filas del filtro. Los estados aproximados se marcan en la columna «Aproximado». |
| **Exportar a PDF** | Imprimir | Documento PDF. Al pie hay una nota con las filas de estado aproximado. |

### Exportaciones pesadas: «Calculando…»

Si el informe es muy grande, la exportación se hace en **segundo plano** y aparece la tarjeta **Calculando…** con una barra de progreso.

- Puede **seguir trabajando o cerrar la pantalla**. Le avisaremos en la campana de notificaciones cuando el archivo esté listo.
- El archivo se conserva **7 días** y solo usted puede descargarlo con **Descargar archivo**.
- Si ya tiene esa misma exportación en curso, verá «Ya tienes esta exportación en curso: no se creó otra.».
- Si la exportación no se puede completar, verá el motivo y no se genera ningún archivo. Reduzca el filtro (por ejemplo, con una orden o una fecha de corte) e inténtelo de nuevo.
- Si el resultado es demasiado grande para exportarlo directamente, la pantalla le indica el máximo: filtre más o use Excel.

![Tarjeta Calculando con su barra de progreso sobre la tabla](../recursos/img/estados/06-calculando.png)

---

## Pantalla completa

Pulse **Pantalla completa** para ver el informe en toda la pantalla. Atajo: tecla **F**. Para volver a la vista normal, tecla **Esc**.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «La orden ya no existe o no pertenece a esta compañía.» | Actualice la consulta. La orden fue eliminada o no es de su compañía. |
| «No hay conexión con el servidor. Revisa tu red e inténtalo de nuevo.» | Revise su conexión y vuelva a intentar. |
| «No se pudo completar la operación. Inténtalo de nuevo.» | No se guardó nada. Inténtelo otra vez. |
| «No se pudo consultar el informe» | Sus filtros se conservan. Inténtelo de nuevo. |
| «La fecha de corte no puede ser posterior a hoy.» | Elija hoy o una fecha anterior. |

---

## Cambios de otros usuarios (en vivo)

Si la consulta es la de hoy y hay conexión en tiempo real, la tabla se actualiza sola cuando otra persona cambia órdenes o traslados. Si no hay conexión, sigue viendo la última consulta, con su hora. Use **Actualizar** para pedir los datos más recientes.

---

## Preguntas frecuentes

### ¿Por qué no veo un botón (Congelar, Excel o PDF)?

Su perfil no tiene el permiso de esa acción. Si el permiso existe pero la acción no se puede hacer en esa orden, el botón aparece apagado y, al pasar el cursor, le dice por qué. Pida a su administrador que revise sus permisos.

### ¿Por qué un porcentaje se ve distinto del color?

El color se decide con el valor exacto del avance, y el porcentaje se muestra con un decimal sin redondear hacia arriba. Por ejemplo, un avance de 32,99 % se muestra como `32,9 %` y es verde; un avance de 65,99 % se muestra como `65,9 %` y es amarillo.

### ¿Por qué aparece «Actualizado a las HH:mm»?

Es la hora de la última consulta. Los datos que ve son de esa hora, no de este momento, hasta que pulse **Actualizar** o cambie algo en las órdenes.

### ¿Por qué pone «Sin plazo»?

La orden no tiene fecha de entrega, así que no se puede calcular el avance ni el semáforo. Revise la orden desde **Ver detalles** o en [Órdenes de Producción](../movimientos/ordenes-produccion.md).

### ¿Por qué no sumo los tiempos de la columna Tiempo pendiente?

Porque hay filas con unidades distintas (días, horas o minutos). El sistema no suma unidades distintas. Filtre por una operación o por una orden para ver un solo tipo de unidad.

### ¿Por qué no aparece una orden que sé que existe?

Revise la **Fecha Corte**: el informe mide el saldo a esa fecha. Revise también **Estado de la OP al corte** en **Más filtros**.

---

[Regresar a Producción](../readme.md)
