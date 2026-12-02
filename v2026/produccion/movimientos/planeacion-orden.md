[Regresar a Órdenes de Producción](ordenes-produccion.md)

---

# Planeación de la orden

![Formulario de la orden con las pestañas Detalle y Planeación](../recursos/img/planeacion/01-pestanas-planeacion.png)

---

## Descripción

**Planear** una orden es revisar, antes de empezar a producirla, dos cosas:

- Si la **planta** tiene lugar para hacerla en la fecha que usted quiere.
- Si **alcanzan los materiales**, o si hay que comprar algo y cuándo llega.

La revisión le dice si la fecha de arranque es viable y, si no lo es, cuándo conviene empezar.

Una orden se puede **crear para planear**: se escribe una fecha de arranque futura y la orden queda guardada sin usar la planta ni los materiales todavía. La orden **empieza a caminar cuando se lanza**, es decir, cuando se inicia su producción (botón **Iniciar producción** de [Órdenes de Producción](ordenes-produccion.md#iniciar-produccion)). A partir de ese momento:

- Su fecha de arranque queda fija.
- Su trabajo en la planta y sus materiales cuentan para las demás órdenes.

La revisión es una **ayuda**. Nunca impide guardar la orden.

---

## Acceso

1. Abra una orden nueva con **Crear orden de producción**, o edite una orden con **Editar**.
2. En la parte superior del formulario verá dos pestañas: **Detalle** y **Planeación**.

La pestaña **Detalle** es el formulario de siempre, sin cambios. La pestaña **Planeación** es la revisión.

**Ayuda:** el botón de ayuda del formulario abre el manual que corresponde a la pestaña en la que está. Estando en **Planeación**, abre esta guía; en **Detalle**, abre el manual de [Órdenes de Producción](ordenes-produccion.md).

---

## Permisos

| Lo que ve | Permisos necesarios |
|-----------|---------------------|
| Pestaña **Planeación** | Consultar en **Órdenes de Producción** y Consultar en **Capacidad de terceros y planta** |
| Acordeón **Materiales** (dentro de Planeación) | Además, Consultar en **Disponibilidad de Inventarios** |

- Si no tiene los permisos de la pestaña **Planeación**, la pestaña no aparece y el formulario queda como siempre.
- Si tiene Planeación pero no **Disponibilidad de Inventarios**, verá la planta y la entrega, pero **no verá el acordeón Materiales**.

---

## Las dos pestañas

- **Detalle**: referencias, cantidades, fechas, observaciones y el resto del formulario, igual que antes.
- **Planeación**: la revisión de la planta, de los materiales y de la entrega.

La etiqueta de la pestaña **Planeación** le resume el resultado sin abrirla:

| Etiqueta | Qué significa |
|----------|---------------|
| **Planeación · 3 con faltante** | Hay tres materiales que faltan. |
| **Todo alcanza** | La planta y los materiales alcanzan. |
| **Revisión incompleta** | Falta un dato para revisar todo. Abra la pestaña para ver cuál. |
| **Revisando…** | La revisión se está calculando. |
| **No se pudo revisar** | Hubo un error. Puede guardar la orden igual y reintentar. |

La revisión se actualiza unos segundos después de su último cambio en la fecha, en las cantidades o en las referencias.

---

## ¿Cuándo piensas arrancarla?

Es la cabecera de la pestaña **Planeación**. La fecha que escribe aquí es la **Fecha Orden** del Detalle: **se guarda con la orden**. Cambiarla en una pestaña o en la otra es lo mismo.

- **Hoy**: pone la fecha de hoy.
- **Próximo lunes**: pone el lunes siguiente.

### Fecha pasada o día que no se trabaja

- Si escribe una **fecha que ya pasó**, la revisión se hace como si la orden arrancara hoy, y verá: «Esa fecha ya pasó. Revisamos como si arrancara hoy (…).».
- Si escribe un **día que no se trabaja** (por ejemplo, un sábado), la revisión cuenta desde el siguiente día hábil, y verá: «El … no se trabaja. Contamos desde el ….». Los días hábiles son los de la [configuración de producción](../configuracion/configuracion-produccion.md).

Estos avisos no bloquean nada.

### Cuando la orden ya está lanzada

- El chip de la cabecera dice **Lanzada** y la fecha aparece como **Arranca el …**.
- La fecha ya no se puede cambiar desde aquí.
- Verá la nota: «Esta orden ya está lanzada: su trabajo y sus materiales ya cuentan para las otras órdenes. Aquí ves cómo está.».

### Cuando la orden está planeada

- El chip dice **Planeada** y verá la nota: «Esta orden aún no consume nada: la revisión es para planear. Empieza a usar la planta y los materiales cuando la lances.».

---

## Cómo leer el veredicto

Debajo de la fecha, el **veredicto** resume la revisión en una frase. Algunos ejemplos:

| Frase | Qué quiere decir |
|-------|------------------|
| **Se puede producir a tiempo.** | Hay lugar en la planta y alcanzan los materiales. |
| **Se puede producir a tiempo si llegan las compras.** | Hay lugar en la planta y algún material llega por compra antes de necesitarlo. |
| **Alcanza la planta, pero faltan materiales.** | Hay lugar en la planta, pero hace falta algún material. |
| **Hay lugar en la planta; no podemos revisar los materiales.** | Falta un dato de inventario para revisar los materiales. |
| **Se puede producir, pero la planta queda casi llena.** | Hay lugar, pero una operación queda con poco espacio libre. |
| **Faltan materiales y la planta queda casi llena.** | Hace falta comprar y, además, una operación queda casi llena. |
| **Los materiales alcanzan, pero la planta trabaja por cola.** | Algún responsable recibe el trabajo por orden de llegada: la orden entra detrás de otros lotes y no se puede asegurar la fecha. |
| **Faltan materiales y la planta trabaja por cola.** | Hace falta comprar y, además, la planta recibe por orden de llegada. |
| **Los materiales alcanzan, pero la planta no.** | La planta está llena en la fecha elegida. |
| **Faltan materiales y la planta no alcanza.** | Hace falta comprar y, además, la planta está llena. |
| **No podemos asegurar que se pueda producir a tiempo.** | Faltan datos para dar una respuesta segura. |

Debajo de la frase verá cuántas unidades revisó y la fecha de arranque. El pie de la pestaña dice siempre: «Este aviso informa: no impide guardar la orden.».

---

## Cuándo conviene lanzarla

Esta tarjeta busca la fecha más temprana desde la que la orden tiene todo disponible, y le dice por qué no puede ser antes:

- **«Podrías lanzarla desde el … con todo disponible.»**: esa es la fecha sugerida.
- **«Ese día: …»**: lo que falta ese día. Por ejemplo, que una operación queda libre más tarde o que un material llega por compra.
- **«Hace falta comprar: …»**: los materiales que hay que comprar.
- **«Con lo que hay y lo que viene en camino no alcanza para esta orden.»**: no hay fecha posible con el inventario y las compras actuales.

El botón **Arrancar el …** pone esa fecha como Fecha Orden y recalcula la revisión. **Solo cambia la fecha de arranque**: no lanza la orden ni cambia nada más.

---

## Los acordeones

La pestaña tiene tres acordeones: **Planta**, **Materiales** y **Entrega**. Cada uno muestra su estado en la cabecera. Se abren solos si hay algo que atender: **Planta** y **Materiales** se abren cuando su estado no es «Libre» o «Alcanzan»; **Entrega** siempre empieza cerrado. Puede abrirlos y cerrarlos cuando quiera.

### Planta

Muestra cómo queda cada operación de la ruta de la referencia si la orden arranca en la fecha elegida.

| Estado | Qué significa |
|--------|---------------|
| **Libre** | La operación está ocupada menos del límite de Casi lleno (80 % por defecto). |
| **Casi lleno** | Está ocupada desde el límite de Casi lleno hasta menos del de Lleno (80 % y 100 % por defecto). |
| **Lleno** | Está ocupada desde el límite de Lleno (100 % por defecto). |
| **Sin capacidad cargada** | Todavía no hay capacidad cargada para esa operación, así que no se puede medir. |
| **Por orden de llegada** | La operación trabaja por orden de llegada: la orden entra detrás de otros lotes. Se llama igual en el Gantt, en el Inicio y en los traslados. |

Los límites de «Casi lleno» y «Lleno» son los umbrales de su compañía y se pueden cambiar en [Capacidad de terceros y planta](../capacidad-terceros.md#umbrales-de-las-alertas).

La tabla tiene estas columnas:

| Columna | Qué significa |
|---------|---------------|
| **Operación** | Operación de la ruta. |
| **¿Cabe la orden?** | Si la orden cabe en esa operación, y su estado. |
| **Ocupado (antes → después)** | Cuánto está ocupada la operación hoy y cuánto quedaría con esta orden. |
| **La orden suma** | Cuántos puntos porcentuales agrega esta orden. Si pasa del 100 %, lo verá como «Se pasa del 100 %». |
| **Queda libre el** | Desde qué día la operación vuelve a quedar libre. |

Si una operación queda llena, la tabla indica desde cuándo cabe la orden («Cabe desde el …»).

### Materiales

Muestra **todos** los materiales de la orden, con los que faltan primero. Solo muestra **cantidades y fechas**; no muestra costos ni valores.

Para cada material, la revisión hace esta cuenta:

> **Quedan** = lo que hay en inventario + lo que llega por compra antes de cuando se necesita − lo que otras órdenes ya reservaron.

Esa cuenta se puede ver al desplegar cada material, con estas líneas:

- **Hay …**: lo que hay en inventario.
- **Llegan … el …**: lo que llega por compra antes de la fecha en que se necesita. Si no hay compras en camino, dice «No hay compras en camino».
- **Otras órdenes ya reservaron …**: lo que otras órdenes necesitan de ese material. Se separa entre las órdenes **lanzadas** y las **planeadas**.
- **Quedan … a tiempo**: el resultado de la cuenta.
- **La orden necesita … desde el …**: lo que necesita esta orden y desde cuándo.

Al pie del acordeón se repite la fórmula.

Los estados de cada material son:

| Estado | Qué significa |
|--------|---------------|
| **Alcanza** | Hay suficiente sin esperar compras. |
| **Llega a tiempo por compra** | Falta hoy, pero una compra llega antes de que se necesite. |
| **Falta** | No alcanza, ni con las compras que llegan a tiempo. Si la compra llega después de cuando se necesita, verá «La compra llega el …, después de cuando lo necesitas …: falta hasta entonces.». |
| **Sin dato** | No tenemos dato de inventario de ese material. |

Si la referencia no tiene receta cargada, verá en el acordeón: «No tiene receta cargada.». Sin receta no se pueden revisar los materiales.

**Semielaborados**: si un semielaborado no alcanza, verá debajo sus materias primas, marcadas con «Para: …» para saber de qué semielaborado son.

**Filtro «Solo los que faltan»**: deja a la vista únicamente los materiales con faltante. Si hay más de 12 materiales, aparece el campo **Buscar material**. Si hay más de 300, se muestran los primeros 300 y se avisa.

#### Qué hacer si un material falta

1. Avise a **Compras** antes de prometer una fecha al cliente.
2. Si el material «Llega a tiempo por compra», revise la fecha de llegada. Si le sirve, use **Cuándo conviene lanzarla** para elegir un arranque después de esa fecha.
3. Si la compra llega **después** de cuando se necesita, o no hay compras en camino, la orden no se puede producir en esa fecha sin comprar o cambiar el arranque.
4. Si aparece **Sin dato**, revise con Inventarios que el material tenga existencias registradas.
5. Si la cuenta muestra muchas **reservas de otras órdenes**, revise si esas órdenes siguen vigentes.

### Entrega

Es la **fecha de entrega sugerida** calculada con la ruta, la cantidad y la planta desde la fecha de arranque.

- **Por capacidad**: la planta manda. La entrega sale después del plazo de la ruta porque una operación no queda libre antes. Verá: «Por el plazo de la ruta sería el …, pero … no queda libre hasta el ….».
- **Por plazo**: manda el plazo de la ruta. Verá: «El plazo de la ruta manda: …. La planta queda libre antes de esa fecha.».
- Si no hay datos de capacidad, verá: «Sin datos de capacidad, la fecha se calcula solo por el plazo de la ruta.».

Con **Usar esta fecha** la fecha sugerida se copia a **Fecha de Entrega** del Detalle y verá «Fecha copiada al formulario.». Solo se copia cuando usted hace clic; la sugerencia nunca cambia lo que se guarda por sí sola.

**Ver por operación** muestra la tabla con el plazo de cada operación, su fecha por capacidad y el resultado: **Alcanza**, **Limita por capacidad**, **No limita (cola)** o **Sin capacidad cargada**.

Mientras la fecha se calcula verá «Calculando…», y si aún no hay resultado, «Por calcular».

---

## Límites de la primera versión

- **Varias referencias**: la revisión no suma las cargas de las referencias. Muestra lo más exigente de ellas.
- **Materiales**: se cuentan **todos al arrancar**. La revisión no calcula cuándo se consume cada material a lo largo de la producción.
- **Mermas y sustitutos**: no se descuentan. Si un material se pierde en proceso o se puede reemplazar por otro, la revisión no lo considera.
- **Planta**: las órdenes que solo están planeadas **no ocupan lugar** en la planta de las demás órdenes. Solo cuentan las lanzadas.
- **Materiales reservados**: las órdenes planeadas **sí** reservan materiales para las demás órdenes, y las lanzadas también.
- **Compras**: solo cuenta la compra que llega **antes** de la fecha de arranque. Una compra que llega después no suma.
- **Fecha de entrega sugerida**: no incluye la llegada de materiales. Solo considera la ruta y la planta.
- **Solo ayuda**: la revisión nunca impide guardar la orden. Tampoco cambia nada de la orden, salvo que usted use **Arrancar el …** o **Usar esta fecha**.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No pudimos revisar la planta y los materiales ahora. Puedes guardar la orden igual.» | Espere un momento y use **Reintentar**. Si sigue igual, guarde la orden y revísela después. |
| «No pudimos revisar la planta ahora. Puedes guardar la orden igual.» | Use **Reintentar**. El resto de la pestaña sigue disponible. |
| «No pudimos revisar los materiales ahora. Puedes guardar la orden igual.» | Use **Reintentar**. La planta sigue disponible. |
| «Elige la referencia y una cantidad mayor que cero para revisar si hay lugar en la planta y si alcanzan los materiales.» | Escriba una cantidad en al menos una variante de la referencia. |
| «No se pudo calcular la fecha ahora.» | Escriba la fecha de entrega a mano y guarde. |

---

## Preguntas frecuentes

### ¿Por qué no veo la pestaña Planeación?

Necesita el permiso de **Consultar** en Órdenes de Producción y en Capacidad de terceros y planta. Pida a su administrador que lo revise.

### ¿Por qué un material sale «Llega a tiempo por compra»?

Porque hay una compra abierta que llega antes de la fecha en que la orden necesita ese material. En la cuenta del material verá la fecha de llegada («Llegan … el …»). Si esa compra se retrasa, la orden se queda sin el material; por eso conviene avisar a Compras.

### ¿Por qué pide el permiso de Disponibilidad de Inventarios?

El acordeón **Materiales** toma las existencias, las compras en camino y las reservas de otras órdenes desde esa pantalla. Sin ese permiso no se puede revisar el material y el acordeón no aparece.

### ¿Puedo guardar la orden si aparece «Falta»?

Sí. La revisión es una ayuda y no impide guardar. Lo que cambia es la fecha que usted se compromete a cumplir.

### ¿Cambiar la fecha de arranque cambia la fecha de entrega?

No. La fecha de arranque (Fecha Orden) y la fecha de entrega son campos distintos. Para cambiar la entrega use **Usar esta fecha** o escriba la fecha en el Detalle.

### ¿Por qué no puedo cambiar la fecha de arranque?

La orden ya está **lanzada**: empezó a producirse y su fecha queda fija. Revise la [trazabilidad de la orden](../consultas/trazabilidad-orden-produccion.md) para ver cómo va.

---

[Regresar a Órdenes de Producción](ordenes-produccion.md)
