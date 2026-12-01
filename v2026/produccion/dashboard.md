[Regresar a Producción](readme.md)

---

# Inicio de Producción (Dashboard)

![Inicio de Producción con sus paneles de indicadores, entregas y operaciones](recursos/img/dashboard/01-inicio.png)

---

## Descripción

El **Inicio** es la primera pantalla de **Producción**: muestra **cómo va la planta ahora**, con las entregas, el saldo en proceso, la carga por responsable, la producción del día y las alertas.

Todos los datos se leen de las órdenes de producción vigentes. Cada panel puede mostrarse como gráfico o como tabla, y cada cifra lleva su fecha de actualización.

Desde el Inicio puede:

- Ver los indicadores y los ocho paneles.
- Pulsar una operación o una OP atrasada para abrir su detalle.
- Abrir el **modo monitor** para mostrar el Inicio en una pantalla de planta.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. Se abre el **Inicio**. Es la primera pantalla del módulo.

---

## Permisos

Cada panel se alimenta de una opción de Producción: **Estados**, **Gantt**, **Movimientos de producción** u **Órdenes de producción**. **Un panel sin permiso no se muestra.** Si su perfil no tiene **Consultar** en ninguna de esas opciones, verá: «Sin acceso a los paneles», con la indicación de pedir acceso a Estados, Gantt, Movimientos de producción u Órdenes de producción.

---

## Los ocho paneles

### 1. Indicadores

Cuatro cifras arriba de la pantalla:

| Indicador | Qué mide |
|-----------|----------|
| **OP activas** | Órdenes activas hoy (**vigentes hoy**). |
| **Unidades en proceso** | Cantidad que está en proceso, y en cuántos lotes. |
| **Vencidas** | Órdenes vigentes con la entrega vencida. Muestra su porcentaje sobre las vigentes y cuántas están próximas. |
| **Producción de hoy** | Unidades terminadas hoy, comparadas con el mismo día de la semana anterior. |

**OP vigente** es una orden activa a la fecha de hoy.

### 2. Entregas

Muestra las **OP vigentes** por su semáforo de entrega:

- **Vencidas**: la fecha de entrega ya pasó.
- **Próximas (≤ 3 días)**: faltan 3 días o menos.
- **A tiempo**: van en plazo.

El semáforo es el mismo del [Gantt](consultas/gantt.md): se calcula con los días que faltan para la entrega. Si no hay OP vigentes, verá «No hay OP vigentes».

### 3. En proceso por operación

Una fila por operación, con sus **unidades** y sus **lotes**, la **antigüedad promedio** en días y su semáforo. Pulse la operación para abrirla en [Estado de las Órdenes de Producción](consultas/estados-orden-produccion.md). Ese enlace se abre en otra pestaña.

### 4. Carga por responsable

Muestra el **Top** de responsables por unidades en proceso, con su número de OP y su semáforo de peor caso. Si una asignación no tiene responsable, aparece **Sin responsable**.

### 5. OP más atrasadas

Las órdenes con más días de retraso, con su código, su referencia, su saldo y sus días de atraso (por ejemplo, «+5 días»). Pulse el botón **Ver la trazabilidad de la OP** de una fila para abrirla en la [Trazabilidad](consultas/trazabilidad-orden-produccion.md), en otra pestaña.

### 6. Producción

Muestra las unidades terminadas por día:

- **Hoy**, **Ayer**, **Esta semana** y **Semana anterior**, con su variación: «Sube N %», «Baja N %» o «Igual». Si no hay dato, verá «Sin dato».
- **Traslados registrados hoy**.
- Una **tendencia de los últimos 14 días hábiles**.

Producción cuenta las **entradas en la última operación** de cada orden: es lo que ya terminó el proceso.

### 7. Cumplimiento de entrega

Muestra qué porcentaje de las OP que debían entregarse en el período se entregó **a tiempo**. Hay dos ventanas: **30 días** y **90 días**. Se cuenta según la **fecha estimada de entrega** de cada OP, no según la fecha de la orden.

Ejemplo de lectura: «A tiempo de N entregadas», para la ventana elegida.

### 8. Alertas

Muestra las órdenes que requieren atención:

| Alerta | Qué significa |
|--------|---------------|
| **OP sin movimiento (7 días)** | Órdenes sin ningún movimiento de producción desde hace más de 7 días. |
| **OP congeladas con saldo** | Órdenes congeladas que todavía tienen cantidad por producir. |
| **Observaciones críticas o altas (7 días)** | Órdenes con observaciones de relevancia **Crítica** o **Alta** en los últimos 7 días. |

Si no hay alertas, verá «Sin alertas». Pulse la alerta de una OP para abrir su trazabilidad.

La alerta **Sobrecarga futura de terceros** está reservada y **todavía no está activa**: no aparece en el Inicio.

---

## Ver como tabla y como gráfico

Cada panel tiene **Ver como tabla** y **Ver como gráfico**. La tabla muestra las cifras exactas; el gráfico muestra la forma de la información de un vistazo.

---

## Actualización en tiempo real

El Inicio se actualiza solo. Arriba verá **Actualizado hace N s** (o **Actualizado hace N min**): el tiempo desde el último dato recibido.

El **indicador de conexión** muestra el estado de la conexión: **Conectado**, **Reconectando…**, **Sin conexión** o **Desconectado**.

Si se pierde la conexión, aparece el aviso: «Sin conexión: se muestran los últimos datos recibidos.». Los paneles conservan los últimos datos hasta que vuelva la conexión. Si un panel no puede cargar, verá «No se pudo cargar este panel» y los demás siguen disponibles.

![Inicio sin conexión, con el aviso y los últimos datos](recursos/img/dashboard/02-sin-conexion.png)

---

## Modo monitor (pantalla de planta)

El **modo monitor** muestra el Inicio a pantalla completa, sin menús, para una pantalla de planta. Se abre con el botón **Modo monitor** del Inicio, o con la dirección del monitor de su compañía (`…/produccion/monitor`).

![Modo monitor con los paneles de planta a pantalla completa](recursos/img/dashboard/03-monitor.png)

### Parámetros de la dirección

Puede ajustar el monitor con parámetros al final de la dirección. Un valor no válido se ignora y se usa el valor por defecto.

| Parámetro | Valores | Qué hace |
|-----------|---------|----------|
| `panel` | `entregas`, `operaciones`, `responsables`, `produccion`, `cumplimiento` o `alertas` | Muestra un solo panel, a pantalla completa. |
| `rotar` | `0` o de `5` a `3600` (segundos) | Rota entre paneles cada N segundos. `0` = sin rotación. |
| `topn` | de `1` a `50` (por defecto `8` en el monitor) | Cantidad de filas del Top (por ejemplo, responsables). |
| `tema` | `oscuro` o `claro` | Tema de color. |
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

Pulse **Salir del modo monitor** o la tecla **Esc** para volver al Inicio normal. La tecla Esc funciona aunque el foco esté en la pantalla, para que se pueda salir sin ratón.

### Proteger la pantalla

El botón **Proteger pantalla** pide al navegador que no apague la pantalla mientras el monitor está abierto. Si el navegador no lo permite, verá el aviso: «Configure el sistema para que no apague la pantalla.». En ese caso, configure el equipo para que no se suspenda ni apague la pantalla (ver la sección siguiente). Para quitar la protección, use **Quitar protección de pantalla**.

### Monitor desconectado

Si la sesión del monitor termina, verá la pantalla **Monitor desconectado**, con el texto: «La sesión de este monitor terminó. Un operador debe iniciar sesión de nuevo para continuar.». Pulse **Iniciar sesión** para volver a entrar.

### Usuario del monitor y cierre de sesión: próximamente

> **Próximamente.** Un **usuario dedicado al monitor** y el **cierre de sesión por inactividad** todavía **no están activos**. Los configura el administrador de la compañía cuando se activen. Mientras tanto, el monitor se abre con la sesión de un usuario de la compañía.
>
> **Pendiente de activación:** cuando se active, la sesión del monitor tendrá una vida máxima de **7 días** y se pedirá reingresar **cada semana**.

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
| «Sin acceso a los paneles» | Pida acceso a Estados, Gantt, Movimientos de producción u Órdenes de producción. |
| «No se pudo cargar este panel» | Los demás paneles siguen disponibles. Pulse **Reintentar** o vuelva a intentarlo. |
| «Sin conexión: se muestran los últimos datos recibidos.» | Revise su conexión. Los datos son los últimos recibidos. |
| «Configure el sistema para que no apague la pantalla.» | Configure el equipo para que no se suspenda. |
| «Monitor desconectado» | Pulse **Iniciar sesión**. |

---

## Preguntas frecuentes

### ¿Por qué no veo un panel?

Porque su perfil no tiene **Consultar** en la opción que lo alimenta. Pida a su administrador acceso a esa opción.

### ¿Qué significa «vigente hoy»?

Una OP activa a la fecha de hoy. Las órdenes congeladas o canceladas no son vigentes.

### ¿Por qué el semáforo del Inicio no coincide con el del Estado?

El Inicio y el Gantt usan el semáforo de entrega en días. El Estado muestra el **avance** en porcentaje con su propio semáforo. Son dos medidas distintas de la misma orden.

### ¿Por qué la producción de hoy dice «Sin dato»?

Porque todavía no hay unidades terminadas para comparar. Vuelva a mirar más tarde, o consulte la [Trazabilidad](consultas/trazabilidad-orden-produccion.md) de la orden.

---

[Regresar a Producción](readme.md)
