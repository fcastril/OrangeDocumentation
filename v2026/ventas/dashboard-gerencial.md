[Regresar a Ventas](readme.md)

---

# Dashboard gerencial de Ventas

---

## Descripción

El **dashboard gerencial de Ventas** muestra cómo van las ventas netas de la compañía en el periodo que usted elija: cuánto se vendió, cómo evoluciona en el tiempo y quién, qué clientes, qué referencias y qué bodegas aportan más.

En esta pantalla puede:

- Ver los **indicadores** del periodo y su comparación con otro periodo.
- Ver la **evolución de las ventas netas** por día, por semana o por mes, con un gráfico de barras, de barras y línea, o de líneas.
- Comparar la evolución contra el **periodo anterior** o contra el **mismo periodo del año anterior**.
- Hacer clic en una barra de un ranking para **filtrar todo el dashboard** por esa bodega, cliente, vendedor, grupo, subgrupo, referencia o tipo de movimiento.
- Saber a qué **hora son los datos** que está viendo.
- **Exportar** la vista actual a Excel.

Es solo de consulta: no cambia ventas, clientes ni inventario.

> Si su perfil no tiene el permiso para ver el dashboard gerencial, al entrar a Ventas verá el resumen inicial del módulo en lugar de esta pantalla.

---

## Acceso

1. En el menú principal, haga clic en **Ventas**.
2. Se abre el dashboard gerencial (opción 322, **Dashboard gerencial de Ventas**).

---

## Pantalla principal

> Captura pendiente: vista general del dashboard gerencial de Ventas (fuente: story `Pantallas/Ventas/Dashboard gerencial`, ancho 1100 px).

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral, sin salir de la pantalla. |
| **Datos al …** | La hora en que se consultaron los datos que ve. Ver *Datos al y recálculo* más abajo. |
| **Periodo**, **Comparar con** y **Aplicar** | Fechas, base de comparación y origen. Los cambios de fecha o de comparación se aplican con el botón **Aplicar**. |
| **Chips de filtro** | Las selecciones que hizo con clic. Ver *Selección por clic* más abajo. |
| **Limpiar filtros** | Quita **todos** los filtros de selección. |
| **Indicadores** | Ventas netas, devoluciones, documentos, ticket promedio, clientes atendidos y unidades, con su comparación. |
| **Evolución de ventas netas** | El gráfico de la evolución con su selector de granularidad, de modo y de vista. Ver *Evolución de ventas netas*. |
| **Rankings** | Bodega, cliente, vendedor, grupo, subgrupo, referencia y tipo de movimiento. Un clic en una barra filtra el dashboard. |
| **Exportar** | Descarga la vista actual a Excel. |

---

## Periodo y comparación

- El periodo por defecto es el **mes en curso**. Puede elegir cualquier rango de hasta **366 días**.
- En **Comparar con** elige contra qué se compara el periodo:
  - **Periodo anterior**: el mismo número de días inmediatamente antes del periodo que eligió. Es la opción por defecto.
  - **Mismo periodo del año anterior**: las mismas fechas, un año atrás.
  - **Sin comparar**: no se pinta ninguna serie ni variación de comparación.
- Después de cambiar fechas o comparación, haga clic en **Aplicar**.

---

## Evolución de ventas netas

El widget **Evolución de ventas netas** muestra cómo cambian las ventas netas dentro del periodo.

![Evolución mensual en barras frente al mismo periodo del año anterior](recursos/img/dashboard-gerencial/01-mensual-barras.png)

### Granularidad: Día, Semana, Mes

- **Día**: un punto por día. Solo está disponible si el periodo tiene **62 días o menos**. Si el periodo es más largo, la opción **Día** aparece deshabilitada y una línea de texto explica por qué; no desaparece.
- **Semana**: un punto por semana (de lunes a domingo). La etiqueta de cada punto es la fecha del lunes. Si la semana aún no termina, se marca como **parcial**.
- **Mes**: un punto por mes, con hasta 13 barras para un rango de un año. El último mes, si aún no termina, se marca como **parcial**.

El gráfico muestra la **marca de parcial con texto**, además del color, para que se distinga sin depender de los colores.

![Evolución semanal con comparación contra el periodo anterior](recursos/img/dashboard-gerencial/05-semanal.png)

![Periodo de más de 62 días: la opción Día aparece deshabilitada](recursos/img/dashboard-gerencial/06-dia-no-disponible.png)

### Modos del gráfico mensual

Cuando la granularidad es **Mes**, el gráfico ofrece tres modos:

- **Barras**: una barra por mes.
- **Barras y línea**: las barras con la línea de la evolución encima.
- **Líneas**: solo las líneas de la evolución y, si hay comparación, la línea de la base.

![Modo Barras y línea del gráfico mensual](recursos/img/dashboard-gerencial/02-mensual-barras-linea.png)

![Modo Líneas del gráfico mensual](recursos/img/dashboard-gerencial/03-mensual-lineas.png)

Cambiar de modo no vuelve a pedir datos al servidor: es inmediato. El dashboard **recuerda el modo que eligió** para su usuario; si recarga la pantalla o cambia de periodo, sigue en el mismo modo. Otra persona que use el mismo navegador conserva su propio modo.

Si el gráfico no le resulta claro, use la vista **Tabla** (el selector **Gráfico | Tabla**): lista cada mes o periodo con sus ventas, su base de comparación y sus clientes atendidos.

### Comparativo

Cuando hay comparación, cada mes muestra su valor y, al lado, el valor de la base de comparación. La leyenda dice **Año anterior** o **Periodo anterior**, según la base que eligió en **Comparar con**. El dashboard nunca dice «año anterior» si usted comparó contra el periodo anterior.

Con **Sin comparar** no aparecen la serie de comparación ni su leyenda.

**Cómo se alinea la base en cada granularidad**

- **Mensual**: cada mes se compara con su base. Con **Mismo periodo del año anterior**, es el mismo mes del año pasado. Con **Periodo anterior**, es el tramo de igual duración inmediatamente anterior al periodo que eligió.
- **Semanal con año anterior**: la comparación se alinea **por fecha de calendario**, no semana contra semana. Cada día de la semana se compara con el mismo día del año anterior. Por eso el valor «anterior» de una semana puede mezclar días de dos semanas del año previo.
  - *Ejemplo:* la semana del lunes 12 al domingo 18 de octubre de 2026 se compara con el 12 al 18 de octubre de 2025. El 12 de octubre de 2025 cayó en domingo, así que ese domingo pertenece a la semana anterior del año pasado, mientras que de lunes 13 a sábado 18 sí son de la semana siguiente. El valor «anterior» de la semana suma días de dos semanas distintas.
- **29 de febrero**: si el año de comparación no es bisiesto, no hay día equivalente y el comparativo de ese día es 0.
- **Sin dato**: un mes o una semana sin ventas ni clientes atendidos sale como **Sin dato**, tanto en el periodo actual como en la base de comparación.

### Sin dato

![Meses sin ventas ni clientes atendidos, rotulados Sin dato](recursos/img/dashboard-gerencial/04-mensual-sin-dato.png)

Cuando un mes, una semana o un día **no tiene ventas ni clientes atendidos** (por ejemplo, antes de la apertura de una bodega), se muestra el rótulo **Sin dato**. No se dibuja una barra y la línea se corta en ese punto. En la vista **Tabla** no aparece un 0 para ese periodo.

Un mes con ventas en cero pero con clientes atendidos sí se muestra con sus valores.

---

## Selección por clic

> Captura pendiente: clic en un ranking y chip de selección con la evolución filtrada (story `Selección por clic en el ranking`, 1100 px).

Puede filtrar el dashboard con un clic en los rankings o en los gráficos de bodega, cliente, vendedor, grupo, subgrupo, referencia o tipo de movimiento.

1. Haga clic en una barra, por ejemplo en el vendedor que quiere revisar. Se agrega un **chip** con esa selección.
2. Todo el dashboard se recalcula con ese filtro: indicadores, rankings y la **evolución de ventas netas**. El título del gráfico nombra la selección, por ejemplo **Evolución · Nombre del vendedor**.
3. Si hace clic en otra dimensión, los filtros se combinan (por ejemplo, una bodega y un grupo a la vez).
4. Para **quitar esa selección**, haga clic de nuevo en la misma barra. Solo se quita ese chip; los demás filtros siguen.

Para **quitar todos** los filtros de selección use el botón **Limpiar filtros**. Son dos acciones distintas: la barra quita una selección, el botón quita todas.

Los elementos **Otros** y la fila de contado no filtran el dashboard.

---

## Datos al y recálculo

![Hora de los datos y aviso de recálculo](recursos/img/dashboard-gerencial/08-frescura-llana.png)

- En el encabezado de la pantalla aparece **Datos al** seguido de la hora de la consulta (hora de Colombia). Es un texto informativo, sin enlaces.
- Si algunos días recientes todavía se están recalculando, aparece debajo la línea **Algunos días se están recalculando**. Mientras esa línea esté, las cifras de esos días pueden cambiar en la siguiente consulta.
- Si no hay días pendientes, la línea no aparece.

---

## Exportar a Excel

1. Con la vista y los filtros que necesita, haga clic en **Exportar**.
2. El archivo de Excel contiene la vista actual del dashboard (indicadores y el ranking activo), con el encabezado de la compañía y la fecha y hora de la descarga.

---

## Preguntas frecuentes

**¿Por qué la opción Día está deshabilitada?**
El periodo tiene más de 62 días. Use **Semana** o **Mes**, o acorte el periodo.

**¿Por qué un mes dice «Sin dato»?**
No hubo ventas ni clientes atendidos en ese mes. Puede ser normal, por ejemplo si la bodega abrió después.

**¿Por qué el último mes aparece como parcial?**
Todavía no termina el periodo que eligió. Sus valores crecerán a medida que pasen los días.

**Hice clic en una barra y ahora todo cambió. ¿Cómo lo quito?**
Haga clic de nuevo en la misma barra, o use **Limpiar filtros** para quitar todas las selecciones.

**¿Por qué no veo la comparación?**
En **Comparar con** está elegido **Sin comparar**. Elija **Periodo anterior** o **Mismo periodo del año anterior** y haga clic en **Aplicar**.

**¿Qué significa «Algunos días se están recalculando»?**
Hay días recientes cuyos datos aún se están calculando. Vuelva a consultar más tarde para ver las cifras completas.

---

## Relacionado

- [Vendedores](maestros/vendedores.md): los vendedores que aparecen en el ranking.
- [Ventas por cliente](consultas/ventas-por-cliente.md): el detalle de ventas y devoluciones por cliente.
- [Ventas y devoluciones](movimientos/ventas-devoluciones.md): los movimientos que alimentan el dashboard.
