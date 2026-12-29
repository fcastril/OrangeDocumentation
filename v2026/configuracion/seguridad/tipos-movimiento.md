[Regresar a Configuración](../readme.md)

---

# Tipos de movimiento

## Qué es

Un **tipo de movimiento** es la plantilla con la que se crea cada documento de una opción: una factura, un recibo, un asiento contable, un traslado. Define cómo se numera el documento, qué comportamiento tiene y qué usuarios pueden usarlo.

Desde esta pantalla usted puede:

- Ver los tipos de movimiento de su compañía, buscarlos y filtrarlos por opción.
- Crear un tipo, editarlo y eliminarlo (solo si no se usa).
- Elegir qué usuarios pueden usar cada tipo.
- Configurar la contabilidad de cada concepto y las cuentas de devolución, cuando la compañía lleva contabilidad.

> Los cambios se guardan solo cuando pulsa **Guardar**. Si sale de la ficha con cambios sin guardar, la pantalla se lo pregunta.

> Esta pantalla no importa ni exporta archivos de Excel.

---

## Acceso

1. En el menú principal, haga clic en **Configuración**.
2. En **Seguridad**, haga clic en **Tipos de movimiento**.

Para ver la pantalla necesita el permiso **Consultar** de esta opción. Sin ese permiso, la pantalla no se abre.

### Permisos

| Permiso | Qué le permite |
|---------|----------------|
| **Consultar** | Ver la lista y abrir la ficha de cada tipo, sin cambiarla. |
| **Crear** | Crear tipos con **Nuevo tipo**. |
| **Actualizar** | Editar un tipo y cambiar sus **Usuarios Autorizados**. |
| **Eliminar** | Eliminar tipos que no se usan. |

Si un botón no aparece, su perfil no tiene el permiso correspondiente. Pida al administrador de la compañía que se lo asigne.

---

## Pantalla principal

![Listado de tipos de movimiento](../recursos/img/tipos-movimiento/01-listado.png)

En el listado verá estas columnas:

| Columna | Qué muestra |
|---------|-------------|
| **Acciones** | Los botones de **Editar** y **Eliminar** de la fila (solo los que su permiso permite). |
| **Código** | El código del tipo, en mayúsculas. |
| **Nombre** | El nombre del tipo. |
| **Opción** | La opción del sistema a la que pertenece el tipo (por ejemplo, Asientos contables). Cada opción tiene su color. |
| **Última modificación** | Cuándo se cambió por última vez. |

Al abrir la pantalla, primero aparecen los tipos creados más recientemente.

En la parte superior:

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda sin salir de la pantalla. |
| **En vivo** | Indica que la lista se actualiza sola cuando otra persona cambia un tipo. Ver [Cambios en vivo](#cambios-en-vivo). |
| **Buscar** | Busca por código, nombre u opción. No distingue mayúsculas ni tildes. |
| **Filtrar por opción** | Muestra solo los tipos de una opción. |
| **Nuevo tipo** | Abre la ficha para crear un tipo (requiere **Crear**). |

La búsqueda, el filtro, el orden y la página se conservan cuando vuelve del formulario al listado.

Si la lista está vacía, la pantalla lo dice. Si no se pudo cargar, muestra el mensaje y el botón **Reintentar**.

---

## Crear un tipo

1. Pulse **Nuevo tipo**.
2. Elija primero la **Opción**. De ella dependen los demás campos.
3. Complete los campos de cada sección (ver abajo).
4. Pulse **Guardar**.

![Ficha de un tipo nuevo, primera parte](../recursos/img/tipos-movimiento/02-crear-identificacion.png)

Al guardar, el tipo queda creado y la pantalla vuelve al listado con el aviso **Tipo de movimiento {código} creado.**

La ficha tiene cuatro pestañas:

| Pestaña | Cuándo aparece |
|---------|----------------|
| **Configuración General** | Siempre. |
| **Configuración Contable** | Cuando la opción usa contabilidad y la compañía lleva contabilidad. Ver [Configuración Contable](#configuración-contable). |
| **Devoluciones** | Cuando marca **Es Devolución** y la compañía lleva contabilidad. Ver [Devoluciones](#devoluciones). |
| **Usuarios Autorizados** | Siempre. Ver [Usuarios autorizados](#usuarios-autorizados). |

En la parte de arriba de la ficha, el título muestra el código y el nombre del tipo. Si hay errores, aparece un resumen con un enlace a cada campo y, en cada pestaña, el número de errores que tiene.

![Resumen de errores y contador en la pestaña](../recursos/img/tipos-movimiento/05-errores.png)

### Configuración General

Los campos están agrupados en estas secciones:

**Identificación**

- **Opción**: la opción del sistema que usará el tipo. Solo aparecen las opciones que generan movimientos.
- **Código**: máximo 5 caracteres. Se guarda en mayúsculas. Cada compañía no puede tener dos tipos con el mismo código.
- **Nombre**: máximo 50 caracteres.
- **Naturaleza**: **Débito / Entrada**, **Crédito / Salida** o **No aplica**. Se fija al crear y no se cambia después.
- **Tipo de cartera**: **No afecta**, **Clientes** o **Proveedores**.

**Numeración y documento**

![Sección Numeración y documento](../recursos/img/tipos-movimiento/03-numeracion.png)

- **Comprobante**: el comprobante contable del tipo. Solo aparece en compañías que llevan contabilidad.
- **Ligado**: el tipo toma la numeración de otro tipo de la misma opción. Al marcarlo, elija el **Movimiento para control de consecutivos**. El **Consecutivo** queda deshabilitado, porque lo controla el otro tipo.
- **Consecutivo**: el número que tendrá el siguiente documento. Si el tipo no está ligado, es obligatorio.
- **Editar Consecutivo**: casilla que se guarda con el tipo. Si no sabe si debe marcarla, consulte con el administrador de la compañía.
- **Prefijo**: máximo 5 caracteres.
- **Cantidad de registros**: de 1 a 999.
- **Redondear decimales a**: de -3 a 4. La pantalla muestra un ejemplo con el valor que elija.
- **Tope valor total**, **Reporte Movimiento** (máximo 35 caracteres) y **Grupo Factura** (máximo 100 caracteres).

**Comportamiento**

Son casillas de sí o no. Marque las que correspondan al tipo:

- Liquida IVA
- Liquida descuento
- Detalle contable
- Afectar Cartera Contable
- Reproceso
- Movimiento resumen
- Producción
- Es Devolución
- Traslado
- Orden de Producción Obligatoria
- Es cierre anual
- Imprimir directamente
- Permite documentos descuadrados (solo en la opción de Asientos contables; ver [Documentos descuadrados](#documentos-descuadrados))

Este manual describe cada campo, no su efecto en los procesos. Si tiene dudas sobre qué casilla marcar, consulte con su contador.

![Sección Comportamiento, con la casilla de documentos descuadrados](../recursos/img/tipos-movimiento/04-comportamiento-casilla-descuadrados.png)

**Inventarios y costos**

- Afecta Inventarios
- Permite negativos
- Costo promedio
- Costos
- Reiniciar Costos

**Facturación electrónica y DIAN**

- Facturación Electrónica, con las casillas **Enviar factura electrónica**, **Enviar correo**, **Es nota electrónica** y el campo **Días de factura electrónica**.
- **Nro. Resolución DIAN** (máximo 50 caracteres). Si lo llena, son obligatorios:
  - **Fecha Resolución**.
  - **Vigencia Resolución (meses)**, de 0 a 48.
  - **Nro. inicial Resolución** y **Nro. final Resolución**.
- La **Fecha de vencimiento de la resolución** se calcula sola: fecha de resolución más la vigencia. No se escribe a mano.
- Si deja el número de resolución vacío y el tipo tenía datos de resolución, al guardar se borran la fecha, la vigencia y el rango.

**Valores por defecto**

Los valores que el documento trae al crearse. Se eligen en una lista que busca por código o nombre.

- **Bodega por Defecto**
- **Centro Costos por Defecto**
- **Cliente por Defecto**
- **Sucursal por Defecto**: solo se elige después de elegir el cliente. Al cambiar o quitar el cliente, la sucursal se limpia.
- **Recibo de Caja Automático**: el recibo de caja que se genera con el documento.

Cada valor por defecto se puede limpiar. Un valor vacío significa que el tipo no trae ese dato por defecto.

**Observaciones**

Texto libre de hasta 200 caracteres.

> **Nombre** y **Observaciones** no admiten comas ni punto y coma. Si los escribe, la pantalla marca el campo con el error **no admite comas ni punto y coma**. Use punto, guion o espacio en su lugar.

### Qué cambia según la opción

Algunas opciones tienen reglas fijas. La pantalla las aplica sola:

| Opción | Qué pasa |
|--------|----------|
| **48, 56, 101 y 110** | No tienen pestaña **Configuración Contable**. Tipo de cartera **No afecta**, sin **Comprobante**, sin **Afecta Inventarios** y sin **Permite negativos**. La naturaleza es **No aplica** y no se puede elegir (en la 110 sí se puede elegir). |
| **35, 57 y 279** (Inventarios) | Al elegir la opción, **Afecta Inventarios** queda marcado. |
| **279** | La naturaleza es **Crédito / Salida** y no se puede cambiar. |
| **35 y 57** con naturaleza **Débito / Entrada** | **Costos** queda marcado. Con otra naturaleza, **Costos** se desmarca. |
| **73** | En **Configuración Contable** aparece el concepto **Anticipo**. Si cambia a otra opción, el concepto desaparece. |

Al crear un tipo puede cambiar la opción. Si ya había elegido datos que no aplican a la nueva opción, la pantalla muestra **¿Cambiar la opción?** y enumera lo que se borrará. Pulse **Cambiar y borrar** para continuar, o **Cancelar** para conservar lo que tenía.

![Aviso al cambiar la opción](../recursos/img/tipos-movimiento/10-cambiar-opcion.png)

### Usuarios Autorizados

Esta pestaña decide quién puede usar el tipo. Se explica en [Usuarios autorizados](#usuarios-autorizados).

---

## Configuración Contable

Esta pestaña aparece cuando la opción usa contabilidad y la compañía lleva contabilidad. Muestra, para cada concepto, la cuenta contable, la naturaleza y el centro de costos.

![Pestaña Configuración Contable](../recursos/img/tipos-movimiento/07-contable.png)

Los conceptos aparecen en este orden, agrupados así:

| Grupo | Conceptos |
|-------|-----------|
| **Valores del documento** | Valor bruto, Descuento, IVA, ReteIVA, Retefuente, ICA, Segufletes, Otros, Total, Intereses |
| **Inventarios y costos** | Inventarios, Costos |
| **Para Anticipo** | Anticipo (solo en la opción 73) |

Cada fila tiene cuatro columnas: **Concepto**, **Cuenta contable**, **Naturaleza** y **Centro de costos**. Arriba de cada grupo verá el contador **X de Y con cuenta**.

### Cómo llenar un concepto

1. Elija la **Cuenta contable**. La lista solo ofrece cuentas de movimiento de su compañía (no las cuentas de mayor) y se busca por código o nombre.
2. Si eligió una cuenta, elija la **Naturaleza**: **Débito** o **Crédito**. Es obligatoria.
3. Si la cuenta exige centro de costos, la fila muestra **La cuenta lo exige.** y debe elegir un **Centro de costos**. Si la cuenta no lo exige, el centro es opcional.
4. Si quita la cuenta, la naturaleza se vacía. El centro de costos se conserva.

Un concepto sin cuenta queda **sin contabilizar** (en su campo aparece **Sin cuenta**). No se le exige naturaleza ni centro.

> **Tipos creados antes.** Si un tipo ya existente tiene un concepto cuya cuenta exige centro de costos, el sistema no lo deja guardar hasta que complete el centro. Esto aplica aunque usted no haya tocado ese concepto. Si no puede guardar, revise el mensaje **Concepto: la cuenta exige centro de costos** y complete el campo.

Si la empresa no lleva contabilidad, la pestaña no aparece y no se pide ninguna cuenta. Lo que el tipo ya tenía se conserva.

![Compañía sin contabilidad](../recursos/img/tipos-movimiento/11-sin-contabilidad.png)

> Este manual no explica el efecto contable de cada concepto. Para saber qué cuenta usar en cada uno, consulte con su contador.

---

## Devoluciones

La pestaña **Devoluciones** aparece cuando marca **Es Devolución** en **Configuración General**, en cualquier opción. Sirve para indicar las cuentas que se usan cuando el documento es una devolución.

Tiene tres conceptos: **Valor bruto**, **Descuento** e **IVA**. Las reglas de cuenta, naturaleza y centro son las mismas de [Configuración Contable](#configuración-contable).

![Pestaña Devoluciones](../recursos/img/tipos-movimiento/08-devoluciones.png)

### Qué se borra al desmarcar «Es Devolución»

Si desmarca **Es Devolución** y tenía cuentas de devolución, la pantalla muestra **¿Quitar las cuentas de devolución?** y enumera los conceptos afectados. Al confirmar con **Desmarcar y borrar**, las tres cuentas de devolución quedan en blanco cuando guarda. Si cancela, la casilla vuelve a marcarse y no se borra nada.

![Aviso al desmarcar Es Devolución](../recursos/img/tipos-movimiento/09-quitar-devolucion.png)

Si la empresa no lleva contabilidad, la pestaña no aparece y sus valores se conservan.

---

## Usuarios autorizados

La pestaña muestra los usuarios de la compañía con estas columnas: **Login**, **Nombre** y **Autorizado**.

- Marque la casilla de cada usuario que puede usar el tipo.
- **Buscar usuario por login o nombre** filtra la lista.
- **Solo autorizados** muestra únicamente los usuarios marcados.
- **Marcar visibles** y **Desmarcar visibles** cambian todos los usuarios que se ven en ese momento.
- El contador indica cuántos están autorizados y cuántos se ven.

![Pestaña Usuarios Autorizados](../recursos/img/tipos-movimiento/12-usuarios-autorizados.png)

Los cambios de esta pestaña se guardan al pulsar **Guardar**, junto con el resto del tipo. Si el guardado falla, ni el tipo ni las autorizaciones cambian.

Si quita la autorización a un usuario, el tipo deja de aparecer para ese usuario al elegir el tipo de un documento. Las autorizaciones de usuarios que ya no pertenecen a la compañía no se modifican.

---

## Documentos descuadrados

Un documento **descuadrado** es un asiento cuyos débitos y créditos no suman lo mismo. Por defecto, los asientos no se pueden cerrar así. Para los asientos manuales de la opción **Asientos contables**, usted puede permitirlo por tipo.

### Cómo se activa

1. Abra el tipo de la opción **Asientos contables** (opción 115).
2. En **Configuración General**, sección **Comportamiento**, marque **Permite documentos descuadrados**.
3. Pulse **Guardar**.

La casilla solo aparece en la opción **Asientos contables** y en compañías que llevan contabilidad. Viene desmarcada.

Al marcarla, la pantalla muestra estos avisos:

- **El balance de prueba puede no cuadrar. El sistema anterior seguirá exigiendo que estos asientos cuadren.**
- Si ya hay asientos descuadrados de este tipo, la pantalla indica cuántos son y la diferencia total. Esos asientos quedarán permitidos al guardar.

Solo quien tiene permiso para actualizar tipos de movimiento puede marcar la casilla.

### Qué pasa al desmarcarla

Los asientos que ya estaban descuadrados se conservan. Desde ese momento, al editarlos, deben cuadrar.

### Qué cambia en Asientos contables

En un tipo con la casilla marcada, al cerrar o guardar un asiento descuadrado la pantalla pide confirmación con la diferencia. Consulte [Asientos contables](../../contabilidad/asientos-contables.md#documentos-descuadrados-permitidos-por-el-tipo) y [Cuadrar descuadres](../../contabilidad/cuadrar-descuadres.md#permitido-por-el-tipo).

---

## Eliminar un tipo

1. En el listado, pulse **Eliminar** en la fila del tipo (requiere **Eliminar**).
2. Lea la confirmación **¿Eliminar {código} - {nombre}?**. Dice que se eliminan el tipo y sus usuarios autorizados, y que no se puede deshacer.
3. Pulse **Eliminar** para confirmar, o **Cancelar**.

![Confirmación para eliminar](../recursos/img/tipos-movimiento/13-eliminar.png)

Un tipo solo se elimina si ningún documento ni ninguna configuración lo usa. Si ya se usa, la pantalla muestra **No se puede eliminar {código} - {nombre}: ya se usa en documentos o en la configuración. No se cambió nada.** En ese caso, el tipo se conserva con sus usuarios autorizados.

![Tipo en uso, no se puede eliminar](../recursos/img/tipos-movimiento/14-eliminar-en-uso.png)

Si otra persona ya eliminó el tipo, la confirmación se cierra y la pantalla muestra **Otra persona ya eliminó este tipo de movimiento.**

---

## Cambios en vivo

La pantalla se actualiza sola cuando otra persona trabaja en los mismos tipos.

![Aviso de cambio hecho por otra persona](../recursos/img/tipos-movimiento/15-en-vivo.png)

**En el listado:**

- Cuando alguien crea un tipo, la pantalla muestra **Otra persona creó el tipo {código}.**
- Cuando alguien modifica un tipo, la fila se resalta unos segundos y aparece el aviso **Otra persona modificó el tipo {código}.**
- Cuando alguien elimina un tipo, la fila desaparece y aparece el aviso **Otra persona eliminó el tipo {código}.**

**En la ficha, mientras edita:**

- Si otra persona modifica el mismo tipo, la pantalla muestra **Otra persona modificó este tipo mientras lo editaba.** Pulse **Ver sus cambios** para revisar la versión nueva antes de guardar.
- Si otra persona elimina el tipo, la pantalla muestra **Otra persona eliminó este tipo. Ya no se puede guardar.** El botón **Guardar** queda deshabilitado.

Si se corta la conexión, la pantalla avisa que está reconectando y se actualiza cuando vuelve la conexión.

---

## Preguntas frecuentes

**¿Por qué no puedo guardar el tipo?**
Revise el resumen de errores en la parte de arriba de la ficha. Cada error lleva a su campo y a su pestaña. Los más comunes son un campo obligatorio vacío, un texto con coma o punto y coma en **Nombre** u **Observaciones**, o un concepto contable que exige centro de costos.

**¿Por qué aparece el error «Ya existe un tipo de movimiento con el código…»?**
Cada compañía no puede tener dos tipos con el mismo código. Elija otro código.

![Código duplicado](../recursos/img/tipos-movimiento/06-codigo-duplicado.png)

**¿Puedo cambiar el código de un tipo que ya existe?**
Sí. La pantalla le avisa antes de guardar que las plantillas de configuración reconocen el tipo por su código y podrían crear otro.

**¿Por qué no puedo cambiar la opción de un tipo que ya existe?**
La opción y la naturaleza se eligen al crear el tipo y no se cambian después. Si necesita otra opción, cree un tipo nuevo.

**¿Por qué no veo la pestaña Configuración Contable?**
La opción no usa contabilidad (48, 56, 101 y 110), o la compañía no lleva contabilidad.

**¿Por qué no aparece la casilla Permite documentos descuadrados?**
Solo aparece en la opción Asientos contables y en compañías que llevan contabilidad.

**¿Por qué no aparece el campo Comprobante?**
La compañía no lleva contabilidad.

**¿Por qué el consecutivo no se puede cambiar?**
Porque el tipo está ligado a otro: el consecutivo lo controla el movimiento ligado.

**¿Puedo importar o exportar tipos desde Excel?**
No. Esta pantalla no tiene importación ni exportación de Excel.

**¿Qué pasa si cambio un tipo mientras otra persona lo cambia?**
La pantalla le avisa. Revise los cambios de la otra persona antes de guardar. Ver [Cambios en vivo](#cambios-en-vivo).

---

[Regresar a Configuración](../readme.md)
