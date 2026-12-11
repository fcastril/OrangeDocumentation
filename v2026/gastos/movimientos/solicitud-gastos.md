[Regresar a Gastos](../readme.md)

---

# 📝 Solicitud de Gastos

![Static Badge](https://img.shields.io/badge/Tipo-Movimiento-red)
![Static Badge](https://img.shields.io/badge/Module-Gastos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Movimientos-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Solicitud%20de%20Gastos-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## 📋 Descripción

Una **solicitud de gasto** es el compromiso de compra de un gasto o servicio con un proveedor: qué se va a pagar, a quién, por cuánto y cuándo. No mueve inventario ni cartera.

Desde la solicitud, la **Causación de Gastos** registra el gasto cuando llega la factura del proveedor. Cada causación descuenta de la solicitud lo que causa, y la solicitud muestra cuánto falta por causar.

En esta pantalla puede:

- crear, revisar, editar, cerrar, anular o eliminar solicitudes;
- ver cuánto se ha causado de cada línea y qué causaciones tocan la solicitud;
- adjuntar archivos a la solicitud.

## 🎯 Acceso

1. En el menú principal, entre a **Gastos**, abra **Movimientos** y elija **Solicitud de Gastos**.

Permisos:

| Acción | Permiso que necesita |
|--------|----------------------|
| Ver el listado y las solicitudes | Consultar sobre *Solicitud de Gastos* |
| Crear una solicitud | Crear |
| Editar una solicitud abierta | Actualizar |
| Subir o quitar adjuntos de una solicitud abierta | Actualizar |
| Cerrar una solicitud | Actualizar |
| Editar una solicitud cerrada | El permiso para editar documentos cerrados, con el periodo abierto |
| Anular una solicitud | Anular |
| Eliminar una solicitud | Eliminar |
| Imprimir | Imprimir |

Sin el permiso **Consultar** la opción no aparece en el menú. Además, solo verá los tipos de solicitud que su perfil tiene autorizados.

![Listado de solicitudes de gasto con filtros, tarjetas de resumen y tabla](../recursos/img/solicitud-gastos/01-listado.png)

## 🖥️ Pantalla principal

El listado muestra las solicitudes de su compañía, de la más reciente a la más antigua, de 25 en 25.

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **Nueva solicitud** | Crea una solicitud. |
| **Desde** y **Hasta** | Rango de fechas del listado. No puede superar 12 meses. |
| **Tipo de solicitud**, **Proveedor**, **Comprador**, **Estado** y **Número** | Filtran el listado. El número es el consecutivo de la solicitud. |
| **Causación** | Filtra por estado: *Sin causar*, *Causada parcialmente* o *Causada*. Para usar este filtro debe indicar un rango de fechas. |
| Tarjetas de resumen | Cuántas solicitudes están causadas o sin causar, cuántas unidades faltan por causar y cuál es el valor pendiente. |
| Columna **Solicitud** | Número de la solicitud. Al pulsarlo se abre. |
| Columna **Solicitada** / **Causada** | Cantidad pedida en la solicitud y cantidad ya causada. |
| Columna **Causación** | Estado de la solicitud (ver *Estados de causación*). |
| Acciones de cada fila | **Ver**, **Editar**, **Imprimir**, **Anular** y **Eliminar**. Solo aparecen las que su perfil puede usar. |

### Estados de causación

| Estado | Significado |
|--------|-------------|
| **Sin causar** | Ninguna unidad de la solicitud se ha causado. |
| **Causada parcialmente** | Una parte de las unidades ya se causó. |
| **Causada** | Todas las unidades se causaron. |
| **Sin causación: la solicitud está anulada** | La solicitud fue anulada. Ya no tiene estado de causación. |

**¿No ve algún botón?** Depende de los permisos de su perfil. Consulte la tabla de la sección *Acceso*.

## ➕ Crear una solicitud

1. Pulse **Nueva solicitud**.
2. Elija el **Tipo de solicitud**. Es obligatorio.
3. Elija el **proveedor**, el **comprador** y la **fecha**. La fecha debe estar en un periodo abierto. Al elegir el proveedor, la solicitud toma su descuento comercial y sus días de plazo, y calcula la fecha de entrega.
4. Agregue las líneas. Para cada una:
   - elija la **referencia de gasto** (escriba su código o nombre);
   - escriba la **cantidad** y el **valor**. Si la referencia no tiene valor, la solicitud sugiere el valor que tiene ese proveedor;
   - revise el **descuento** y el **IVA**. El sistema los calcula según el tipo y el impuesto vigente.
5. Pulse **Agregar línea** para guardar cada línea. Las líneas no se guardan solas. El número de la solicitud lo asigna el sistema.
6. Para cerrar la solicitud necesita al menos una línea.

Todo el flujo se puede hacer con el teclado.

![Solicitud abierta SG-250 con su encabezado y la tabla de líneas](../recursos/img/solicitud-gastos/02-crear.png)

### ¿Qué puede salir mal?

| Mensaje | Qué significa | Qué hacer |
|---------|---------------|-----------|
| *Elige el tipo de solicitud.* | Falta el tipo. | Elija un tipo de la lista. |
| *Elige la referencia de gasto.* | La línea no tiene referencia. | Escriba el código o nombre del gasto y elija uno. |
| *La referencia elegida no es una referencia de gasto.* | La referencia es de otro tipo (por ejemplo, un producto de inventario). | Elija una referencia de gasto. |
| *La referencia de gasto debe tener una sola variante: revisa el Maestro de Gastos.* | La referencia tiene más de una variante. | Pida al administrador que la revise en el Maestro de Gastos. |
| *Esta referencia no se puede usar en una solicitud de gasto. Elige otra.* | La referencia no está permitida en este tipo. | Elija otra referencia. |
| *El tipo de solicitud no tiene bodega configurada: pida al administrador que la defina.* | El tipo no tiene bodega asignada. | Pida al administrador que la configure. |
| *Tu perfil no está autorizado para este tipo de solicitud.* | El tipo no está en sus permisos. | Pida acceso a un administrador. |
| El proveedor no se puede usar | El proveedor está inactivo. | Elija otro proveedor o pida al administrador que lo revise. |
| *El impuesto no está vigente a la fecha de la solicitud.* | El impuesto de la referencia venció a la fecha elegida. | Cambie la fecha o pida al administrador que actualice el impuesto. |
| *La solicitud no se puede cambiar en su estado o periodo actual.* | La solicitud está cerrada o su periodo está cerrado. | Revise el periodo y sus permisos. |
| *Ya existe una solicitud con ese número para este tipo.* | Otro usuario usó ese número al mismo tiempo. | Intente guardar de nuevo. |
| *La solicitud está ocupada. Reintenta en unos segundos.* | Otro usuario guarda esta solicitud en este momento. | Espere unos segundos y reintente. |

## ✏️ Editar una solicitud

1. Abra la solicitud desde el listado con la acción **Editar** de su fila. Dentro de la solicitud no hay botón *Editar*: si su perfil tiene el permiso, cambia los datos y las líneas directamente.
2. Cambie los datos o las líneas. Para una línea nueva pulse **Agregar línea**; para una existente, pulse **Guardar cambios** al terminar. Las líneas no se guardan solas.

Reglas:

- **Cantidad:** no puede bajar de lo que ya se causó. Si ya se causaron 8 unidades, la cantidad mínima es 8.
- **Líneas:** no puede quitar una línea que ya tiene causaciones.
- **Proveedor:** no se puede cambiar si la solicitud tiene causaciones.
- **Solicitud cerrada:** solo se edita si su perfil tiene el permiso *Editar documentos cerrados* y el periodo está abierto.

Si otro usuario cambió la solicitud mientras usted la editaba, el sistema no guarda su cambio y le avisa. Actualice la pantalla para ver la versión nueva y vuelva a hacer el cambio.

## ✅ Cerrar una solicitud

1. Abra la solicitud con al menos una línea.
2. Pulse **Cerrar solicitud** y confirme.

Al cerrar, la solicitud queda de solo lectura y ya puede ser usada en la Causación de Gastos. Cerrar **no** genera asientos contables ni cuentas por pagar: eso ocurre cuando se cierra la causación.

Una solicitud cerrada puede imprimirse. Sus adjuntos se pueden ver y descargar, pero no agregar ni quitar.

## ⛔ Anular una solicitud

1. Abra la solicitud o use **Anular** en el listado.
2. Escriba el motivo y confirme.

El aviso le dice cuántas causaciones están ligadas. Anular **no** cambia lo que ya se causó: libera las unidades que aún faltaban por causar. Una solicitud anulada no se puede volver a usar para causar.

## 🗑️ Eliminar una solicitud

1. Use **Eliminar** en el listado o dentro de la solicitud. Para confirmar, escriba el prefijo y el consecutivo de la solicitud tal como aparecen en su título («prefijo-consecutivo») y pulse **Eliminar solicitud**.

Solo se puede eliminar una solicitud **sin causaciones**. Si tiene causaciones ligadas, el sistema no la elimina y le indica cuántas tiene. En ese caso, use **Anular**.

Eliminar requiere el permiso *Eliminar*.

## 🔗 Causaciones ligadas

Dentro de la solicitud, la pestaña **Causaciones ligadas** muestra las causaciones que tocan esta solicitud, con las columnas **Tipo**, **Número**, **Fecha** y **Cantidad**. El número es solo texto: no se puede pulsar para abrir la causación.

![Solicitud cerrada SG-248 con la pestaña Causaciones ligadas abierta](../recursos/img/solicitud-gastos/03-causaciones-ligadas.png)

Si la fecha de entrega ya pasó y faltan unidades por causar, la solicitud muestra un aviso con la fecha y la cantidad pendiente.

## 🖨️ Imprimir

Desde el listado (**Imprimir**) o dentro de la solicitud, puede imprimir la solicitud en tamaño **Carta** o **A4**, como **Original** o **Copia**. Con **Imprimir** la envía a la impresora; con **Ver PDF** la abre en una pestaña nueva del navegador, desde donde puede imprimirla o guardarla. El formato muestra los valores, el valor en letras y los textos de *Solicitud de Gasto*.

Solo se imprimen solicitudes **cerradas y no anuladas**. Para imprimir necesita el permiso *Imprimir*.

## 📎 Adjuntos

Puede adjuntar archivos de hasta **10 MB** por solicitud mientras esté abierta, con el permiso *Actualizar*. Para quitar un adjunto también necesita *Actualizar*. En una solicitud cerrada o anulada los adjuntos solo se ven y se descargan.

Si el archivo supera el cupo, aparece el mensaje *El archivo supera el cupo de 10 MB de la solicitud.*

## 🔄 Cambios de otros usuarios (en vivo)

- Si otro usuario crea, modifica o elimina una solicitud, la lista se actualiza sola.
- Si está viendo una solicitud que otro modificó, aparece el aviso *[usuario] modificó esta solicitud. Actualiza para ver los cambios.*
- Si otro la eliminó, el aviso le pide volver al listado.
- Si otro la anuló, el aviso le pide actualizar para ver su estado.
- Si otro usuario anula o elimina una solicitud que usted creó, usted recibe un aviso.

## ❓ Preguntas frecuentes

**¿Por qué no veo la opción en el menú?**  
Su perfil no tiene el permiso *Consultar* sobre Solicitud de Gastos. Pida acceso a un administrador.

**¿Por qué no aparece mi tipo de solicitud?**  
Solo aparecen los tipos autorizados para su perfil.

**¿La solicitud genera contabilidad o cuentas por pagar?**  
No. La solicitud solo compromete el gasto. La contabilidad y la cartera del proveedor se generan al cerrar la **Causación de Gastos**.

**¿Qué pasa si anulo una solicitud que ya tiene causaciones?**  
Las causaciones ya hechas no cambian. Solo se libera lo que faltaba por causar.

**¿Puedo editar una solicitud que ya tiene causaciones?**  
Sí, si está abierta. Pero no puede bajar la cantidad por debajo de lo causado, quitar líneas causadas ni cambiar el proveedor. Las causaciones ya hechas no cambian. Al causar, el sistema revisa que la línea coincida con la solicitud en valor, descuento, IVA y centro de costos.

**¿Puedo importar o exportar solicitudes desde Excel?**  
Por ahora no. Esta pantalla no tiene importación ni exportación.

## 📚 Relacionado

- [Causación de Gastos](causacion-gastos.md): registrar el gasto cuando llega la factura del proveedor, con o sin solicitud ligada.
- [Maestro de Gastos](../maestros/maestro-de-gastos.md): las referencias de gasto que se usan en las líneas.
- [Proveedores de Gastos](../maestros/proveedores.md): los proveedores de la solicitud.
- [Manejo general de la información](../../Generales/manejo-general-informacion.md)
