[Regresar a Producción](readme.md)

---

# Inicio de Producción (Dashboard)

*[Captura pendiente: Inicio en cinco bandas (01-inicio-bandas)]*

---

## Descripción

El **Inicio** es la primera pantalla de **Producción**. Muestra **cómo va la planta ahora** y está ordenado por preguntas, de arriba abajo:

1. **¿Qué requiere atención ya?**
2. **¿Cómo vamos?**
3. **¿Dónde está el trabajo?**
4. **¿Quién tiene espacio?**
5. **¿Cómo evoluciona?**

Lo urgente va primero. Todos los datos se leen de las órdenes de producción vigentes y de la capacidad de sus talleres y áreas. Cada cifra muestra cuándo se actualizó por última vez.

Desde el Inicio puede:

- Ver los indicadores y los paneles.
- Pulsar **Ver detalle** para abrir la pantalla con más información.
- Ver la **capacidad** de cada taller o área.
- Ver la **tendencia mensual** en una vista ampliada.
- Abrir el **modo monitor** para mostrar el Inicio en una pantalla de planta.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. Se abre el **Inicio**. Es la primera pantalla del módulo.

---

## Permisos

Cada panel se alimenta de una opción de Producción. **Un panel sin permiso no se muestra**, y el resto del Inicio se ve igual.

| Panel | Permiso necesario |
|-------|-------------------|
| Indicadores, Entregas, Cumplimiento, En proceso por operación y OP más atrasadas | **Consultar** en **Estados de las órdenes** |
| Alertas | **Consultar** en **Órdenes de producción** y en **Estados de las órdenes** |
| Producción | **Consultar** en **Movimientos de producción** |
| Carga por responsable | **Consultar** en **Gantt de producción** |
| ¿Quién puede recibir más trabajo? (mapa, vista Esta semana y capacidad por responsable) | **Consultar** en **Capacidad de terceros y planta** |
| Tendencia mensual | **Consultar** en **Movimientos de producción** o en **Estados de las órdenes** (cada serie según su opción) |

Si su perfil no tiene permiso para ninguna de esas opciones, verá: «Sin acceso a los paneles».

Sin el permiso de **Capacidad de terceros y planta**, la carga por responsable se ve **sin porcentaje de ocupado**, y no aparecen las alertas de capacidad.

---

## Las cinco bandas

En pantallas anchas, cada banda muestra dos paneles uno al lado del otro. En pantallas más angostas, los paneles se apilan en una sola columna, en el mismo orden. Si falta el permiso de un panel, su vecino ocupa todo el ancho.

### 1. ¿Qué requiere atención ya?

- **Alertas**: tres avisos con cifra grande: OP sin movimiento hace más de 7 días, OP congeladas con saldo, y observaciones críticas o altas de los últimos 7 días. Si no hay casos, verá «Sin alertas».
- **OP más atrasadas**: las órdenes con más días de retraso, con sus días de atraso (por ejemplo, «+5 días») y su saldo.

Cuando una tarjeta tiene casos pendientes, lleva una línea de color a la izquierda: roja si hay casos críticos o vencidos, ámbar si hay casos en espera.

### 2. ¿Cómo vamos?

- **Entregas**: las OP vigentes por semáforo: **Vencidas**, **Próximas (≤ 3 días)** y **A tiempo**.
- **Cumplimiento de entrega**: dos medidores, de **30 días** y de **90 días**, con el porcentaje de OP entregadas a tiempo. Se cuenta según la **fecha estimada de entrega** de cada OP. Sin entregas en la ventana, verá «Sin entregas en la ventana».

### 3. ¿Dónde está el trabajo?

- **En proceso por operación**: una barra por operación, con su color y su ícono, sus unidades, sus lotes y la antigüedad promedio.
- **Producción**: unidades terminadas hoy y en la semana, comparadas con el periodo anterior («Sube N %», «Baja N %» o «Igual»). También muestra los traslados de hoy y una tendencia de los últimos 14 días hábiles.

Producción cuenta las **entradas en la última operación** de cada orden: es lo que ya terminó el proceso.

### 4. ¿Quién tiene espacio?

- **Carga por responsable**: los responsables con más unidades en proceso. Cada barra muestra su peor semáforo. Si una asignación no tiene responsable, aparece **Sin responsable**.
- **¿Quién puede recibir más trabajo?**: el mapa de ocupación de las próximas 8 semanas, descrito abajo.

### 5. ¿Cómo evoluciona?

- **Tendencia mensual**: la tendencia de los últimos meses. Pulse **Ver detalle** para abrir la [vista mensual ampliada](#vista-mensual-ampliada).

---

## Ver detalle y Ver como tabla

Cada panel tiene dos botones en su cabecera:

- **Ver como tabla**: muestra las cifras exactas en una tabla. Úselo cuando necesite los números. Con **Ver como gráfico** vuelve al dibujo.
- **Ver detalle**: abre la pantalla donde se trabaja con esa información. Se abre **en otra pestaña**.

| Panel | Ver detalle abre |
|-------|------------------|
| Entregas y OP más atrasadas | [Estado de las Órdenes de Producción](consultas/estados-orden-produccion.md) |
| En proceso por operación | [Trazabilidad](consultas/trazabilidad-orden-produccion.md) |
| Capacidad utilizada | [Capacidad de terceros y planta](capacidad-terceros.md) |
| Tendencia mensual | La vista mensual ampliada |

La carga por responsable no tiene **Ver detalle**. Su información de capacidad está en **Capacidad utilizada** y en **Capacidad de terceros y planta**.

---

## Indicadores

Cuatro cifras arriba de la pantalla, siempre visibles:

| Indicador | Qué mide |
|-----------|----------|
| **OP activas** | Órdenes vigentes hoy. |
| **Unidades en proceso** | Cantidad que está en proceso, y en cuántos lotes. |
| **Vencidas** | Órdenes vigentes con la entrega vencida. Muestra su porcentaje sobre las vigentes y cuántas están próximas. |
| **Producción de hoy** | Unidades terminadas hoy, comparadas con el mismo día de la semana anterior. |

**OP vigente** es una orden activa a la fecha de hoy.

---

## ¿Quién puede recibir más trabajo?

*[Captura pendiente: mapa de ocupación de las próximas 8 semanas (01-mapa-8-semanas)]*

Este panel aparece solo si tiene permiso para consultar **Capacidad de terceros y planta**. Responde a una pregunta: **¿a quién le puedo mandar trabajo?**

Arriba verá una frase con la respuesta, por ejemplo: «2 responsables están llenos esta semana.», «Nadie está lleno hoy, pero 3 se llenan en las próximas semanas.» o «Todos tienen espacio en las próximas 8 semanas.». Debajo está el mapa de ocupación.

Con el control **Esta semana | Próximas 8 semanas** elige la vista. La vista que se abre primero es **Próximas 8 semanas**.

### Próximas 8 semanas (mapa de ocupación)

Así se lee el mapa:

- **Cada fila es un responsable**: un taller externo o un área de la planta. Los más ocupados quedan arriba.
- **Cada columna es una semana**, con la fecha de su lunes (por ejemplo, «7 dic»). La semana actual dice **Esta semana** y está resaltada.
- **Cada casilla** muestra el estado, el porcentaje de la capacidad de esa semana que ya está asignado y un ícono. Por ejemplo: «Lleno · 118 %».
- A la izquierda de cada fila, una frase resume lo que pasa con ese responsable: «Lleno hasta el 20 dic», «Se llena el 7 dic», «Casi lleno desde el 14 dic», «Libre hoy» o «Libre las 8 semanas».

Los estados:

| Estado | Cuándo aparece |
|--------|----------------|
| **Libre** | Menos del límite de Casi lleno (80 % si su compañía no lo cambió). |
| **Casi lleno** | Desde el límite de Casi lleno (80 %) y menos del de Lleno. |
| **Lleno** | Desde el límite de Lleno (100 %). |
| **Sin capacidad cargada** | El responsable no tiene capacidad vigente para esa semana. |
| **No trabaja** | Esa semana no tiene días hábiles para ese responsable. |
| **Por orden de llegada** | Ese responsable se asigna por orden de llegada: no se mide por semanas. Su fila muestra el texto «Por orden de llegada: no se mide por semanas». |

Cada estado tiene su ícono y su trama, además del texto: no depende solo del color. Los límites son los umbrales de su compañía; 80 % y 100 % son los valores de partida (vea [Umbrales de las alertas](capacidad-terceros.md#umbrales-de-las-alertas)).

**Ver el detalle de una casilla:** pase el cursor sobre ella, tóquela o muévase con las flechas del teclado. Debajo del mapa aparece el detalle, por ejemplo: «Taller Uno · semana del 7 dic: Lleno, 118 % ocupado.»

**Ver como tabla:** pulse **Ver como tabla** para ver lo mismo en una tabla, con el estado escrito en cada celda. Pulse **Ver como mapa** para volver al mapa.

**Más responsables:**

- El panel muestra los **10** responsables más ocupados.
- Si hay más con capacidad, pulse **Ver los N con capacidad**. Se abre una lista con hasta **50** responsables, los más ocupados primero. Dentro puede buscar por nombre o marcar **Solo los que se llenan**.

**Responsables sin capacidad:** no tienen casillas. Aparecen al pie como «N sin capacidad cargada». Pulse **Ver cuáles** para abrir [Capacidad de terceros y planta](capacidad-terceros.md) con el filtro de los que no tienen capacidad.

Qué ve el panel en cada caso:

| Estado | Qué ve |
|--------|--------|
| Cargando | Un esqueleto gris con el lugar del panel reservado, para que la pantalla no salte. |
| Vacío | «Aún no hay capacidad cargada.». Si tiene permiso para crear capacidad, aparece el botón **Ir a cargar capacidad**. |
| Error | «No se pudo cargar este panel» con el botón **Reintentar**. Los demás paneles siguen disponibles. |
| Sin permiso de Capacidad | El panel no aparece y el panel vecino ocupa todo el ancho. |
| Servicio de capacidad no disponible | El panel se oculta del todo y el Inicio queda como si no existiera. Cuando el servicio vuelve, el panel reaparece. |

### Esta semana

Muestra cuánto de la capacidad de la planta está ocupado hoy, en tres partes:

- **Medidor de la compañía**: el porcentaje de uso de toda la capacidad. Es verde mientras está por debajo del límite de Casi lleno, ámbar desde ese límite y rojo desde el de Lleno (80 % y 100 % si su compañía no los cambió). Debajo dice cuántos recursos tienen capacidad y cuántos no tienen definida.
- **Desglose**: compañía, planta y terceros, cada uno con su barra. Las marcas de los límites de Casi lleno y de Lleno le ayudan a ver el estado.
- **Referencia**: cuántos puntos subió o bajó frente a la semana anterior. Si todavía no hay datos de la semana anterior, verá «Sin referencia de la semana anterior.».

Si todavía no hay capacidad definida, verá: «Aún no hay capacidad definida: créala en Maestros › Capacidad de terceros y planta.».

Las alertas de capacidad (Lleno, liberación después de la entrega y carga sin capacidad) aparecen en **Alertas** y en la carga por responsable. Cada una dice qué pasa, cuánto y qué hacer, y tiene el enlace **Ver el recurso**. Si no hay ningún recurso en alerta, verá «Ningún recurso en alerta.».

Vea el manual de [Capacidad de terceros y planta](capacidad-terceros.md) para entender el ocupado y los estados.

### Carga por recurso

Con el permiso de capacidad, cada responsable muestra su **ocupado por recurso**: una barra, por ejemplo «12 días de carga · libera el 09/12/26», y sus alertas.

---

## Vista mensual ampliada

*[Captura pendiente: vista mensual ampliada (06-vista-mensual)]*

Desde **Tendencia mensual**, pulse **Ver detalle**. La vista mensual se abre en otra pestaña y muestra la tendencia mes a mes:

- **Unidades terminadas por mes**, frente al mismo mes del año anterior.
- **Porcentaje de cumplimiento a tiempo por mes**, con el número de entregas de cada mes (**n**).
- **Entradas y salidas**: OP iniciadas, OP entregadas y el neto entre ambas.
- **Cuadro mensual**: una fila por mes, con las cifras de cada serie.

### Filtros

- **Rango**: 6, 12 o 24 meses.
- **Operación** y **Responsable**: para ver solo una parte de la planta.
- Los filtros se pueden plegar con su flecha. El resumen de los filtros queda visible, por ejemplo: «Últimos 12 meses · Operación: todas · Responsable: todos».

### Lo que debe saber al leer el mes

- El **mes en curso** aparece con una trama, un borde discontinuo y un asterisco. Dice **a la fecha**: sus cifras llegan hasta hoy, no al cierre del mes.
- Un mes con **menos de 10 entregas** lleva la etiqueta **muestra baja**. Con pocas entregas, el porcentaje puede cambiar mucho de un mes a otro.
- El cumplimiento se cuenta con la **fecha estimada de entrega** de cada OP.

### Exportar a Excel

El botón **Exportar a Excel** solo está en la vista mensual, y solo con permiso para exportar. Descarga el cuadro mensual con la fecha de generación.

### Permisos de la vista mensual

Cada serie se muestra según su opción:

- Unidades terminadas, y entradas y salidas: **Consultar** en **Movimientos de producción**.
- Cumplimiento, comparativos por operación y por responsable: **Consultar** en **Estados de las órdenes**.
- Ocupación mensual (M8): **Consultar** en **Estados de las órdenes** y en **Capacidad de terceros y planta**. Sin los dos permisos, la sección no aparece.

Una serie sin permiso no aparece. Si no tiene permiso para ninguna serie, verá: «Sin acceso a los indicadores mensuales».

---

## Ocupación mensual (M8)

*[Captura pendiente: ocupación mensual M8 con sus líneas de Casi lleno y Lleno (06-m8-ocupacion)]*

En la vista mensual ampliada, debajo de los demás indicadores, aparece **¿Qué tan ocupados estuvieron los responsables cada mes?** (indicador M8). Muestra, mes a mes, el porcentaje promedio de la capacidad de la planta que estuvo ocupado.

- **Una barra por mes.** Dos líneas de referencia la ayudan a leer: **Casi lleno** y **Lleno**, cada una con su porcentaje (los umbrales de su compañía; 80 % y 100 % si no los cambió). Una barra por encima de la línea de Lleno es un mes lleno.
- **La frase de arriba** dice cuál fue el mes más ocupado, por ejemplo: «Octubre fue el mes más ocupado: 95 %.». Si el mes en curso ya tiene datos, también dice cómo va: «Noviembre va en 93 % a la fecha. Son cifras aproximadas.».
- **Meses pasados** llevan la etiqueta **aprox.**: son cifras aproximadas.
- **Mes en curso** lleva la etiqueta **a la fecha**, con trama y borde discontinuo. Sus cifras llegan hasta hoy, no al cierre del mes.
- **Meses sin capacidad vigente** no aparecen.
- **Primeros meses:** pueden salir más bajos que lo real. Llevan un aviso, porque hay menos registros.
- **Lectores de pantalla:** cada barra se anuncia con su estado y el número de responsables medidos.
- **Detalle:** pase el cursor sobre un mes o tóquelo. Verá, por ejemplo: «Octubre: Casi lleno, 95 % ocupado en promedio, con 14 responsables medidos. Cifra aproximada.».
- **Ver como tabla:** muestra Mes, Ocupado, Estado, Responsables medidos y el dato (aprox., a la fecha o puede estar por debajo de lo real).

**Límites de esta cifra.** Siempre están visibles debajo del gráfico:

- Es una cifra **aproximada**, calculada hacia atrás.
- Usa la **capacidad de hoy** para todos los meses, y el **rendimiento general** de la compañía.
- Solo se calcula con los **últimos 12 meses** de historial.
- Solo cuenta a algunos responsables: por ejemplo, «Solo cuenta 14 de 116 responsables».
- Los primeros meses salen más bajos de lo real, porque hay menos registros.

Si todavía no hay capacidad cargada, verá: «Aún no hay capacidad cargada.» con la explicación de cómo cargarla.

---

## Actualización en tiempo real

El Inicio se actualiza solo. Arriba verá **Actualizado hace N s** (o **Actualizado hace N min**): el tiempo desde el último dato recibido.

El **indicador de conexión** muestra el estado de la conexión: **Conectado**, **Reconectando…**, **Sin conexión** o **Desconectado**.

Si se pierde la conexión, aparece el aviso: «Sin conexión: se muestran los últimos datos recibidos.». Los paneles conservan los últimos datos hasta que vuelva la conexión. Si un panel no puede cargar, verá «No se pudo cargar este panel» con el botón **Reintentar**, y los demás siguen disponibles.

![Inicio sin conexión, con el aviso y los últimos datos](recursos/img/dashboard/02-sin-conexion.png)

---

## Modo monitor (pantalla de planta)

El **modo monitor** muestra el Inicio a pantalla completa, sin menús, para una pantalla de planta. Se abre con el botón **Modo monitor** del Inicio, o con la dirección del monitor de su compañía (`…/produccion/monitor`).

![Modo monitor con los paneles de planta a pantalla completa](recursos/img/dashboard/03-monitor.png)

*[Captura pendiente: modo monitor con el panel de capacidad (08-monitor-capacidad)]*

### Qué se ve en el monitor

- Los indicadores quedan **fijos** arriba.
- Los paneles **rotan** en el orden de las bandas: alertas, OP atrasadas, entregas, cumplimiento, operaciones, producción, responsables, capacidad y las dos diapositivas mensuales.
- Cada diapositiva muestra **un solo panel grande**. La diapositiva de capacidad solo aparece con su permiso.
- En la diapositiva **¿Quién puede recibir más trabajo?** el mapa muestra los 7 responsables más ocupados y la fila «Por orden de llegada». No tiene **Ver como tabla**, ni detalle al pasar el cursor, ni la lista completa: eso está en el Inicio. Las letras son grandes para verse desde lejos.
- Las diapositivas mensuales muestran un gráfico grande, sin selectores ni **Ver detalle**.

### Parámetros de la dirección

Puede ajustar el monitor con parámetros al final de la dirección. Un valor no válido se ignora y se usa el valor por defecto.

| Parámetro | Valores | Qué hace |
|-----------|---------|----------|
| `panel` | `entregas`, `operaciones`, `capacidad`, `responsables`, `produccion`, `cumplimiento`, `mensual`, `mensual-cumplimiento` o `alertas` | Muestra un solo panel, a pantalla completa. |
| `rotar` | `0` o de `5` a `3600` (segundos) | Rota entre paneles cada N segundos. `0` = sin rotación. |
| `topn` | de `1` a `50` (por defecto `8` en el monitor) | Cantidad de filas del Top (por ejemplo, responsables). |
| `tema` | `oscuro` o `claro` | Tema de color. El oscuro es el de por defecto. |
| `res` | `1080p` o `4k` | Escala para la resolución de la pantalla. Si no se indica, se elige según el ancho de la pantalla. |
| `deriva` | de `0` a `10` (píxeles) | Mueve la pantalla unos píxeles para reducir la marca que deja una imagen fija en televisores. |

Ejemplo:

`https://<su-dominio>/c/<id-de-la-compañía>/produccion/monitor?rotar=30&topn=8&tema=oscuro`

### Rotación

La **rotación entre paneles está apagada por defecto**: el monitor muestra un panel fijo hasta que se active.

- Para activarla, pulse **Activar rotación** en la barra del monitor. Para detenerla, pulse **Detener rotación**.
- Para que arranque activada, use `?rotar=<segundos>`, por ejemplo `?rotar=30`.
- Con `?panel=<nombre>` se fija un solo panel y no hay rotación.

### Salir del monitor

Pulse **Salir del modo monitor** o la tecla **Esc** para volver al Inicio normal.

### Proteger la pantalla

El botón **Proteger pantalla** pide al navegador que no apague la pantalla mientras el monitor está abierto. Si el navegador no lo permite, verá el aviso: «Configure el sistema para que no apague la pantalla.». En ese caso, configure el equipo para que no se suspenda ni apague la pantalla (ver la sección siguiente). Para quitar la protección, use **Quitar protección de pantalla**.

### Monitor desconectado

Si la sesión del monitor termina, verá la pantalla **Monitor desconectado**, con el texto: «La sesión de este monitor terminó. Un operador debe iniciar sesión de nuevo para continuar.». Pulse **Iniciar sesión** para volver a entrar.

### Usuario del monitor y cierre de sesión: próximamente

> **Próximamente.** Un **usuario dedicado al monitor** y el **cierre de sesión por inactividad** todavía **no están activos**. Los configura el administrador de la compañía cuando se activen. Mientras tanto, el monitor se abre con la sesión de un usuario de la compañía.

---

## Montar el monitor en un televisor

Esta sección describe una instalación típica con un equipo pequeño conectado al televisor. La configuración del equipo la hace el área de TI de su compañía.

1. Use un **mini PC** (o un equipo similar) conectado al televisor por HDMI.
2. Instale el navegador **Chromium** y ábralo en **modo kiosko**, con la dirección del monitor. Por ejemplo: `chromium --kiosk "https://<su-dominio>/c/<id-de-la-compañía>/produccion/monitor?rotar=30&tema=oscuro"`.
3. Inicie sesión con un usuario de la compañía que tenga permiso para ver los paneles.
4. Configure el sistema para que **no se suspenda ni apague la pantalla**, y que **arranque** el navegador al encender el equipo.
5. Verifique que los paneles se actualizan y que el indicador de conexión está en **Conectado**.

**Smart TV:** los televisores con navegador propio no están cubiertos por esta guía.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «Sin acceso a los paneles» | Pida acceso a las opciones de Producción que alimentan los paneles. |
| «Sin acceso a los indicadores mensuales» | Pida acceso a Movimientos de producción o a Estados de las órdenes. |
| «No se pudo cargar este panel» | Los demás paneles siguen disponibles. Pulse **Reintentar**. |
| «Sin conexión: se muestran los últimos datos recibidos.» | Revise su conexión. Los datos son los últimos recibidos. |
| «Aún no hay capacidad definida…» | Cree la capacidad de sus talleres en [Capacidad de terceros y planta](capacidad-terceros.md). |
| «Aún no hay capacidad cargada.» | Cargue la capacidad de sus responsables en [Capacidad de terceros y planta](capacidad-terceros.md). Con permiso para crear, el botón **Ir a cargar capacidad** lo lleva allí. |
| «N sin capacidad cargada» | Esos responsables no tienen capacidad vigente. Pulse **Ver cuáles** para revisarlos. |
| «No pudimos calcular el espacio de los responsables.» | Pulse **Reintentar**. Los demás paneles siguen disponibles. |
| «Sin referencia de la semana anterior.» | Es normal al empezar. La referencia aparece cuando hay datos de la semana anterior. |
| «Configure el sistema para que no apague la pantalla.» | Configure el equipo para que no se suspenda. |
| «Monitor desconectado» | Pulse **Iniciar sesión**. |

---

## Preguntas frecuentes

### ¿Por qué no veo un panel?

Porque su perfil no tiene **Consultar** en la opción que lo alimenta. Pida a su administrador acceso a esa opción.

### ¿Por qué no veo la capacidad?

Porque su perfil no tiene **Consultar** en **Capacidad de terceros y planta**. Sin ese permiso, la carga por responsable se ve sin porcentaje.

### ¿Qué significa «vigente hoy»?

Una OP activa a la fecha de hoy. Las órdenes congeladas o canceladas no son vigentes.

### ¿Por qué el semáforo del Inicio no coincide con el del Estado?

El Inicio y el Gantt usan el semáforo de entrega en días. El Estado muestra el **avance** en porcentaje con su propio semáforo. Son dos medidas distintas de la misma orden.

### ¿Por qué la producción de hoy dice «Sin dato»?

Porque todavía no hay unidades terminadas para comparar. Vuelva a mirar más tarde, o consulte la [Trazabilidad](consultas/trazabilidad-orden-produccion.md) de la orden.

### ¿Por qué un mes dice «muestra baja»?

Porque tuvo menos de 10 entregas. Su porcentaje de cumplimiento no es tan estable como el de un mes con más entregas.

### ¿Por qué un responsable sale como «Por orden de llegada»?

Porque se asigna por orden de llegada, no por semanas de capacidad. Por eso no tiene porcentaje ni casillas por semana.

### ¿Por qué los meses pasados dicen «aprox.»?

Porque la ocupación mensual se calcula hacia atrás, con la capacidad de hoy y el rendimiento general. Es una cifra para ver la tendencia, no un cierre contable. Vea los límites en [Ocupación mensual (M8)](#ocupación-mensual-m8).

### ¿Por qué no veo el panel de quién puede recibir más trabajo?

Porque su perfil no tiene **Consultar** en **Capacidad de terceros y planta**. Sin ese permiso, el panel no aparece.

---

[Regresar a Producción](readme.md)
