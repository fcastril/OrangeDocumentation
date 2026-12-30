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
| **Consultar** sobre **Capacidad de terceros y planta** | Ver la columna **¿Puede recibir más?** y el filtro que la acompaña. Sin este permiso no aparecen. |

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
| **¿Puede recibir más?** | Si el responsable tiene espacio para más trabajo en los próximos 14 días. Vea la sección siguiente. Solo aparece con el permiso de capacidad. |
| **OPs** | Número de órdenes asignadas a ese responsable. |
| **Total cantidad** | Cantidad total asignada. |
| **Fecha inicial asignada** | La primera fecha de inicio de sus asignaciones. |
| **Fecha máxima de entrega** | La entrega más lejana de sus asignaciones. |
| **Operación principal** | La operación en la que tiene más filas de saldo; si hay empate, la de mayor cantidad. |
| **Entrega (peor caso)** | El semáforo de la entrega más urgente de ese responsable (ver abajo). |
| **Acciones** | El botón **Ver gantt**. |

Las filas están ordenadas por nombre del responsable, salvo que usted ordene por la columna **¿Puede recibir más?**.

### Semáforo de entrega

El semáforo compara los días que faltan para la entrega con la fecha de corte. Cada responsable muestra el **peor caso** de todas sus OP.

| Semáforo | Días para la entrega | Significado |
|----------|----------------------|-------------|
| **Entrega vencida** | Menos de 0 días | La fecha de entrega ya pasó. |
| **Entrega próxima** | De 0 a 3 días | Falta poco para la entrega. |
| **A tiempo** | Más de 3 días | Va en plazo. |

El semáforo no depende solo del color: la entrega vencida tiene borde sólido y la próxima, borde discontinuo, y ambas llevan su ícono y su texto.

---

### La columna «¿Puede recibir más?»

Esta columna responde una pregunta: **¿a cuál taller le mando este trabajo?** Para cada responsable dice si tiene espacio para más trabajo en los **próximos 14 días**, contados desde hoy.

Está justo después del nombre, para verla sin desplazar la tabla.

**Qué puede hacer**: compare los talleres de un vistazo y elija el que tenga espacio. Si busca uno en particular, ordene la columna o use el filtro.

#### Cómo leer la etiqueta

La etiqueta dice el estado de hoy y hasta qué día se mantiene:

| Etiqueta (ejemplo) | Qué significa | Qué hacer |
|--------------------|---------------|-----------|
| **Libre hasta el 8 dic** | Hoy hay espacio. El 8 de diciembre es el último día libre antes de llegar a casi lleno o lleno. | Puede recibir trabajo. |
| **Libre los 14 días** | Todos los días de la ventana están libres. | Puede recibir trabajo. |
| **Casi lleno** | Hoy el taller está entre el límite de Casi lleno y el de Lleno (80 % y 100 % por defecto). | Mándele poco. |
| **Se llena el 9 dic** | Hoy hay espacio, pero el 9 de diciembre se llena. | Mándele poco. |
| **Lleno hasta el 4 dic** | Hoy el taller está lleno. | No le mande más. |
| **Sin capacidad cargada** | El taller no tiene capacidad registrada, así que no se puede medir. | Defina su capacidad en [Capacidad de terceros y planta](../capacidad-terceros.md). |
| **Por orden de llegada** | Es un área interna en modo cola: no tiene capacidad por día. Se muestra cuántos lotes esperan y desde hace cuántos días. | Revise los lotes en espera antes de asignarle más. |
| **No aplica** | El trabajo no tiene responsable asignado. | Revise la orden o el movimiento que originó ese trabajo. |
| **Solo con el corte de hoy** | La fecha de corte no es hoy. | Cambie la fecha de corte a hoy para ver el dato. |
| **No se pudo revisar** | Falló la consulta de capacidad. El resto de la tabla sigue completo. | Pulse **Reintentar**. |

La etiqueta muestra la frase corta. Al abrir **Ver días** verá la frase completa, con la acción: «no le mande más», «mándele poco» o «puede recibir más».

Las frases pueden decir «Libre», «Casi lleno» o «Lleno», con esta regla:

- **Libre**: el ocupado del día es menor al límite de Casi lleno.
- **Casi lleno**: el ocupado del día llega al límite de Casi lleno y está por debajo del de Lleno.
- **Lleno**: el ocupado del día llega al límite de Lleno.

**Ocupado** es el porcentaje de la capacidad del día que ya está usado. Los límites son los **umbrales de su compañía**, los mismos que usa [Capacidad de terceros y planta](../capacidad-terceros.md): 80 % para Casi lleno y 100 % para Lleno mientras no los cambie en **Umbrales**.

#### La tira de 14 casillas

Debajo de la etiqueta hay 14 casillas. Cada casilla es un día: la primera es **hoy** y la última es el día 14 contando desde hoy.

| Casilla | Estado | Cómo se ve |
|---------|--------|------------|
| Baja, verde | **Libre** | Casilla baja, de color verde y plana. |
| Media, naranja con puntos | **Casi lleno** | Casilla de altura media, naranja y con puntos. |
| Alta, roja con rayas | **Lleno** | Casilla alta, roja y con rayas. |
| Línea gris punteada, atenuada | **No trabaja** | Fines de semana y días no laborables. Ese día no cuenta como trabajo. |

Cada estado se distingue por color, dibujo y altura, así que se lee también en blanco y negro.

- **Pase el cursor** sobre una casilla para ver el día, el ocupado y el estado. Por ejemplo: «jue 3 dic · 80 % ocupado · Casi lleno».
- **Con teclado**: la tira es un solo punto de tabulación. Use las flechas **←** y **→** para recorrer los días, y **Enter** o **Espacio** para abrir **Ver días**.

#### Ver días

Cada fila tiene el botón **Ver días**. Abre una ventana con el título «{responsable} · próximos 14 días», la frase completa y una tabla con tres columnas: **Día**, **Estado** y **Ocupado**. En pantallas pequeñas la ventana aparece desde abajo.

Para cerrarla, pulse **Cerrar** o la tecla **Esc**. El foco vuelve al botón que la abrió.

#### Ordenar por espacio libre

Haga clic en el título **¿Puede recibir más?** para ordenar la tabla. Cada clic cambia el orden:

1. Primero el responsable que más puede recibir.
2. Primero el que menos puede recibir.
3. Sin orden: vuelve al orden por nombre.

El orden suma el espacio libre de los días hábiles de los próximos 14 días. Los responsables sin dato (sin capacidad, en modo cola, sin responsable, con corte distinto de hoy o con error) quedan siempre al final.

#### Solo los que pueden recibir más

Arriba de la tabla hay un interruptor: **Solo los que pueden recibir más**. Al activarlo, la tabla muestra solo los responsables con etiqueta de **Libre**. Junto al interruptor verá el conteo, por ejemplo «3 de 8 responsables».

Si ningún taller cumple, verá: «Ningún taller puede recibir más trabajo por ahora. Quite el filtro para ver todos.»

El orden y el filtro trabajan sobre los responsables que ya están en la tabla. No vuelven a consultar el Gantt.

#### Qué no existe: la fila «Carga diaria»

No busque una fila **«Carga diaria»** debajo de las barras de la línea de tiempo: esa fila no existe. La línea de tiempo muestra solo las barras. La disponibilidad de cada responsable se ve en la columna **¿Puede recibir más?** de la tabla.

#### Línea de ayuda de la pantalla

El texto de ayuda de la pantalla dice:

> En la tabla de responsables, la columna «¿Puede recibir más?» dice si cada taller tiene espacio en los próximos 14 días: Libre, Casi lleno o Lleno. Puede ordenar por esa columna o mostrar solo los que pueden recibir más.

*[Captura pendiente: columna ¿Puede recibir más? ordenada por espacio libre (05-columna-puede-recibir)]*

*[Captura pendiente: ventana Ver días de un responsable (06-ver-dias)]*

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

### ¿Por qué no veo la columna «¿Puede recibir más?»?

La columna aparece solo si su perfil tiene **Consultar** en el Gantt y **Consultar** en [Capacidad de terceros y planta](../capacidad-terceros.md). Sin ese permiso, la tabla se ve como antes.

### ¿Por qué un taller dice «Sin capacidad cargada»?

Porque no tiene capacidad registrada, así que no se puede saber cuánto puede recibir. Defina su capacidad en [Capacidad de terceros y planta](../capacidad-terceros.md).

### ¿Por qué una celda dice «Solo con el corte de hoy»?

La columna solo se calcula con la fecha de corte de hoy. Cambie la **fecha de corte** a hoy y consulte de nuevo.

### ¿Qué significa «Libre hasta el 8 dic»?

Que hoy el taller tiene espacio y que el 8 de diciembre es el último día libre antes de que llegue a casi lleno o lleno. Después de esa fecha conviene revisar antes de mandarle más.

### ¿Puedo ver el Gantt de una fecha pasada?

Sí. Cambie la **fecha de corte**: el Gantt muestra las OP según su estado a esa fecha. Si la orden todavía no existía, no aparecerá.

---

[Regresar a Producción](../readme.md)
