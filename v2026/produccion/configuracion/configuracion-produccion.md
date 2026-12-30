[Regresar a Producción](../readme.md)

---

# Configuración de producción

![Pantalla de Configuración de producción con las capacidades, la unidad de tiempo y la fecha de entrega sugerida](../recursos/img/configuracion/01-general.png)

---

## Descripción

La **configuración de producción** reúne los parámetros que su compañía usa en todo el módulo:

- Las **capacidades** de la compañía (planta propia, talleres externos y maquila).
- La **unidad de tiempo** y el **nivel** por defecto del tiempo de las operaciones.
- Los parámetros de la **fecha de entrega sugerida**: minutos productivos por día, días hábiles y días no laborables.
- La **configuración de cada operación**: cómo se ejecuta y en qué unidad de tiempo.
- Si se permiten **decimales en los movimientos de producción**.

Los cambios se aplican a los cálculos que se hagan **a partir de ahora**: no modifican las fechas que ya se guardaron en órdenes y movimientos.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Maestros**, haga clic en **Configuración de producción**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver la configuración. Sin este permiso la pantalla le indica que su perfil no puede verla. |
| **Crear** | Guardar la configuración por primera vez. |
| **Actualizar** | Guardar los cambios de una configuración que ya existe, y configurar las operaciones. |

Sin permiso de escritura, los botones de guardar no aparecen.

---

## Pantalla principal

La pantalla tiene estas secciones, en este orden:

1. **Capacidades de la compañía**
2. **Unidad de tiempo** y **Nivel por defecto**
3. **Decimales en traslados**
4. **Fecha de entrega sugerida**: minutos productivos por día, días hábiles y días no laborables
5. **Operaciones**

Al final está el botón **Guardar configuración**.

---

## Capacidades de la compañía

Marque todo lo que aplique a su compañía:

- **Produce con terceros (talleres externos)**
- **Planta propia**
- **Presta maquila a clientes**

Las capacidades no son excluyentes, pero debe haber **al menos una**. Si no marca ninguna, verá: «Marca al menos una capacidad.».

La opción **Solo talleres externos** de los informes de Estado de las Órdenes de Producción solo aparece si la configuración de su compañía indica que produce con talleres externos.

![Sección Capacidades con las tres casillas](../recursos/img/configuracion/02-capacidades.png)

---

## Unidad de tiempo y nivel por defecto

- **Unidad de tiempo por defecto**: **Días**, **Horas** o **Minutos**. Es la unidad que se propone para las operaciones nuevas.
- **Nivel por defecto**: **Global (toda la orden)** o **Por referencia**. Indica si el tiempo se mide para la orden completa o para cada referencia.

---

## Fecha de entrega sugerida

Estos parámetros se usan para calcular la fecha de entrega sugerida en [Órdenes de Producción](../movimientos/ordenes-produccion.md) y en [Movimientos de Producción](../movimientos/traslados-produccion.md).

### Minutos productivos por día

Es el tiempo productivo de un día de trabajo de la compañía, en minutos. Escriba un número entero entre **1** y **1.440**. Por ejemplo, 8 horas son **480**.

Si no tiene minutos por día, la fecha sugerida **no se calcula** para operaciones en horas o minutos. Verá: «Sin minutos por día la fecha sugerida no se calcula para operaciones en horas o minutos.».

### Días hábiles

Marque los días que cuentan como **hábiles**: **Lun**, **Mar**, **Mié**, **Jue**, **Vie**, **Sáb** y **Dom**. Si no hay una elección guardada, se usan **lunes a viernes**. Debe marcar al menos un día.

### Días no laborables

Los días no laborables son días que **no** cuentan como hábiles, aunque caigan en un día hábil.

La lista de días no laborables es **la misma** que usa Administrativos › Maestros › Días no laborables. Un día no laborable creado en una de las dos pantallas aparece en la otra. Cada día no laborable guarda solo la **fecha**: esta pantalla ya no pide ni muestra descripción.

1. Elija la **Fecha** del día no laborable.
2. Haga clic en **Agregar día no laborable**.

La lista muestra la fecha y el día de la semana de cada día no laborable. Para quitar uno, haga clic en **Quitar** y confirme. Quitar un día no laborable requiere el permiso **Actualizar** de esta opción. Antes de quitarlo, la pantalla le pide confirmar y le indica que ese día volverá a contar como día hábil si cae en un día hábil.

![Lista de días no laborables de producción](../recursos/img/festivos/01-lista.png)

**Períodos liquidados.** Si la fecha cae en un período de nómina ya liquidado, no se puede agregar ni quitar el día no laborable. La pantalla explica la regla y el día no laborable de ese período aparece sin la opción de quitar. Las nóminas extra no bloquean.

![Días no laborables con período liquidado](../recursos/img/festivos/02-periodo-liquidado.png)

Si no hay días no laborables registrados, verá: «No hay días no laborables registrados.». Una fecha ya registrada no se puede repetir: verá «Esa fecha ya está registrada como día no laborable.».

---

## Operaciones

La sección **Operaciones** lista las operaciones de las rutas de producción, con su configuración de ejecución y de tiempo. Para cada una puede elegir:

- **Ejecución**: **Interna**, **Taller externo** o **Mixta**.
- **Unidad de tiempo**: **Días**, **Horas** o **Minutos**.

La columna **Estado** indica si la operación está **Configurada** o **Sin configurar**.

Al cambiar una operación, haga clic en **Guardar** de su fila. Verá «Operación … guardada.». Si la operación ya no existe, verá: «La operación ya no existe; recargue la lista.».

Si no hay operaciones, verá: «No hay operaciones para configurar.». Las operaciones se crean en [Operaciones](../maestros/operaciones.md).

![Sección Operaciones con la ejecución, la unidad de tiempo y el estado de cada fila](../recursos/img/configuracion/03-operaciones.png)

---

## Decimales en traslados

Indica si los movimientos de producción admiten **decimales**: **Habilitados** o **No habilitados**. Este valor lo controla el sistema y se muestra como información.

- Si **No habilitados**, los movimientos solo admiten cantidades enteras.
- Si **Habilitados**, los movimientos admiten hasta 2 decimales.

---

## Guardar la configuración

1. Revise las secciones.
2. Haga clic en **Guardar configuración**. Verá «Configuración guardada.».

Si algún dato no es válido, verá «Revisa los datos: alguno no es válido.» y no se guarda nada.

### Conflicto de edición

Si otra persona cambia la configuración mientras usted la edita, al guardar verá: «Otra persona modificó la configuración mientras la editabas. No se guardó nada.». Puede **Ver lo vigente**, que recarga la versión guardada y descarta sus cambios, o seguir editando.

### Si la función todavía no está disponible

Si ve **Configuración no disponible**, la función todavía no está activa en su compañía y no se puede guardar. Pida a su administrador que la active.

Del mismo modo, si ve que los parámetros de entrega o los días no laborables «aún no están habilitados», los minutos, los días hábiles y los días no laborables no se pueden guardar todavía. Avise al administrador.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «Marca al menos una capacidad.» | Marque una capacidad. |
| «Marca al menos un día hábil.» | Marque al menos un día. |
| «Escribe un número entero entre 1 y 1440.» | Corrija los minutos productivos por día. |
| «Esa fecha ya está registrada como día no laborable.» | La fecha ya existe en la lista. |
| «El día no laborable ya no existe; recargue la lista.» | Recargue la pantalla. |
| «La fecha está en un período de nómina ya liquidado: no se pueden agregar ni quitar días no laborables de ese período.» | El período ya está liquidado; no se puede cambiar esa fecha. Consulte con quien administra la nómina. |
| «La operación ya no existe; recargue la lista.» | Recargue la pantalla. |
| «Revisa los datos: alguno no es válido.» | Revise los campos marcados y guarde otra vez. |
| «No hay conexión con el servidor. Revisa tu red e inténtalo de nuevo.» | Revise su conexión y vuelva a intentar. |

---

## Preguntas frecuentes

### ¿Por qué la fecha sugerida no aparece en las órdenes?

Revise en esta pantalla que los **minutos productivos por día** estén configurados, y que las operaciones tengan **tiempo estándar**. Si la fecha no se puede calcular, la pantalla de la orden le indica el motivo; puede escribir la fecha a mano.

### ¿Qué pasa si no guardo días hábiles?

Se usan **lunes a viernes**.

### ¿Por qué no puedo guardar?

Revise: que haya al menos una capacidad marcada, que haya al menos un día hábil, que los minutos estén entre 1 y 1.440 y que sus permisos incluyan la acción de guardar. Si aparece **Configuración no disponible**, la función no está activa en su compañía.

### ¿Cambiar la configuración cambia las órdenes que ya existen?

No. Los cambios se aplican a los cálculos que se hagan de ahora en adelante. Las fechas ya guardadas en órdenes y movimientos no cambian.

---

[Regresar a Producción](../readme.md)
