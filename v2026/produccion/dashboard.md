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
4. **¿Quién y cuánta capacidad?**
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
| Capacidad utilizada y capacidad por recurso | **Consultar** en **Capacidad de terceros y planta** |
| Tendencia mensual | **Consultar** en **Movimientos de producción** o en **Estados de las órdenes** (cada serie según su opción) |

Si su perfil no tiene permiso para ninguna de esas opciones, verá: «Sin acceso a los paneles».

Sin el permiso de **Capacidad de terceros y planta**, la carga por responsable se ve **sin porcentaje de utilización**, y no aparecen las alertas de capacidad.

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

### 4. ¿Quién y cuánta capacidad?

- **Carga por responsable**: los responsables con más unidades en proceso. Cada barra muestra su peor semáforo. Si una asignación no tiene responsable, aparece **Sin responsable**.
- **Capacidad utilizada**: el panel de capacidad, descrito abajo.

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

## Capacidad utilizada

*[Captura pendiente: panel Capacidad utilizada (04-capacidad-utilizada)]*

Este panel aparece solo si tiene permiso para consultar **Capacidad de terceros y planta**. Muestra qué tan cargada está la capacidad de su planta, en tres partes:

- **Medidor de la compañía**: el porcentaje de uso de toda la capacidad. Es verde mientras está por debajo del 80 %, ámbar desde el 80 % y rojo desde el 100 %. Debajo dice cuántos recursos tienen capacidad y cuántos no tienen definida.
- **Desglose**: compañía, planta y terceros, cada uno con su barra. Las marcas de 80 % y 100 % le ayudan a ver el estado.
- **Referencia**: cuántos puntos subió o bajó frente a la semana anterior. Si todavía no hay datos de la semana anterior, verá «Sin referencia de la semana anterior.».

Pulse **Ver la capacidad de cada recurso** para abrir [Capacidad de terceros y planta](capacidad-terceros.md).

Si todavía no hay capacidad definida, verá: «Aún no hay capacidad definida: créala en Maestros › Capacidad de terceros y planta.».

Las alertas de capacidad (sobrecarga, liberación después de la entrega y carga sin capacidad) aparecen en **Alertas** y en la carga por responsable. Cada una dice qué pasa, cuánto y qué hacer, y tiene el enlace **Ver el recurso**. Si no hay ningún recurso en alerta, verá «Ningún recurso en alerta.».

Vea el manual de [Capacidad de terceros y planta](capacidad-terceros.md) para entender la utilización y los estados.

### Carga por recurso

Con el permiso de capacidad, cada responsable muestra su **utilización por recurso**: una barra, por ejemplo «12 días de carga · libera el 09/12/26», y sus alertas.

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

Una serie sin permiso no aparece. Si no tiene permiso para ninguna serie, verá: «Sin acceso a los indicadores mensuales».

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

---

[Regresar a Producción](readme.md)
