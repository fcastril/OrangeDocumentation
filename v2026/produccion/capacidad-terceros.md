[Regresar a Producción](readme.md)

---

# Capacidad de terceros y planta

*[Captura pendiente: listado de recursos (01-listado)]*

---

## Descripción

Esta pantalla guarda **cuánto puede producir cada taller externo y cada área de su planta** (corte, costura, célula o estación), en la misma unidad de tiempo que usa su compañía.

Con esa información, Producción sabe **cuánto trabajo tiene cada recurso** y **cuándo se libera**. Así puede ver qué taller está cargado, qué taller está libre y qué pasa si le asigna más trabajo.

Desde esta pantalla puede:

- Crear un **taller externo** eligiéndolo por NIT o por nombre.
- Crear un **recurso interno** de planta, con código y nombre.
- Cambiar la capacidad de un recurso, sin perder la anterior.
- Calibrar la capacidad desde el histórico y confirmar lo sugerido.
- Cambiar los umbrales de las alertas.
- Importar capacidades desde Excel y exportar el listado.

---

> **Nota: planear una orden con esta capacidad.** Al crear o editar una orden de producción, la pestaña **Planeación** usa esta misma capacidad para decir si la planta tiene lugar en la fecha de arranque, desde cuándo queda libre cada operación y cuándo conviene lanzar la orden. Vea [Planeación de la orden](movimientos/planeacion-orden.md).

---

## Qué es la capacidad

Esta sección explica los datos que verá en la pantalla y en el Inicio. No necesita conocer fórmulas para usarlos.

### La unidad de tiempo

La capacidad se mide en la **unidad mínima de tiempo** de su compañía. Según la configuración de su compañía, será:

- **unidades por día** (por ejemplo, «252 unidades por día»);
- **unidades por hora**; o
- **unidades por minuto**.

La unidad sale de la configuración de Producción y no se elige en el formulario. La carga y la capacidad se comparan siempre en la misma unidad. Si una operación tiene su propia unidad, la capacidad de esa operación usa la suya.

### Los datos de capacidad

| Dato | Qué significa |
|------|---------------|
| **Rendimiento** | Unidades que el recurso puede producir en una unidad de tiempo (por ejemplo, 252 unidades por día). |
| **Eficiencia** | Porcentaje del rendimiento que realmente logra. Por defecto es 100 %. El rendimiento efectivo es el rendimiento por la eficiencia. |
| **Lotes simultáneos** | Cuántos lotes (órdenes) puede tener a la vez en proceso. |
| **Carga** | Lo que el recurso tiene en proceso hoy: lotes y unidades. |
| **Ocupado** | Carga frente a capacidad, en porcentaje. |
| **Libera el** | Fecha en que el recurso termina su carga actual. |

### Cómo se calcula el ocupado

El ocupado se calcula de dos maneras y se muestra **la mayor**, porque es la que limita primero:

- **Por lotes:** lotes en proceso dividido entre lotes simultáneos máximos.
- **Por tiempo:** lo que tiene que producir dividido entre lo que puede producir en el plazo normal de la operación.

### Qué significan los estados

| Estado | Cuándo aparece | Qué hacer |
|--------|----------------|-----------|
| **Libre** | Ocupado menor del límite de Casi lleno (80 % por defecto). | Puede recibir trabajo. |
| **Casi lleno** | Ocupado desde el límite de Casi lleno (80 % por defecto). | Revise la carga antes de asignarle más. |
| **Lleno** | Ocupado desde el límite de Lleno (100 % por defecto). | No le asigne más trabajo sin revisar. |
| **Sin capacidad** | El recurso no tiene capacidad registrada (en el Inicio y en el Gantt se llama **Sin capacidad cargada**). | Defina su capacidad, o calibre desde el histórico. No hay porcentaje. |
| **Por orden de llegada** | El área se mide por cola (**Cola**), no por porcentaje. | Mire cuántos lotes esperan y cuánto lleva el más viejo. |

Los porcentajes de «Casi lleno» y de «Lleno» se pueden cambiar en [Umbrales](#umbrales-de-las-alertas). Todas las pantallas de Producción (Inicio, Gantt, Estados, traslados, Planeación y esta) usan los umbrales de su compañía; 80 % y 100 % solo valen mientras no los cambie.

### Por qué a veces sale 0 %

Un **0 %** significa que el recurso **tiene capacidad pero no tiene trabajo en proceso** en este momento. Está libre. No es un error.

Si el recurso no tiene capacidad registrada, verá **Sin capacidad**, no 0 %.

### Qué quiere decir «libera el…»

Es la fecha en que el recurso termina el trabajo que ya tiene. Se cuenta con los días hábiles y los días no laborables del calendario de su compañía. Si no tiene carga, libera **hoy**.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. Abra el grupo **Maestros**.
3. Haga clic en **Capacidad de terceros y planta**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el listado, la capacidad y el ocupado. |
| **Crear** | Crear recursos nuevos. |
| **Actualizar** | Cambiar la capacidad, las excepciones y la vigencia, e inactivar o activar recursos. |
| **Eliminar** | Eliminar recursos sin historial. |
| **Exportar** | Exportar el listado a Excel e **importar** capacidades. |

Sin **Consultar** no verá la pantalla. Con **Consultar** pero sin **Actualizar**, los datos se ven en solo lectura: verá el aviso «Solo puedes consultar: para cambiar la capacidad pide el permiso Actualizar.».

---

## Pantalla principal (listado)

Cada fila es un recurso. Las columnas son:

| Columna | Qué muestra |
|---------|-------------|
| **Recurso** | Nombre, tipo (**Externo** o **Interno**) y NIT o código. |
| **Operaciones** | Las operaciones del recurso, con su ícono y su color. |
| **Rendimiento** | Unidades por unidad de tiempo, con la unidad de su compañía. |
| **Eficiencia** | Porcentaje de eficiencia. |
| **Lotes máx.** | Lotes simultáneos máximos. |
| **Vigencia** | Desde cuándo rige la capacidad. Si está vencida, verá el aviso **Vencida**. |
| **Calibración** | **Confirmada** (la confirmó usted), **Manual** (la escribió a mano), **Sugerida lista** o **Sin definir: sin alerta**. |
| **Ocupado** | Barra con las marcas de los umbrales de Casi lleno y de Lleno, con el estado escrito. |

Si pasa el cursor por la barra de **Ocupado** (o llega a ella con el teclado), verá una ayuda, por ejemplo: «Tiene ocupado el 85 % de su capacidad (lo que tiene en proceso frente a lo que puede producir). Casi lleno desde el 80 %; lleno desde el 100 %.». Los dos límites que cita son los umbrales de su compañía.

### Filtros y búsqueda

- **Buscar recurso**: por nombre, NIT o código.
- **Tipo de recurso**: Todos, Externos o Internos.
- **Estado**: Con capacidad, Sin capacidad, Vigencia vencida, Unidad desactualizada o Inactivos.
- **Limpiar filtros**: aparece solo si hay filtros activos.

### El aviso de terceros sin capacidad

Cuando hay terceros con saldo en proceso que no tienen capacidad, verá: «N terceros con saldo no tienen capacidad: definirla activa sus alertas de ocupación.». Haga clic en **Ver los que faltan** para filtrar la lista y completar esos recursos.

---

## Crear un taller externo

*[Captura pendiente: alta de un taller externo con sugerido (02-crear-con-sugerido)]*

1. Haga clic en **Crear recurso**.
2. En **Tipo de recurso**, deje **Externo**.
3. En **Tercero (NIT o nombre)**, escriba el NIT o parte del nombre y elija el tercero de la lista. Se busca sin importar tildes.
   - Si el tercero ya es un recurso, verá: «Este tercero ya es un recurso».
4. Revise **Operaciones del taller**. **Usted no las elige**: son las operaciones en las que el taller ha tenido lotes en los últimos 12 meses. Es una lista de solo lectura.
5. Escriba la capacidad: **Rendimiento**, **Eficiencia** y **Lotes simultáneos máximos**. Puede usar **Usar sugerido** (vea [Calibrar desde el histórico](#calibrar-desde-el-historico)).
6. Haga clic en **Guardar**.

Debe escribir al menos el rendimiento o los lotes simultáneos máximos. Si deja la capacidad vacía, el taller se crea y verá el sugerido desde su histórico.

### Excepción por operación

Un taller puede tener una capacidad general para todas sus operaciones, y una **excepción** para una operación. La excepción gana solo para esa operación.

La excepción se agrega **al editar** el recurso, no al crearlo:

- Si no hay excepciones, verá: «Aún no hay excepciones: este taller usa su capacidad general en todas las operaciones.».
- Para agregarla, haga clic en **Agregar capacidad por operación** (o en **Agregar excepción**, junto a una operación del taller), elija una operación donde el taller ha trabajado y revise el sugerido de esa operación.
- En la lista de recursos, los que tienen excepciones muestran «N excepciones».

---

## Crear un recurso interno (planta)

Un recurso interno es un área, célula o estación de su planta.

1. Haga clic en **Crear recurso** y elija el tipo **Interno**.
2. Escriba el **Código**: corto y único, en mayúsculas (por ejemplo, CEL-A).
3. Escriba el **Nombre** (por ejemplo, Célula de costura A).
4. Elija **Operaciones en las que trabaja**. Debe elegir al menos una.
5. Elija **Cómo se mide**:
   - **Capacidad**: calcula el porcentaje de ocupación contra lo que puede trabajar.
   - **Cola**: solo cuenta los lotes en espera y la antigüedad del más viejo. **No muestra porcentaje.** Úsela para áreas que reciben trabajo sin una capacidad clara (por ejemplo, programación).
6. Escriba la capacidad y haga clic en **Guardar**.

En modo **Cola** verá, por ejemplo: «101 lotes en cola · el más viejo 47 d».

---

## Calibrar desde el histórico

*[Captura pendiente: calibrar desde el histórico (06-calibrar-desde-historico)]*

El sistema puede sugerir una capacidad a partir de lo que el recurso **ya produjo**. Así no tiene que escribir todo a ciegas.

### Qué se sugiere

- **Lotes simultáneos**: lotes que el recurso tuvo en proceso en 3 de cada 4 días, como mínimo. Nunca menos de 2.
- **Rendimiento**: unidades entregadas en 12 meses, divididas entre los días hábiles en que tuvo trabajo en proceso.
- **Eficiencia**: 100 %.

Con **Ver p50, p90 y máximo** puede ver otras medidas del histórico (mediana, valor alto y máximo observado).

### Cuándo hay sugerencia

- El recurso debe tener **al menos 10 lotes entregados en 12 meses**.
- Si tiene menos, verá **Sin historia suficiente**. No habrá sugerido y **no habrá alerta de Lleno** hasta que capture la capacidad a mano. Sí aparecerá la alerta de «Sin capacidad».
- Los lotes que llevan más de 120 días sin cerrar no se cuentan, porque el sistema no puede medirlos bien.

### Confirmar

1. Haga clic en **Calibrar desde el histórico**.
2. Marque los recursos que quiere confirmar.
3. Haga clic en **Confirmar N sugeridas**.

**Nada se guarda sin confirmar.** Lo confirmado queda como **Confirmada**. Si después lo cambia a mano, queda como **Manual**.

---

## Editar la capacidad

### Cambiar un valor rápido

1. Haga clic en el número que quiere cambiar (rendimiento, eficiencia o lotes).
2. Escriba el nuevo valor y pulse **Enter**. Se guarda como una **versión nueva**, con el motivo «Ajuste».
3. Para salir sin cambiar nada, pulse **Esc**.

Si el valor no es válido, verá la regla junto al campo (por ejemplo, en la eficiencia: «La eficiencia va de 1 a 100.»).

Durante **8 segundos** aparece **Deshacer**. Si lo pulsa, vuelve el valor anterior.

### Cambiar la vigencia

En el formulario de edición verá la **línea de tiempo** de las versiones: la actual, con «desde hoy», y las anteriores con su rango.

- Guardar crea una **versión nueva**. La anterior se conserva.
- Nunca se borra una versión anterior.

---

## Eliminar o inactivar

- **Eliminar** solo está disponible si el recurso **no tiene capacidad registrada**. Haga clic en **Eliminar** y luego en **Sí, eliminar**.
- Si el recurso ya tiene historial, verá: «Puedes inactivarlo: deja de contar en los indicadores y se conserva su histórico.». Haga clic en **Inactivar en su lugar**.
- También puede inactivar o activar un recurso desde su edición.

Un recurso inactivo no cuenta en los indicadores del Inicio.

---

## Umbrales de las alertas

Los umbrales valen para **toda la compañía**. Haga clic en **Umbrales** para cambiarlos:

| Umbral | Valor por defecto | Para qué sirve |
|--------|-------------------|----------------|
| **Casi lleno (% ocupado)** | 80 % | Aviso antes de Lleno. |
| **Lleno (% ocupado)** | 100 % | Alerta de Lleno. |
| **Subutilización (%)** | 30 % | Recurso con capacidad confirmada que trabaja muy poco. |
| **Horizonte de respaldo (jornadas)** | 5 | Plazo que se usa cuando la operación no tiene un plazo normal. |
| **Vigencia máxima (meses)** | Según la compañía | Cada cuántos meses conviene revisar la capacidad. |
| **Histéresis (puntos)** | 5 | Para que una alerta no parpadee: se apaga solo cuando el ocupado baja estos puntos. |

Haga clic en **Restablecer** para volver a los valores por defecto. Después, pulse **Guardar**.

---

## Alertas de capacidad

Las alertas se calculan con los datos del momento. No se guardan. Aparecen en el Inicio (vea [Inicio de Producción](dashboard.md)) y en el aviso de la pantalla de traslados.

| Alerta | Cuándo aparece |
|--------|----------------|
| **Casi lleno** | El ocupado llega al umbral de Casi lleno (80 % por defecto). |
| **Lleno** | El ocupado llega al umbral de Lleno (100 % por defecto). |
| **Liberación después de la entrega** | El recurso termina su carga después de la fecha de entrega de alguna orden que tiene asignada. |
| **Lotes simultáneos excedidos** | Tiene más lotes en proceso que los lotes simultáneos máximos. |
| **Con carga y sin capacidad** | Tiene trabajo en proceso y no tiene capacidad registrada. |
| **Vigencia vencida o unidad desactualizada** | La capacidad ya venció o se guardó con otra unidad de tiempo. |
| **Subutilización** | Trabaja menos del 30 % de su capacidad confirmada. |
| **Lote muy antiguo** | El lote más viejo lleva más tiempo que lo normal para ese taller. Se compara con sus plazos reales. |

Cada alerta dice **qué pasa**, **cuánto** y **qué hacer**, y tiene un enlace al recurso.

---

## Importar capacidades

Para cargar muchos talleres a la vez, use **Importar capacidad** (solo con el permiso **Exportar**).

El proceso tiene tres pasos. Vea el manual [Importar capacidad desde Excel](capacidad-terceros-importar.md).

---

## Exportar a Excel

Use el botón de exportar para descargar el listado en Excel (requiere el permiso **Exportar**). Se exporta lo que tiene filtrado en la pantalla.

---

## Avisos en la campana (alertas críticas)

*[Captura pendiente: aviso de la campana por una alerta crítica (09-campana-aviso)]*

Las alertas críticas también llegan como **aviso** a la campana de notificaciones de la barra superior (vea [Notificaciones](../Generales/notificaciones.md)). El aviso no llega al instante: se revisa cada pocos minutos. Solo avisan las dos alertas **críticas**:

- **Lleno**: el taller o el área llega al límite de Lleno de su ocupación.
- **Liberación después de la entrega**: el recurso termina su carga después de la fecha de entrega de una de sus órdenes.

Las demás alertas (Casi lleno, subutilización, lotes, vigencia, etc.) no avisan por la campana.

**Cuándo avisa:**

- Avisa **una vez por responsable y por alerta** cuando la alerta crítica se activa. Mientras siga activa, no vuelve a avisar por ese mismo responsable y esa misma alerta.
- La alerta se considera resuelta cuando la ocupación baja unos puntos por debajo del umbral (por defecto, baja del 95 % en el caso de Lleno; vea [Umbrales de las alertas](#umbrales-de-las-alertas)). Al resolverse, queda lista: si vuelve a activarse, avisa otra vez.
- No hay aviso de «recuperado» cuando la alerta se apaga.
- **Al encenderse por primera vez** (cuando su compañía no ha tenido avisos de capacidad en los últimos 7 días), la primera revisión solo toma nota de lo que ya está crítico y **no lo avisa**: así no recibe una avalancha de avisos. Desde ahí, avisa lo que se active de nuevo.

**A quién llega:** a los usuarios de su compañía que pueden **consultar** **Capacidad de terceros y planta**.

**Aviso resumen.** Si en una misma revisión se activan **4 o más** alertas críticas nuevas, no recibe un aviso por cada una: recibe **uno solo** que dice «N alertas críticas de capacidad» y, en el cuerpo, «Afectan a: Taller Uno, Taller Dos, Taller Tres y 2 más. Revise quién está lleno o entrega tarde y reparta el trabajo; abra el maestro de capacidad para verlos.». Muestra hasta tres nombres y cuenta los demás. Con 3 alertas o menos, recibe un aviso por cada una.

**Qué dice el aviso individual.** Tiene cuatro partes, y el texto depende de la alerta:

1. **Título**:
   - Lleno: el responsable y su ocupación, por ejemplo «Taller Uno está lleno: 118 % ocupado».
   - Liberación después de la entrega: «Taller Uno termina después de la fecha de entrega».
2. **Cuerpo**:
   - Lleno: cuánto tiene de más (en la unidad que corresponda, por ejemplo «días de carga») y cuándo queda libre, con lo que debe hacer. Por ejemplo: «Tiene 3 días de carga más de lo que puede hacer y queda libre el 16 dic. Pase trabajo a un responsable con espacio o mueva fechas; abra el maestro de capacidad para verlo.».
   - Liberación después de la entrega: «No queda libre hasta el 16 dic, después de la entrega prometida de alguna de sus órdenes (95 % ocupado). Pase esas órdenes a otro responsable o mueva la fecha de entrega; abra el maestro de capacidad para verlo.».
3. **Enlace**: al pulsarlo se abre esta misma pantalla, Capacidad de terceros y planta, con ese responsable resaltado.
4. **Hora**: cuándo llegó el aviso.

**Al abrir el enlace:** la lista se filtra por el nombre del responsable, queda resaltado y aparece el aviso «Aviso de la campana: se resaltó Taller Uno.». Para volver a ver la lista completa, borre el texto del buscador. Si el responsable ya no está en la lista, verá «El responsable del aviso ya no está en la lista.». El enlace del aviso resumen abre la pantalla sin resaltar a nadie.

**Activación:** la campana de capacidad viene **apagada** por defecto. La activa el administrador técnico; si no recibe estos avisos, consulte con soporte.

---

## Cambios de otros usuarios (en vivo)

Si otra persona cambia un recurso, verá el aviso: «Otra persona cambió recursos: el listado se refrescó.». La lista se actualiza sola. Revise sus cambios antes de guardar.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «Solo puedes consultar…» | Pida a su administrador el permiso **Actualizar**. |
| «Este tercero ya es un recurso» | Busque el recurso en el listado y edítelo. |
| «Sin historia suficiente» | Escriba la capacidad a mano. Hasta entonces no habrá alerta de Lleno. |
| «Puedes inactivarlo…» | Use **Inactivar en su lugar**. |
| «El cálculo de capacidad aún no está disponible» | Vuelva a intentar en unos minutos. |
| «No se pudieron cargar los recursos» | Revise su conexión y pulse **Reintentar**. |

---

## Preguntas frecuentes

### ¿Por qué un taller aparece con 0 %?

Tiene capacidad registrada y no tiene trabajo en proceso en este momento. Vea [Por qué a veces sale 0 %](#por-qué-a-veces-sale-0-).

### ¿Por qué no puedo elegir las operaciones de un taller externo?

Porque salen solas de su historial: son las operaciones en las que el taller ha trabajado en los últimos 12 meses. Si necesita una operación nueva, primero debe tener lotes en ella.

### ¿Por qué no hay sugerido para un taller?

Porque tiene menos de 10 lotes entregados en 12 meses. Escriba la capacidad a mano.

### ¿Qué pasa si cambio la capacidad?

Se guarda como una versión nueva. La versión anterior se conserva, y el histórico no se pierde.

### ¿Puedo cambiar la unidad de tiempo de un recurso?

No se elige en el formulario. La unidad viene de la configuración de su compañía (y de la operación, si tiene una propia).

### ¿Por qué no me llegan los avisos de la campana de capacidad?

Revise que tenga permiso para **consultar** **Capacidad de terceros y planta**: solo a esos usuarios llegan los avisos. Si aun así no llegan, la campana puede estar apagada: la activa el administrador técnico, consulte con soporte. Tampoco avisa lo que ya estaba crítico cuando se encendió (vea [Avisos en la campana](#avisos-en-la-campana-alertas-críticas)).

### ¿Qué pasa si el aviso no encuentra el taller?

Si aparece «El responsable del aviso ya no está en la lista.», el responsable ya no figura en esta pantalla. Busque su nombre en la lista; si no aparece, consulte con soporte.

---

[Regresar a Producción](readme.md)
