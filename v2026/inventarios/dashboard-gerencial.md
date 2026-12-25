[Regresar a Inventarios](readme.md)

---

# 📈 Dashboard gerencial de Inventarios

![Static Badge](https://img.shields.io/badge/Tipo-Dashboard-red)
![Static Badge](https://img.shields.io/badge/Module-Inventarios-orange)
![Static Badge](https://img.shields.io/badge/Opcion-DashboardGerencial-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261225-yellow)

---

## 📋 Descripción

El **dashboard gerencial** muestra cuánto inventario tiene la compañía, dónde está y cuánto vale, **con corte al día anterior**. Reemplaza al reporte **Reportes Gerenciales › Inventarios** de la versión anterior de OrangeERP.

En esta pantalla puede:

- Ver cuatro **indicadores**: valor total, unidades, bodegas y referencias con saldo.
- Analizar el inventario **por bodega, grupo y subgrupo** con rankings de barras, y profundizar con un clic (*drill-down*).
- Consultar el **detalle** de cada combinación (bodega, referencia y variante) con su saldo y su valor.
- Ver la **evolución del inventario** de los últimos 12 meses en un histograma, con el mismo mes del año anterior al lado.
- Comparar el inventario de la fecha de corte con el **mes anterior** y con el **mismo mes del año anterior**.
- Saber de dónde salen las cifras: desde el **último cierre** de período o con el cálculo completo (*origen de las cifras*).
- Ver la **rotación de inventarios** (rotación, días de inventario y tendencia mensual) en un bloque al final de la pantalla.
- **Exportar** ese detalle a Excel.

Es solo de consulta: no modifica el inventario.

> 💡 Si su perfil no tiene el reporte gerencial, al entrar a Inventarios verá el [Resumen del módulo](dashboard.md) en lugar de este dashboard.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Inventarios**.
2. Se abre el dashboard (en el menú aparece como **Dashboard gerencial**, la primera opción del módulo).

---

## 🖥️ Pantalla principal

![Dashboard gerencial de Inventarios](recursos/img/dashboard-gerencial/01-dashboard-gerencial.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral, sin salir de la pantalla. |
| **Información con corte al …** | La fecha de corte de lo que está viendo. Si es ayer, dice **(día anterior)**. |
| **Calculado a las HH:MM** | La hora en que se calculó la información que ve. Ver *La hora de cálculo y Actualizar* más abajo. |
| **Actualizar** | Vuelve a calcular la información con los movimientos registrados hasta ahora. |
| **Exportar** | Descarga el detalle a Excel. Ver *Exportar a Excel* más abajo. |
| **Fecha de corte**, **Bodega** y **Aplicar** | Filtros. Ver *Filtros* más abajo. |
| **Indicadores** | Valor total, Unidades, Bodegas y Referencias. |
| **Valor $ / Unidades** | Cambia la métrica de los rankings. |
| **Bodega**, **Grupo**, **Subgrupo** | Rankings de barras con *drill-down*. |
| **Origen de las cifras** | Línea que dice si las cifras salen de un cierre (y de qué fecha) o del cálculo completo. Ver *Origen de las cifras*. |
| **Comparativo** | Tres tarjetas: el día del corte, el mes anterior y el mismo mes del año anterior. Ver *Comparativo*. |
| **Evolución del inventario** | Histograma mensual de los últimos 12 meses, con el año anterior al lado. Ver *Evolución del inventario*. |
| **Detalle de combinaciones** | La tabla con cada combinación con saldo. |
| **Rotación de inventarios** | Bloque con cuatro gráficos de rotación de los últimos 12 meses. Ver *Rotación*. |

---

## 📅 Fecha de corte: el día anterior

Al entrar, el dashboard muestra la información **con corte al día anterior** (ayer, hasta el final del día) para todas las bodegas, sin que tenga que hacer nada. La banda de arriba lo dice: *"Información con corte al 28 de septiembre de 2026 (día anterior)"*.

**¿Por qué ayer y no hoy?** El día anterior ya cerró: sus cifras no cambian mientras usted las mira. El día en curso cambia con cada venta, compra o traslado que se registra.

"Ayer" y "hoy" se cuentan con la fecha de la compañía, no con la hora de su equipo: si trabaja desde otro país o de madrugada, el corte sigue siendo el día anterior de la compañía.

### Ver el día en curso

Puede elegir la fecha de **hoy** en **Fecha de corte** y hacer clic en **Aplicar**. Verá este aviso bajo los filtros:

![Aviso del día en curso](recursos/img/dashboard-gerencial/02-dia-en-curso.png)

> ⚠️ *"Estás viendo el día en curso: la información puede cambiar mientras se registran movimientos. Pulsa Actualizar para recalcular."*

La información del día en curso se recalcula sola cada **10 minutos**; para ver lo último en ese momento, haga clic en **Actualizar**. Al volver a una fecha pasada, el aviso desaparece.

---

## 🔎 Filtros

| Filtro | Qué hace |
|--------|----------|
| **Fecha de corte** | Obligatoria. Por defecto, el día anterior. Puede elegir cualquier fecha hasta hoy; las fechas futuras no se pueden elegir. Si la borra, verá *"La fecha de corte es obligatoria"* y **Aplicar** queda deshabilitado. |
| **Bodega** | Opcional. Vacío = **Todas las bodegas**. Escriba parte del código o del nombre para buscarla; se muestra como *Código - Nombre*. Con la **✕** vuelve a todas. |

Los cambios en los filtros **no se aplican hasta hacer clic en Aplicar**. Al aplicar se limpian la selección de los rankings, la búsqueda del detalle y los rankings expandidos.

> 💡 **Aplicar no vuelve a calcular.** Si la información de esa fecha ya estaba calculada, la usa tal cual (verá la misma hora en *Calculado a las*). Para recalcular, use **Actualizar**. Cambiar solo la bodega nunca recalcula.

Si no hay existencias a la fecha y bodega elegidas, verá **"Sin inventario a la fecha de corte"**, con los filtros disponibles para cambiarlos:

![Sin inventario a la fecha de corte](recursos/img/dashboard-gerencial/09-sin-inventario.png)

---

## 🕒 La hora de cálculo y Actualizar

Calcular el inventario de toda la compañía puede tomar unos segundos. Por eso OrangeERP **calcula una vez por fecha de corte** y guarda el resultado: los demás usuarios de la compañía que consultan la misma fecha, y usted mismo al navegar por los rankings, el detalle o al exportar, usan ese mismo cálculo sin esperar.

**Calculado a las HH:MM** indica cuándo se hizo ese cálculo. Puede ser anterior a la hora en que usted entró: por ejemplo, si otro usuario abrió el dashboard a las 7:15, usted verá *"Calculado a las 07:15"* aunque entre a las 10:42.

| Fecha de corte | Cuándo se vuelve a calcular solo |
|----------------|----------------------------------|
| **Ayer u otra fecha pasada** | Como máximo **una vez al día**: el cálculo vale hasta el final del día siguiente. |
| **Hoy** | Cada **10 minutos**. |

### Documentos registrados con fecha pasada

Un documento que se registra **con una fecha anterior** (por ejemplo, hoy se registra una compra con fecha de ayer) cambia el inventario de esa fecha. Si la información de esa fecha ya estaba calculada, **ese documento no aparece** en el dashboard hasta que:

- haga clic en **Actualizar**, o
- el cálculo se renueve solo (según la tabla anterior).

Si sabe que se registraron documentos con fecha pasada, haga clic en **Actualizar** antes de revisar las cifras.

### Actualizar

![Actualizando la información](recursos/img/dashboard-gerencial/03-actualizando.png)

1. Haga clic en **Actualizar** (en la banda de arriba).
2. El botón muestra que está trabajando. Mientras tanto sigue viendo la información anterior; si tarda, aparece *"Calculando el inventario al …; puede tardar unos segundos"*.
3. Al terminar, *Calculado a las* muestra la hora nueva y todo se recarga **sin perder** los filtros, la selección de los rankings, la búsqueda ni el orden del detalle.

> ℹ️ Si alguien actualizó esa misma fecha hace **menos de un minuto**, se usa ese cálculo y la hora no cambia. Así, varios clics seguidos no recargan el sistema.

> ℹ️ Esta pantalla **no se actualiza en vivo**: no verá los movimientos nuevos hasta que la información se recalcule. Si mientras navega la información se recalcula (por ejemplo, porque otro usuario hizo clic en Actualizar), los indicadores y los rankings se recargan solos para que todo corresponda al mismo cálculo.

### Cuando nadie ha calculado esa fecha todavía: "Calculando…"

![Calculando el inventario en segundo plano](recursos/img/dashboard-gerencial/10-calculando-asincrono.png)

Si es el **primer usuario del día** que consulta una fecha de corte (por ejemplo, nadie ha entrado todavía y el inventario de ayer aún no está calculado), o hace clic en **Actualizar** y ese cálculo tarda más de lo habitual, el dashboard no lo hace esperar: envía el cálculo a un **proceso en segundo plano** y muestra el aviso:

> ℹ️ *"Calculando el inventario al 28 de septiembre de 2026; te avisamos cuando esté listo"*

Mientras tanto puede:

- **Salir de esta pantalla y seguir trabajando** en cualquier otra parte de OrangeERP; el cálculo sigue corriendo aunque usted no esté mirando el dashboard.
- Esperar en la pantalla: en cuanto el cálculo termina, el dashboard se **recarga solo** con los indicadores, los rankings y el detalle ya listos, sin que tenga que hacer nada.

Cuando el cálculo termina, recibe una **notificación** en la campana:

- Si terminó bien: **"Inventario al {fecha} listo"**. Haga clic en ella para volver al dashboard (que ya mostrará la información calculada).
- Si falló: un aviso de error con el botón **Reintentar**, visible solo para quien pidió el cálculo.

> 💡 Si dos o más personas consultan la misma fecha mientras se está calculando, no se hacen dos cálculos: todas reciben el mismo aviso cuando termina.

### Precálculo nocturno

Todas las noches, entre las **3:00 a. m. y las 5:00 a. m.**, OrangeERP calcula por adelantado el inventario del día anterior de las compañías que tuvieron movimientos en los últimos **30 días**. Así, la mayoría de las veces que usted entra al dashboard en la mañana, la información ya está calculada y la ve de inmediato, sin pasar por el aviso *"Calculando…"*.

> ℹ️ Si el servidor se reinició durante la noche, ese precálculo puede no haberse completado y el dashboard tenga que calcular de nuevo al primer ingreso del día: en ese caso verá el aviso *"Calculando…"* igual que un primer cálculo.

---

## 📊 Indicadores

| Indicador | Qué muestra |
|-----------|-------------|
| **Valor total** | Suma del valor (saldo × costo promedio) de todas las combinaciones con saldo, en pesos sin decimales. |
| **Unidades** | Suma de los saldos. |
| **Bodegas** | Cuántas bodegas tienen saldo. |
| **Referencias** | Cuántas referencias tienen saldo. |

Los indicadores responden a la **fecha de corte** y a la **bodega** del filtro, **no** a la selección de los rankings: al hacer clic en una barra, los indicadores no cambian.

> ℹ️ Si hay **saldos negativos** (se vendió o trasladó más de lo que había registrado), se suman tal cual: restan del valor total y de las unidades.

---

## 📶 Rankings por bodega, grupo y subgrupo

![Rankings por bodega, grupo y subgrupo](recursos/img/dashboard-gerencial/04-rankings.png)

Cada panel muestra una barra por bodega, grupo o subgrupo (*Código - Nombre*), ordenadas de mayor a menor. El largo de la barra es proporcional a la mayor del panel.

- Se ven las **10 primeras**. Con **Ver detalle (+N)** se ven todas; con **Ver menos**, vuelven las 10.
- Una barra con valor **negativo** muestra el signo menos y sin relleno.
- Si un panel no tiene datos para la selección, dice **"Sin datos"**.

### Métrica: Valor $ o Unidades

Con **Valor $** (por defecto) las barras se ordenan por valor; con **Unidades**, por cantidad. Cambiar la métrica es inmediato y conserva la selección.

![Rankings por unidades](recursos/img/dashboard-gerencial/06-metrica-unidades.png)

### Profundizar (*drill-down*)

![Selección de bodega, grupo y subgrupo](recursos/img/dashboard-gerencial/05-drill-down-subgrupo.png)

1. Haga clic en una **bodega**: el panel **Grupo** y el panel **Subgrupo** muestran solo lo de esa bodega, y el detalle se filtra.
2. Haga clic en un **grupo**: el panel **Subgrupo** muestra los subgrupos de ese grupo, y el detalle se filtra.
3. Haga clic en un **subgrupo**: el detalle muestra solo ese subgrupo.

La selección aparece arriba de los paneles como etiquetas, por ejemplo **Bodega: 01 - Bodega principal ✕**.

- Un **segundo clic** en la barra seleccionada la deselecciona.
- La **✕** de una etiqueta quita ese nivel **y los siguientes** (quitar la bodega quita también el grupo y el subgrupo).
- Los subtítulos de cada panel indican qué está mostrando (por ejemplo *Todas las bodegas* o *Seleccione bodega y grupo*).

Profundizar **no recalcula** la información: usa el mismo cálculo (misma hora en *Calculado a las*).

También puede usar el teclado: **Tab** para ir de barra en barra y **Enter** o **Espacio** para seleccionarla.

---

## 📋 Detalle de combinaciones

![Detalle de combinaciones con búsqueda](recursos/img/dashboard-gerencial/07-detalle-busqueda.png)

Una fila por cada **bodega + referencia + variante** con saldo distinto de cero, filtrada por la bodega del filtro y por la selección de los rankings.

| Columna | Qué muestra |
|---------|-------------|
| **Bodega**, **Grupo**, **Subgrupo** | *Código - Nombre*. |
| **Referencia**, **Nombre** | Código y nombre de la referencia. |
| **At. principal**, **At. secundario** | Los atributos de la variante (por ejemplo talla y color). |
| **Saldo** | Existencias a la fecha de corte, con hasta 2 decimales (0,4 se ve como 0,4). |
| **Valor** | Saldo × costo promedio, en pesos. |

- **Buscar**: escriba al menos **2 caracteres**. Encuentra la referencia si su **código contiene** el texto o si **cada palabra** aparece en el nombre, sin importar mayúsculas ni tildes: *"camiseta cuello"* encuentra *"Camiseta básica cuello redondo"*. Si no hay coincidencias, use **Limpiar búsqueda**.
- **Ordenar**: clic en un encabezado (ascendente, y un segundo clic descendente). Los atributos no se ordenan. Por defecto: bodega, grupo, subgrupo y referencia.
- **Paginar**: 20 filas por página (puede elegir 10, 20, 50 o 100).

> 📘 La búsqueda, el orden y la paginación funcionan como en el resto de las tablas: ver [Manejo general de la información](../Generales/manejo-general-informacion.md).

---

## 🔄 Rotación

Al final del dashboard hay un bloque con la **rotación de inventarios** de la compañía: qué tan rápido sale el inventario y cuántos días alcanza. Cubre los **12 meses terminados en la fecha de corte** y sigue la **fecha de corte** y la **bodega** del filtro.

<!-- Capturas pendientes (sin capturar; desde la story Pantallas/Inventario/Dashboard gerencial/Rotación de inventarios; PNG, ancho máximo 800 px, peso máximo 500 KB). Carpeta: v2026/inventarios/recursos/img/dashboard-gerencial/
- 11-rotacion-bloque.png: bloque completo con sus cuatro gráficos (story Calculado).
- 12-rotacion-calculando.png: estado "Calculando la rotación…" (story Calculando).
- 13-rotacion-fallo-parcial.png: fallo parcial con Reintentar rotación (story FalloParcialConReintento).
- 14-rotacion-ver-como-tabla.png: gráfico en "Ver como tabla" (story VerComoTabla).
- 15-rotacion-sin-permiso-informe.png: barras sin enlace y nota (story SinPermisoAlInforme).
-->

### Los gráficos

| Gráfico | Qué muestra | Cómo cambiarlo |
|---------|-------------|----------------|
| **Rotación por grupo** | Una barra por grupo, de mayor a menor. Cada barra trae su texto: días (por ejemplo, *212 días*) o veces (por ejemplo, *3,8 veces*). | Conmutador **DIO (días)** / **Rotación ($)**. |
| **Distribución por clasificación** | Cuántas referencias hay en cada clasificación (Alta, Media, Baja, Sin rotación, Obsoleto) o cuánto valor de inventario tienen. Las barras siguen el orden de la clasificación, no su tamaño. | Conmutador **Referencias** / **Valor $**. |
| **Referencias más lentas y más rápidas** | Las 10 referencias con más días de inventario (**más lentas**) o con menos (**más rápidas**). | Conmutador **Más lentas** / **Más rápidas**. |
| **Tendencia mensual** | Columnas: consumo en $ de cada mes. Línea: inventario en $ al cierre de cada mes. | Use **Gráfico / Ver como tabla**. |

Cada gráfico tiene **Gráfico / Ver como tabla**: la tabla trae los mismos números, con una fila por grupo, clasificación o referencia. Las clasificaciones se leen por su nombre, no solo por color.

> ℹ️ Para cómo se calculan los días de inventario, la rotación y qué cuenta como consumo, vea [Pestaña Rotación de inventarios](maestros/referencias-detalle.md#-pestaña-rotación-de-inventarios) de la ficha de la referencia y el informe [Rotación de inventarios](consultas/rotacion-inventarios.md).

### Encabezado del bloque

| Elemento | Para qué sirve |
|----------|----------------|
| **12 meses terminados el …** | El periodo que se analiza. Termina en la fecha de corte del dashboard. |
| **Rotación calculada a las HH:MM** | La hora en que se calculó. |
| **Ver en el informe de rotación** | Abre el informe [Rotación de inventarios](consultas/rotacion-inventarios.md) con los mismos datos. Solo aparece con permiso sobre ese informe. |

### Cuando la rotación tarda: "Calculando"

La primera vez que se pide la rotación de una fecha de corte, el cálculo puede tardar unos minutos. Mientras tanto:

- Los indicadores y los rankings de arriba se ven normal.
- El bloque muestra **Calculando la rotación…**.
- Cuando termina, le llega un aviso por la **campana** y el bloque se completa solo.

### Si la rotación no se pudo cargar

Si falla, el bloque muestra **No se pudo cargar la rotación** con el botón **Reintentar rotación**. Los indicadores, los rankings y el resto del dashboard siguen funcionando. Si el periodo no tiene consumo ni existencias para la bodega elegida, verá **Sin rotación para mostrar**.

### Ir al informe desde un gráfico

Con permiso sobre el informe [Rotación de inventarios](consultas/rotacion-inventarios.md):

- Haga clic en una **barra** (de grupo, de clasificación o de referencia): el informe se abre filtrado por ese grupo, esa clasificación o esa referencia.
- Haga clic en **Ver en el informe de rotación** del encabezado.

Sin ese permiso, los gráficos se ven igual, pero las barras no abren nada y verá la nota *"Las barras no abren el informe porque no tienes acceso a Rotación de inventarios."*

### Actualizar y los filtros

- **Actualizar** vuelve a calcular también la rotación.
- **Aplicar** (cambio de fecha de corte o de bodega) vuelve a pedir la rotación para ese corte.

En el celular los gráficos se apilan en una columna. Las tablas tienen su propio desplazamiento, sin mover toda la página hacia los lados.

---

## 📈 Evolución del inventario

Debajo de los indicadores aparece el widget **Evolución del inventario**: un histograma con el inventario de **cada fin de mes de los últimos 12 meses**. Cada mes muestra una barra del año en curso y, al lado, la barra del **mismo mes del año anterior**, para ver si el inventario crece o decrece frente al año pasado.

[captura pendiente: Pantallas/Inventario/Dashboard gerencial v2/Histograma · Barras]

- **Medida**: *Valor*, *Unidades*, *Referencias con saldo* o *Variantes*.
- **Agrupar por**: *Total* (toda la compañía o la bodega del filtro), *Bodega*, *Grupo* o *Subgrupo*. Al agrupar aparece **Mostrar**, para elegir un miembro de la lista (*Todos (total)* al inicio). Con cada agrupación, el histograma muestra una serie por bodega, grupo o subgrupo, con su *Código - Nombre*.
- **Forma del gráfico**: puede cambiarla entre barras, barras con línea y línea. La elección se recuerda para su usuario en ese navegador.

El subtítulo recuerda lo que está viendo: *"Últimos 12 meses con el mismo mes del año anterior; el mes del corte es parcial («a la fecha»)"*. El último mes es el de la fecha de corte y **es parcial**: se calcula con los movimientos hasta esa fecha, no con el cierre del mes. Si el mes del año anterior no tiene cierre, esa barra queda como hueco y no se estima.

Sigue la **fecha de corte**, la **bodega** del filtro y la selección de los rankings. Cambiar la medida o la agrupación no vuelve a calcular nada.

### Meses sin cierre

Un mes solo tiene valor si la compañía **cerró** ese período. Un mes sin cierre aparece como **hueco** en el gráfico, nunca como cero ni con un valor estimado, y el dashboard avisa:

> ℹ️ *"1 mes sin cierre: aparece como hueco, sin estimar su valor"* (o *"{n} meses sin cierre…"* si son varios).

[captura pendiente: Pantallas/Inventario/Dashboard gerencial v2/Histograma · PorBodega]

Si la compañía todavía no tiene meses cerrados, el histograma queda vacío con el mensaje *"Aún no hay meses cerrados; el dashboard sigue calculándose completo"*. Los indicadores, los rankings y el detalle siguen funcionando igual.

[captura pendiente: Pantallas/Inventario/Dashboard gerencial v2/Estados · Vacio]

Si la serie no carga, verá *"No se pudo cargar la evolución mensual"* con el botón **Reintentar**. Mientras carga, dice *"Cargando la evolución mensual"*.

---

## ⚖️ Comparativo

Debajo del histograma, el bloque **Comparativo** muestra tres tarjetas con el **valor** (en pesos) y las **unidades** de:

| Tarjeta | Qué compara |
|---------|-------------|
| **Hoy (corte …)** | El inventario de la fecha de corte que está viendo. |
| **Mes anterior (fin …)** | El inventario al fin del mes calendario anterior al mes del corte. |
| **Mismo mes del año anterior (fin …)** | El inventario al fin de ese mismo mes, un año atrás. |

Las comparaciones se anclan a la **fecha de corte** que eligió. Ejemplo (ficticio): con corte el 10 de diciembre de 2026, el *mes anterior* es el cierre del 30 de noviembre de 2026 y el *mismo mes del año anterior* es el cierre del 31 de diciembre de 2025.

[captura pendiente: Pantallas/Inventario/Dashboard gerencial v2/Comparativo · Completo]

Cada tarjeta de referencia trae la **variación** en texto, no solo con color:

- **▲ 3,2 % · sube** (o **▼ … · baja**, o **▬ sin cambio**), con la **diferencia** en pesos (por ejemplo, *Diferencia +$1.250.000*).
- Si el mes de comparación no tenía saldo, la variación en porcentaje es **n/d** y dice *"n/d · el período de comparación no tenía saldo"*.

La tarjeta **Hoy** dice *"Hoy es parcial frente a un mes completo"* cuando la fecha de corte todavía no completa su mes, porque se compara una fecha intermedia contra un mes entero.

### Cuando una tarjeta dice "Sin cierre"

Si el mes de comparación no tiene cierre vigente, esa tarjeta muestra **Sin cierre** y *"Ese mes no tiene cierre vigente"*. Las otras tarjetas se calculan normal. Nunca se muestra cero en su lugar.

[captura pendiente: Pantallas/Inventario/Dashboard gerencial v2/Comparativo · MesAnteriorSinCierre]

Con la base en cero, el porcentaje queda en **n/d** (no se divide entre cero).

---

## 🧭 Origen de las cifras

Cuando la compañía trabaja con el **cálculo desde cierre**, el dashboard le dice **de dónde salen sus cifras** en una línea bajo el título. Las cifras son las mismas en cualquiera de los dos casos; lo que cambia es cómo se obtienen (desde el último cierre, o recorriendo todos los movimientos).

Textos que puede ver:

| Texto | Qué significa |
|-------|---------------|
| **Saldos desde el cierre al *dd/mm/aaaa*** | Las cifras salen del último cierre de período y de los movimientos posteriores a él. |
| **Cifras al día hasta el *dd/mm/aaaa*; hoy se calcula al momento** | Igual, con el cierre al día y el día en curso calculado al momento. |
| **Cifras calculadas al momento** | Las cifras se calculan completas en ese momento. |
| **Cifras calculadas al momento · Preparando el modo rápido: *X* de *Y*** | La compañía se está preparando para usar el cierre; *X* de *Y* pasos están hechos. |
| **Cálculo completo: sin cierre** | No hay un cierre válido para usar, y el dashboard calcula todo. Debajo puede aparecer el motivo (ver tabla siguiente). |

Motivos que pueden aparecer debajo de *Cálculo completo: sin cierre*:

| Motivo | Qué pasa |
|--------|----------|
| *la compañía aún no tiene meses cerrados* | No hay ningún período cerrado para usar. |
| *el último cierre queda muy atrás de la fecha de corte* | El cierre es demasiado antiguo para la fecha que eligió. |
| *la fecha de corte queda fuera de la ventana de los cierres* | La fecha es más antigua que los cierres guardados. |
| *el último cierre fue reabierto y está pendiente de recalcular* | Un cierre se reabrió y todavía no se vuelve a calcular. Pida a quien cierra los períodos que lo recalcule. |

[captura pendiente: Pantallas/Inventario/Dashboard gerencial v2/Frescura · DesdeCierre]

[captura pendiente: Pantallas/Inventario/Dashboard gerencial v2/Frescura · SinCierre]

> ℹ️ Esta línea **solo aparece** en las compañías que usan el cálculo desde cierre. En las demás no hay línea y las cifras son las de siempre.

En la línea *Cifras calculadas al momento* y *Cifras al día hasta…*, el usuario con permiso de **Nivel 1** (SuperUsuario) ve además el enlace **Ver seguimiento**, que lo lleva al seguimiento del cierre. Los demás usuarios no ven el enlace.

---

## ⚠️ Cuándo no hay histograma ni comparativo

El histograma y el comparativo necesitan los cierres de período guardados. Si no están disponibles, el dashboard **sigue funcionando** con el cálculo completo de siempre y lo indica así:

| Situación | Qué ve en el histograma y el comparativo |
|-----------|------------------------------------------|
| La función **no está activada** para la compañía. | Histograma vacío (*"Aún no hay meses cerrados…"*) y tarjetas del comparativo en **Sin cierre**. |
| La compañía **calcula siempre el cálculo completo** (no usa el cierre). | Lo mismo que en el caso anterior. |
| La mejora **aún no está lista en esta instalación**: falta preparar la base de datos. | Lo mismo que en el caso anterior. Avise al administrador del sistema. |

Estas tres situaciones se ven igual en la pantalla. Si aparece **Sin cierre** en todas las tarjetas del comparativo, o el histograma queda vacío de manera permanente, pida al administrador que revise la configuración del cierre de períodos.

---

## 📤 Exportar a Excel

Haga clic en **Exportar** (en la banda de arriba). Se descarga `inventario-gerencial_AAAA-MM-DD.xlsx` (con la fecha de corte), hoja **Detalle**, con **lo que está viendo en el detalle**, completo y no solo la página visible:

- la fecha de corte y la bodega aplicadas,
- la selección de los rankings,
- la búsqueda y el orden del detalle.

El archivo trae el código y el nombre por separado (bodega, grupo, subgrupo, referencia y atributos) y **Saldo**, **Costo unitario** y **Valor** como números, listos para sumar o filtrar en Excel. Usa el mismo cálculo que la pantalla (no recalcula).

Se pueden exportar hasta **50.000 combinaciones**. Si el detalle tiene más, verá:

![Demasiadas combinaciones para exportar](recursos/img/dashboard-gerencial/08-exportar-demasiado.png)

> *"Hay más de 50.000 combinaciones; acota con la bodega o la selección"*

Elija una bodega en el filtro, seleccione una bodega, grupo o subgrupo en los rankings, o busque en el detalle, y exporte de nuevo.

---

## 🔒 Permisos

| Para… | Su perfil necesita |
|-------|--------------------|
| Ver este dashboard | Permiso de **Consultar** sobre **Reportes Gerenciales**, su grupo de reportes y la opción **Inventarios** (además del acceso al módulo Inventarios). Sin ese permiso, verá el [Resumen del módulo](dashboard.md). |
| **Actualizar** | El mismo permiso de consultar. |
| **Evolución del inventario** y **Comparativo** | El mismo permiso de consultar que el dashboard. No necesitan permisos adicionales. |
| **Exportar** | Además, el permiso de **Exportar** sobre la opción **Inventarios** de Reportes Gerenciales. Sin él, el botón **Exportar** no aparece. |
| Abrir el informe de rotación desde las barras o el encabezado del bloque | Además, el permiso de **Consultar** sobre **Rotación de inventarios**. Sin él, las barras no son interactivas. |

El filtro **Bodega** muestra todas las bodegas de la compañía aunque su perfil no tenga acceso a la pantalla de Bodegas.

Si su perfil perdió el permiso, verá **"No tienes acceso a este dashboard"**. Pida al administrador que lo revise.

> 🗂️ Cada consulta (al entrar, al Aplicar, al Actualizar) queda registrada en la bitácora de actividad con el usuario, la fecha de corte y la bodega consultadas.

---

## 🔀 Diferencias con el Reporte Gerencial anterior

Si compara con el reporte **Reportes Gerenciales › Inventarios** de la versión anterior, verá algunas diferencias. Son intencionales:

### El valor usa el costo promedio móvil (cuadra con contabilidad)

El **valor** de cada combinación es **saldo × costo promedio móvil**: cada vez que entra mercancía, el costo se recalcula ponderando **lo que queda en existencia** con lo que entra. Es el mismo costo que:

- se usa para contabilizar el **costo de ventas** de cada venta, y
- muestra la **pestaña Inventario** de cada referencia (ver [Detalle de una referencia](maestros/referencias-detalle.md), pestaña **Inventario**).

El reporte anterior promediaba **todas las compras de la historia**, incluidas las unidades que ya se vendieron. Por eso daba **otro valor** (en general, menor cuando los precios de compra suben) que no cuadraba con la contabilidad.

**Ejemplo (ficticio):** de un producto se compraron 24 unidades a $25.000 y se vendieron 20; quedan 4. Luego entran 5 unidades a $150.000.

| | Cálculo | Costo unitario |
|---|---|---|
| **Este dashboard** (lo que hay en bodega: 4 a $25.000 y 5 a $150.000) | (4 × 25.000 + 5 × 150.000) ÷ 9 | **$94.444,44** |
| **Reporte anterior** (todas las compras, aunque ya se vendieron) | (24 × 25.000 + 5 × 150.000) ÷ 29 | $46.552 |

Además, el costo se muestra con 2 decimales (el reporte anterior lo redondeaba a pesos).

### Entradas cuando el saldo estaba en cero o negativo

Cuando se vende sin existencias registradas (el saldo queda en cero o negativo) y luego entra mercancía, la fórmula del costo promedio de la versión anterior podía dar **costos negativos o absurdos**. En V2026, **si el saldo antes de una entrada es cero o negativo, el costo pasa a ser el de esa entrada**, que es la regla estándar del inventario permanente.

**Ejemplo (ficticio):** se vendieron 3 unidades sin existencias (saldo −3) y luego entran 2 a $260.000. La versión anterior calculaba un costo de −$520.000; V2026 toma $260.000.

> ⚠️ En esos casos (pocos productos, los que tuvieron saldo negativo), el costo de V2026 puede **no coincidir** con el que la versión anterior ya dejó contabilizado en esos movimientos. V2026 no modifica la contabilidad ya registrada. La pestaña Inventario de las referencias usa la misma regla, así que ambas pantallas muestran el mismo costo.

### Otras diferencias

| Tema | Reporte anterior | Este dashboard |
|------|------------------|----------------|
| Fecha al entrar | Hoy (hora del servidor) | **Ayer**, con la fecha de la compañía, y aviso si elige hoy |
| Fechas futuras | Se aceptaban | No se pueden elegir |
| Clic en un subgrupo | No hacía nada | Filtra el detalle |
| Saldos con decimales | Se veían como 0 | Se ven con hasta 2 decimales |
| Bodegas de otra compañía | Podían aparecer | Solo las de la compañía |
| Existencias | Podían faltar algunas, según cortes guardados que no estaban al día | Se calculan con todos los movimientos hasta la fecha de corte |
| Exportar | No existía | Excel del detalle, hasta 50.000 combinaciones |
| Imprimir | — | No disponible |

---

## ❓ Preguntas frecuentes

**¿Por qué no veo un documento que acabo de registrar?**
Si el documento es de **hoy**, elija la fecha de hoy y haga clic en **Actualizar**. Si tiene **fecha pasada** (dentro del corte que está viendo), haga clic en **Actualizar**: el cálculo guardado no lo incluía. Ver *Documentos registrados con fecha pasada* más arriba.

**¿Por qué el último mes del histograma dice que es parcial?**
Porque es el mes de la fecha de corte y se calcula con los movimientos hasta esa fecha. No es el cierre del mes: los meses cerrados son los que muestran la cifra del cierre.

**Veo "Sin cierre" en una tarjeta del comparativo. ¿Está mal?**
No. Ese mes de comparación no tiene un período cerrado válido. Las otras tarjetas se calculan normal. Si el cierre existe, pida al administrador que revise el cierre del período.

**¿Por qué el histograma tiene huecos?**
Porque un mes sin cierre no se estima. Aparece como hueco y el aviso indica cuántos meses están en esa condición.

**No veo la línea de "Origen de las cifras".**
Esa línea solo aparece en las compañías que usan el cálculo desde cierre. En las demás, las cifras son las de siempre.

**¿Por qué "Calculado a las" muestra una hora anterior a la que entré?**
Porque usa el cálculo que ya estaba hecho para esa fecha (quizá lo pidió otro usuario). Si necesita lo más reciente, haga clic en **Actualizar**.

**Hice clic en Actualizar y la hora no cambió.**
Alguien acababa de recalcular esa fecha hace menos de un minuto; se usó ese cálculo.

**La carga tarda y dice "Calculando el inventario…".**
Es el primer cálculo de esa fecha. Puede tardar unos segundos; las siguientes consultas de esa fecha son inmediatas.

**Veo "Calculando…; te avisamos cuando esté listo": ¿tengo que esperar en la pantalla?**
No. Puede salir y seguir trabajando; cuando el cálculo termine le llega una notificación por la campana ("Inventario al {fecha} listo"). Si se queda en la pantalla, se recarga sola al terminar. Ver *Cuando nadie ha calculado esa fecha todavía* más arriba.

**¿Por qué el valor no coincide con el reporte gerencial anterior?**
Porque este dashboard usa el costo promedio móvil, el mismo de la contabilidad y de la pestaña Inventario de las referencias. Ver *Diferencias con el Reporte Gerencial anterior* más arriba.

**Al hacer clic en una bodega, los indicadores no cambian.**
Es así a propósito: los indicadores responden a los filtros (fecha y bodega). Para ver los indicadores de una sola bodega, elíjala en el filtro **Bodega** y haga clic en **Aplicar**.

**No veo el botón Exportar.**
Su perfil no tiene el permiso de exportar sobre el reporte gerencial de Inventarios.

**Una sección dice "No se pudo cargar esta sección."**
Haga clic en **Reintentar** dentro de esa sección; el resto del dashboard sigue funcionando. Si todo el dashboard muestra *"No se pudo cargar el dashboard"*, use **Reintentar**.
