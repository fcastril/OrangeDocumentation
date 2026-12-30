[Regresar a Talento Humano](readme.md)

---

# CÁLCULO DE HORAS

## Qué es

El cálculo de horas convierte las [marcaciones](control-acceso.md) de los empleados en horas: horas extra y recargos, para el rango de fechas que usted elija. Está en la opción 237 (Cálculo de horas), dentro de **Movimientos** de Talento Humano.

El resultado se guarda y puede consultarse después en **Cálculos guardados**.

**Importante:** el cálculo conserva el comportamiento del sistema anterior, **incluidos algunos errores** que todavía no se corrigen. Por eso la pantalla marca las filas que debe revisar. Revise esas filas antes de usar los valores en la nómina.

### Errores que el cálculo conserva

Estos son los casos que hoy dan resultados que conviene revisar:

- Algunas horas de una marcación se pueden repetir en la siguiente, incluso de otro empleado. El resultado cambia según las fechas que consulte.
- Si la salida es de noche, las horas extra no se cuentan, y las extra nocturnas siempre salen en 0.
- En domingos y festivos con salida de noche, los recargos pueden salir negativos o mucho mayores de lo trabajado.
- El recargo nocturno puede ser mayor que las horas trabajadas, o quedar en 0 en turnos de noche. El festivo solo se mira en el día de entrada.
- Si el empleado no tiene turno ese día, todas sus horas salen como extra.

La pantalla no los corrige. Cuando los detecta, marca las filas afectadas en la columna **Por revisar**.

### Qué ve cada permiso

- **Consultar:** ve la pantalla y los cálculos guardados.
- **Actualizar:** ve el botón **Calcular** y puede hacer nuevos cálculos.
- **Eliminar:** ve la acción **Eliminar** en cada cálculo guardado.
- **Exportar:** puede intentar la exportación a novedades, si está habilitada (ver más abajo).

Sin el permiso de consulta, la pantalla muestra *No tienes permiso para hacer esto.*

---

## Calcular un rango

1. En **Calcular un rango**, escriba la **Fecha inicial** y la **Hora inicial**, y la **Fecha final** y la **Hora final**. Por defecto la hora inicial es 00:00 y la final 23:59.
2. Pulse **Calcular**.
3. Lea la ventana **Calcular horas**: *El resultado se guarda y reemplaza el que ya exista para las mismas fechas.* Confirme para continuar.

Si el final es anterior al inicio, el sistema no calcula y dice *El final debe ser posterior al inicio.*

Si en esas fechas no hay marcaciones, aparece *No hay marcaciones en esas fechas* y no se guarda nada.

Al terminar, aparece *Cálculo guardado.* y el resultado.

![Calcular](recursos/img/calculo-horas/01-calcular.png)

---

## Leer el resultado

El título **Resultado del** muestra el período calculado. Cada fila es un empleado y muestra sus horas, sin redondear:

| Columna | Qué muestra |
|---------|-------------|
| Empleado | El empleado. |
| Ordinarias | Las horas ordinarias. |
| Extra diurnas | Horas extra en el día. |
| Extra nocturnas | Horas extra de noche. |
| Extra diurnas festivas | Horas extra en domingo o festivo, de día. |
| Extra nocturnas festivas | Horas extra en domingo o festivo, de noche. |
| Recargo nocturno | Recargo por trabajo de noche. |
| Recargo diurno festivo | Recargo por trabajo en domingo o festivo, de día. |
| Recargo nocturno festivo | Recargo por trabajo en domingo o festivo, de noche. |
| Por revisar | Los avisos de la fila. |

La columna **Por revisar** muestra uno o más de estos avisos:

- **Valor repetido:** hay horas tomadas de una marcación anterior.
- **Horas negativas:** la fila tiene horas negativas.
- **Recargo de más:** la fila tiene más horas de recargo que horas trabajadas.

Arriba del resultado aparece el resumen de avisos, por ejemplo *Hay filas con horas negativas.* Revise esas filas antes de usar los valores.

![Resultado avisos](recursos/img/calculo-horas/02-resultado-avisos.png)

---

## Cálculos guardados

En **Cálculos guardados** aparecen los cálculos de la compañía, con su período y las horas enteras de cada empleado. Puede buscar por empleado.

Para eliminar un cálculo, pulse **Eliminar**, confirme en la ventana **Eliminar cálculo** y pulse **Eliminar**. La ventana aclara: *Las novedades ya exportadas no se borran.* El mensaje *Cálculo eliminado.* confirma la acción.

Si no hay cálculos guardados, la pantalla dice *No hay cálculos guardados*.

![Guardados](recursos/img/calculo-horas/03-guardados.png)

---

## Exportar a novedades

Exportar crea **novedades de nómina** con las horas del cálculo, para un período de nómina. Esta función viene **apagada por defecto**. Mientras esté apagada, la pantalla no crea nada.

El botón **Exportar a novedades** solo aparece a quien tiene el permiso de exportar y cuando la exportación está encendida. Mientras esté apagada, en su lugar verás el aviso que se explica más abajo. Para exportar:

1. En el resultado, pulse **Exportar a novedades**.
2. Elija el **Período de nómina**.
3. Pulse **Exportar**.

El sistema vuelve a calcular las mismas fechas y crea una novedad por cada total distinto de cero. Las horas ordinarias no se exportan. Si el resultado tiene valores por revisar, la ventana lo advierte: *El resultado tiene valores por revisar: llegarían así a la nómina.*

El mensaje *Se crearon N novedades con X horas.* confirma la exportación.

Si algo impide exportar, no se crea ninguna novedad y la pantalla dice por qué:

- *Faltan conceptos de horas en la configuración de la empresa.*
- *Hay totales negativos. No se exportó nada.*
- *El período ya tiene novedades de ese empleado y concepto.*
- *El período de nómina ya se acumuló o tiene movimientos.*
- *No hay horas para exportar.*

Si la exportación está apagada en el servidor, la pantalla lo explica con *La exportación a novedades está apagada mientras se revisan los errores del cálculo.* Mientras eso ocurre, no se puede exportar desde esta pantalla.

Las novedades creadas se revisan en [Novedades](novedades.md).

![Exportar apagada](recursos/img/calculo-horas/04-exportar-apagada.png)

---

## Cambios de otros usuarios en vivo

La lista de cálculos guardados se actualiza sola cuando otro usuario calcula o elimina. Si aparece un cambio, verá *Otra persona actualizó la lista.*

---

## Preguntas frecuentes

**¿Por qué el resultado tiene filas marcadas?**
Porque el cálculo conserva errores del sistema anterior. La marca le indica qué fila revisar antes de pagar.

**¿Puedo corregir las horas de un empleado aquí?**
No. Esta pantalla no permite editar un cálculo. Puede corregir las marcaciones en [Control de acceso](control-acceso.md) y calcular de nuevo el rango.

**¿Qué pasa si calculo el mismo rango dos veces?**
El segundo cálculo reemplaza el guardado para las mismas fechas.

**¿Eliminar un cálculo cambia las novedades?**
No. Las novedades ya exportadas siguen en nómina. Elimínelas en [Novedades](novedades.md) si hace falta.

**¿Por qué no aparece el botón Exportar a novedades?**
Porque su usuario no tiene el permiso de exportar, o porque la exportación no está habilitada en su compañía.

**¿Por qué el resultado da horas que no esperaba?**
Revise la columna **Por revisar** y los errores de la lista de arriba. Si los valores no cuadran con lo que trabajó el empleado, consúltelo con su contador antes de pagar.

---

[Regresar a Talento Humano](readme.md)
