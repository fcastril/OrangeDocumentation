[Regresar a Producción](../readme.md)

---

# Gantt de producción

![Gantt con la tabla de responsables al corte y el botón Ver gantt](../recursos/img/gantt/01-responsables.png)

---

## Descripción

El **Gantt** muestra **quién tiene asignadas las Órdenes de Producción (OP) y en qué operación**, con las fechas de inicio y de entrega, **a una fecha de corte** que usted elige.

Le sirve para responder preguntas como:

- ¿Qué tiene asignado cada responsable o taller?
- ¿Qué entregas están vencidas o están próximas?
- ¿En qué fechas trabaja cada persona o taller sobre cada orden?

El Gantt no reemplaza al [Estado de las Órdenes de Producción](estados-orden-produccion.md): el estado muestra el saldo por fila, y el Gantt muestra la **carga en el tiempo** de cada responsable.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Consultas/Reportes**, haga clic en **Gantt**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el Gantt y consultarlo. Sin este permiso la pantalla no carga datos. |

El Gantt **no tiene exportación**: el legado tampoco exportaba. Para un resumen en Excel o PDF, use [Estado de las Órdenes de Producción](estados-orden-produccion.md).

---

## Filtros

Los filtros están en un panel que puede **ocultar** con **Ocultar filtros** y mostrar de nuevo con **Mostrar filtros**.

| Filtro | Qué hace |
|--------|----------|
| **Fecha de corte** | Fecha en que se mide la asignación. Por defecto es hoy. El Gantt muestra las OP según su estado a esa fecha. |
| **Operación** | Muestra solo las asignaciones de esa operación. |
| **Responsable** | Muestra solo las asignaciones de ese responsable. |

Cambiar un filtro **no consulta**: después de elegirlos, haga clic en **Consultar**. En el resumen de filtros verá **Operación: todas** u **Operación: una seleccionada**, y **Responsable: todos** o **Responsable: uno seleccionado**.

Debajo de la consulta aparece el estado de la consulta: **Corte al …: N responsables**. Si hay órdenes con estado aproximado al corte, verá también: «N OP con estado aproximado al corte.».

---

## Totales y tarjetas por operación

En la parte superior verá dos totales del filtro completo:

- **Total OPs**: número de órdenes asignadas.
- **Total cantidad**: cantidad total de esas órdenes.

Encima de la tabla aparecen **tarjetas por operación**, con el número de OP y la cantidad de cada operación. El botón de **zoom** de cada tarjeta la amplía para verla mejor.

---

## Tabla de responsables

Cada fila es un **responsable** (taller o persona) con asignaciones al corte. Las columnas son:

| Columna | Qué significa |
|---------|---------------|
| **Responsable** | Nombre del responsable. Si la asignación no tiene responsable, verá **Sin responsable**. |
| **OPs** | Número de órdenes asignadas a ese responsable. |
| **Total cantidad** | Cantidad total asignada. |
| **Fecha inicial asignada** | La primera fecha de inicio de sus asignaciones. |
| **Fecha máxima de entrega** | La entrega más lejana de sus asignaciones. |
| **Operación principal** | La operación en la que tiene más filas de saldo; si hay empate, la de mayor cantidad. |
| **Entrega (peor caso)** | El semáforo de la entrega más urgente de ese responsable (ver abajo). |
| **Acciones** | El botón **Ver gantt**. |

Las filas están ordenadas por nombre del responsable.

### Semáforo de entrega

El semáforo compara los días que faltan para la entrega con la fecha de corte. Cada responsable muestra el **peor caso** de todas sus OP.

| Semáforo | Días para la entrega | Significado |
|----------|----------------------|-------------|
| **Entrega vencida** | Menos de 0 días | La fecha de entrega ya pasó. |
| **Entrega próxima** | De 0 a 3 días | Falta poco para la entrega. |
| **A tiempo** | Más de 3 días | Va en plazo. |

El semáforo no depende solo del color: la entrega vencida tiene borde sólido y la próxima, borde discontinuo, y ambas llevan su ícono y su texto.

---

## Ver gantt y la línea de tiempo

Haga clic en **Ver gantt** de un responsable para abrir su **línea de tiempo**. Se titula «Gantt de» seguido del nombre del responsable. Para cerrarla, haga clic en **Ocultar gantt**.

![Línea de tiempo de un responsable con sus barras por operación y la línea del corte](../recursos/img/gantt/02-linea-tiempo.png)

Cómo leer la línea de tiempo:

- **Una barra es una OP en una operación.** Si una OP pasó por dos operaciones, verá dos barras.
- El **inicio** de la barra es la fecha de movimiento más reciente de esa asignación.
- La barra lleva el **ícono y el color** de la operación, igual que en el resto de la pantalla.
- La **línea vertical** marca la **fecha de corte**. Pase el cursor o use el teclado sobre una barra para ver su detalle: OP, operación, cantidad, inicio, fin, entrega y semáforo.
- El **borde sólido** indica entrega vencida y el **borde discontinuo**, entrega próxima.
- Use **Escala** para cambiar la vista entre **Semanas** y **Meses**.
- Use **Ver como tabla** para ver las mismas asignaciones en tabla, con las columnas OP, Referencia, Operación, Inicio, Fin, Entrega, Cantidad y Semáforo. Para volver al gráfico, use **Ver como gráfico**.

![Línea de tiempo en escala de meses](../recursos/img/gantt/03-zoom-meses.png)

Para moverse por la línea de tiempo use las **flechas** del teclado cuando el foco esté en ella.

---

## Sin asignaciones

Si el filtro no encuentra asignaciones, verá **No hay asignaciones para mostrar**, con la indicación: «Cambia los filtros o la fecha de corte y consulta de nuevo.».

---

## Límite de barras

La línea de tiempo tiene un **máximo de 5.000 barras**. Si el filtro trae más, verá: «El Gantt tiene demasiadas barras (máximo 5.000). Filtra por operación o por responsable.». Para verla, filtre por operación o por responsable, o cambie la fecha de corte.

![Aviso de demasiadas barras con el filtro sugerido](../recursos/img/gantt/04-demasiadas-barras.png)

---

## Pantalla completa

Pulse **Pantalla completa** para ver el Gantt en toda la pantalla. Atajo: tecla **F**. Para volver a la vista normal, tecla **Esc**.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No hay asignaciones para mostrar» | Cambie los filtros o la fecha de corte y consulte de nuevo. |
| «El Gantt tiene demasiadas barras (máximo 5.000).» | Filtre por operación o por responsable. |
| «No hay conexión con el servidor. Revisa tu red e inténtalo de nuevo.» | Revise su conexión y vuelva a intentar. |
| «No se pudo completar la operación. Inténtalo de nuevo.» | No se guardó nada. Inténtelo otra vez. |

---

## Preguntas frecuentes

### ¿Por qué no veo nada en el Gantt?

Revise tres cosas: que la **fecha de corte** sea la que busca, que el filtro de **Operación** o **Responsable** no esté dejando fuera lo que quiere ver, y que sus permisos incluyan **Consultar** en el Gantt. Si todo está bien y sigue vacío, la pantalla dirá **No hay asignaciones para mostrar**.

### ¿Por qué una OP aparece como barra en dos operaciones?

Porque cada barra es una OP en una operación. Una OP que pasó por varias operaciones aparece una vez por cada una.

### ¿Por qué aparece «Sin responsable»?

Porque esa asignación no tiene un responsable registrado. Revise la orden o el movimiento que la originó.

### ¿Por qué no puedo exportar el Gantt?

El Gantt no tiene exportación. Para un resumen en Excel o PDF, use [Estado de las Órdenes de Producción](estados-orden-produccion.md).

### ¿Puedo ver el Gantt de una fecha pasada?

Sí. Cambie la **fecha de corte**: el Gantt muestra las OP según su estado a esa fecha. Si la orden todavía no existía, no aparecerá.

---

[Regresar a Producción](../readme.md)
