[Regresar a Producción](../readme.md)

---

# Resumen de estados de las Órdenes de Producción

![Pantalla de Resumen de estados con los filtros y el mensaje inicial](../recursos/img/resumen/01-inicial.png)

---

## Descripción

Este informe resume **cuánto falta por producir de las Órdenes de Producción de un tipo de movimiento**, con una fila por orden y operación. Cada fila muestra su saldo **a una fecha de corte** que usted elige.

Le sirve para responder preguntas como:

- ¿Cuánto saldo tiene cada tipo de orden a la fecha de hoy?
- ¿Qué órdenes están activas, congeladas o canceladas?
- ¿Qué cantidad falta en cada operación?

Si busca el avance con semáforo de colores, use el informe [Estado de las Órdenes de Producción](estados-orden-produccion.md).

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Consultas/Reportes**, haga clic en **Resumen de estados**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el informe y consultarlo. Sin este permiso la pantalla le indica que su perfil no puede verla, y no se hace ninguna consulta. |
| **Exportar** | Botón **Exportar a Excel**. |
| **Imprimir** | Botón **Exportar a PDF**. |

Si falta un permiso, el botón de exportación no aparece.

---

## Pantalla principal

### Qué ve cada perfil

- **Con permiso para consultar:** ve los filtros, el botón **Consultar** y, después de consultar, la tabla con sus totales.
- **Sin permiso para consultar:** la pantalla indica que su perfil no tiene permiso para ver este informe. No se hace ninguna consulta.

### Filtros

Cambiar un filtro **no consulta**. Después de elegirlos, haga clic en **Consultar**.

| Filtro | Qué hace |
|--------|----------|
| **Tipo de Movimiento** | **Obligatorio.** Elija el tipo de orden que quiere resumir. Sin tipo no hay consulta. |
| **Fecha Corte** | Fecha en que se mide el saldo. Por defecto es hoy. No puede ser posterior a hoy. |
| **Orden de Producción** | Opcional. Si la deja vacía, trae todas las órdenes del tipo elegido. |
| **Estado de la OP** | Casillas **Activa**, **Cancelada** y **Congelada**. Marque las que le interesen. |
| **Incluye la última operación** | Incluye en la consulta la última operación de la ruta, como lo hacía el resumen del sistema anterior. |

#### Cómo se combinan las casillas de estado

El resultado muestra **un solo estado** y lo indica la línea **Estado resultante**. Si marca varias casillas, prevalece en este orden: **Cancelada**, luego **Inactiva**, **Congelada** y **Activa**.

Por ejemplo, si marca **Activa** y **Congelada**, el estado resultante es **Congelada**. Revise siempre la línea **Estado resultante** antes de consultar.

### Cómo leer la tabla

La tabla tiene estas columnas:

| Columna | Qué significa |
|---------|---------------|
| **Movimiento** | Tipo de movimiento de la orden. |
| **OP** | Código de la orden, con su consecutivo. |
| **Referencia** | Referencia que se produce. |
| **Responsable** | Quién tiene el saldo en la operación. |
| **Fecha inicial** y **Fecha mayor** | Fechas del saldo de la línea. |
| **Cantidad** | Cantidad de la orden. |
| **Días** | Días de la línea. |
| **Operación** | Nombre de la operación, con su ícono y su color. |
| **Tiempo** | Tiempo pendiente en la unidad de la operación (ver abajo). |
| **Saldo** | Cantidad pendiente en la operación a la fecha de corte. |

![Tabla de resumen con el resumen por operación encima](../recursos/img/resumen/02-tabla.png)

#### Tiempo con su unidad y «Mixta»

La columna **Tiempo** muestra el tiempo en la **unidad configurada** de la operación (**días**, **horas** o **minutos**). El encabezado indica la unidad, por ejemplo «Tiempo (días)».

- Si todas las filas usan la misma unidad, el encabezado la muestra y las cifras no llevan sufijo.
- Si una referencia usa **unidades distintas** en sus operaciones, la celda dice **Mixta**. Al pasar el cursor verá: «Las operaciones de esta referencia usan unidades distintas». El sistema **no suma** unidades distintas, por eso esa celda no tiene cifra.

La unidad se configura en [Configuración de producción](../configuracion/configuracion-produccion.md) y en cada [Operación](../maestros/operaciones.md).

### Totales del filtro completo

En la esquina inferior derecha aparece el panel **Totales del filtro completo**, con el **Total Cantidad** y el número de **# Registros**. Los totales se calculan sobre **todo el filtro**, no solo sobre la página que ve.

- Pulse **Cerrar resúmenes** para ocultarlo. Queda el botón **Mostrar totales** para volver a abrirlo.

### Aviso de corte

Si el corte usa el estado actual de la orden, verá: «El corte usa el estado actual de la orden: el historial de estados todavía no está disponible. Con corte de hoy el resultado coincide con el sistema anterior…». Con fechas pasadas puede faltar alguna orden que en ese momento estaba vigente.

---

## Exportar

Los botones de exportación usan **los mismos filtros** de la consulta. Están apagados hasta que haga una consulta.

| Botón | Permiso | Resultado |
|-------|---------|-----------|
| **Exportar a Excel** | Exportar | Archivo de Excel con las filas del filtro. |
| **Exportar a PDF** | Imprimir | Documento PDF con el mismo contenido. |

Si el informe es muy grande, la exportación se hace en **segundo plano** y aparece la tarjeta **Calculando…**. Puede seguir trabajando o cerrar la pantalla: le avisaremos en la campana de notificaciones cuando el archivo esté listo. El archivo se conserva **7 días** y solo usted puede descargarlo.

![Tarjeta Calculando con su barra de progreso](../recursos/img/resumen/03-calculando.png)

---

## Pantalla completa

Pulse **Pantalla completa** para ver el informe en toda la pantalla. Atajo: tecla **F**. Para volver a la vista normal, tecla **Esc**.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «Debe Seleccionar un Tipo de Movimiento» | Elija el tipo de movimiento. Es obligatorio. |
| «La fecha de corte no puede ser posterior a hoy.» | Elija hoy o una fecha anterior. |
| «No se pudo consultar el informe» | Sus filtros se conservan. Inténtelo de nuevo. |
| «Sin resultados» | Pruebe con otra fecha de corte o quite filtros. |
| «Tu perfil no tiene permiso para exportar este informe.» | Pida a su administrador que revise sus permisos. |

---

## Preguntas frecuentes

### ¿Por qué no veo un botón (Excel o PDF)?

Su perfil no tiene el permiso de exportar o imprimir. Pida a su administrador que lo revise.

### ¿Por qué aparece «Actualizado a las HH:mm»?

Es la hora de la última consulta. Los datos son de esa hora hasta que pulse **Actualizar**.

### ¿Por qué el resultado no coincide con el informe de Estado de las Órdenes de Producción?

Son dos informes distintos. El **Resumen** agrupa por tipo de movimiento y usa las casillas de estado; el **Estado** muestra el avance con semáforo, con su propio filtro. Compare siempre con la misma fecha de corte y los mismos filtros.

### ¿Qué hago si aparece el aviso de que el corte usa el estado actual?

Es normal con fechas pasadas mientras no exista el historial de estados. Con corte de hoy, el resultado es el de siempre. Para fechas pasadas, tenga en cuenta que puede faltar alguna orden que en esa fecha estaba vigente.

---

[Regresar a Producción](../readme.md)
