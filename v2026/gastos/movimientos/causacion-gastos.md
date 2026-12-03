[Regresar a Gastos](../readme.md)

---

# 🧾 Causación de Gastos

![Static Badge](https://img.shields.io/badge/Tipo-Movimiento-red)
![Static Badge](https://img.shields.io/badge/Module-Gastos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Movimientos-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Causación%20de%20Gastos-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## 📋 Descripción

La **causación** registra un gasto del proveedor cuando llega su factura o documento de soporte. Cada causación tiene los datos del proveedor, las referencias de gasto que compró, los impuestos y las retenciones.

Al **cerrar** la causación, Orange genera el asiento contable y la cuenta por pagar al proveedor, según el tipo de causación que eligió. La cuenta por pagar aparece en la cartera del proveedor.

Cada línea puede venir de una **Solicitud de Gastos** (pantalla de la opción 101). Así el gasto queda ligado al compromiso: la solicitud descuenta lo que se causa y muestra cuánto falta. Las líneas también pueden registrarse sin solicitud.

## 🎯 Acceso

1. En el menú principal, entre a **Gastos**, abra **Movimientos** y elija **Causación de Gastos**.

Permisos:

| Acción | Permiso que necesita |
|--------|----------------------|
| Ver el listado y las causaciones | Consultar sobre *Causación de Gastos* |
| Crear una causación | Crear |
| Editar una causación abierta | Actualizar |
| Cerrar una causación | Actualizar |
| Editar una causación cerrada | El permiso para editar documentos cerrados, con el periodo abierto |
| Anular | Anular |
| Eliminar | Eliminar |
| Imprimir | Imprimir |
| **Traer solicitud** | Consultar también sobre *Solicitud de Gastos* |
| Subir o quitar adjuntos de una causación abierta | Actualizar |

Solo verá los tipos de causación que su perfil tiene autorizados. Para ver la pantalla de solicitudes necesita el permiso de la opción 101.

![Listado de causaciones con filtros, tarjetas de resumen y tabla](../recursos/img/causacion-gastos/01-listado.png)

## 🖥️ Pantalla principal

El listado muestra las causaciones de su compañía, de la más reciente a la más antigua, de 25 en 25.

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **Nueva causación** | Crea una causación. |
| Filtros | **Desde**, **Hasta** (máximo 366 días), **Tipo de movimiento**, **Proveedor**, **Estado** (puede elegir varios), **Documento o número** y el interruptor **Con solicitud ligada**. |
| Columna **Solicitudes ligadas** | Las solicitudes de gasto a las que están ligadas las líneas. |
| Acciones de cada fila | **Ver**, **Editar**, **Imprimir**, **Anular** y **Eliminar**. Solo aparecen las que su perfil puede usar. |

**¿No ve algún botón?** Depende de los permisos de su perfil. Consulte la tabla de la sección *Acceso*.

## ➕ Crear una causación

1. Pulse **Nueva causación**.
2. Elija el **Tipo de causación**. Es obligatorio, y el formulario cambia según el tipo que elija. Con líneas guardadas, el tipo ya no se puede cambiar.
3. Elija el **proveedor**, el **comprador** y la **fecha**. La fecha debe estar en un periodo abierto y no puede ser anterior a la de la solicitud que va a ligar.
4. Escriba el **documento de referencia**: el número de la factura o soporte del proveedor. Si ese proveedor ya usó el mismo número, el sistema lo avisa, pero no le impide guardar.
5. Al elegir el proveedor, la causación toma su descuento, sus días de plazo y sus retenciones.
6. Agregue las líneas. Para cada una:
   - elija la **referencia de gasto**;
   - escriba la **cantidad** y el **valor**;
   - revise el **descuento**, el **IVA** y el **centro de costos**;
7. Pulse **Agregar línea** para guardar cada línea. Las líneas no se guardan solas. El número de la causación lo asigna el sistema.

Todo el flujo se puede hacer con el teclado.

![Causación abierta CG-1245 con líneas ligadas a solicitudes de gasto](../recursos/img/causacion-gastos/02-crear.png)

## 🔗 Ligar una línea a una solicitud de gasto

Hay dos formas:

- **Traer solicitud:** el botón siempre aparece, pero se activa cuando elige el proveedor. Al pulsarlo verá sus solicitudes cerradas que aún tengan saldo. Marque las líneas y la cantidad que quiere causar. Puede incluir las solicitudes vencidas con la casilla **Incluir solicitudes vencidas**. Para ver esas solicitudes su perfil necesita *Consultar* sobre Solicitud de Gastos (opción 101); sin ese permiso, el diálogo muestra el aviso *No se pudieron cargar las solicitudes de gasto.*
- **Solicitud de gasto** en la línea: si ya conoce la solicitud, indíquela en la línea.

Al ligar, la línea toma de la solicitud su centro de costos, valor, descuento e IVA. La cantidad sí puede cambiarla, pero no puede pasar del saldo de la solicitud.

La pestaña **Solicitudes de gasto** de la causación muestra las solicitudes a las que están ligadas sus líneas.

![Diálogo Traer solicitud con las solicitudes cerradas del proveedor y sus líneas con saldo](../recursos/img/causacion-gastos/03-traer-solicitud.png)

### ¿Qué puede salir mal?

| Mensaje | Qué significa | Qué hacer |
|---------|---------------|-----------|
| *Elige el tipo de causación.* | Falta el tipo. | Elija un tipo de la lista. |
| *Elige la referencia de gasto.* | La línea no tiene referencia. | Escriba el código o nombre del gasto y elija uno. |
| *La referencia elegida no es una referencia de gasto.* | La referencia es de otro tipo. | Elija una referencia de gasto. |
| *Tu perfil no está autorizado para este tipo de causación.* | El tipo no está en sus permisos. | Pida acceso a un administrador. |
| *Este tipo de causación no admite solicitudes: quita la solicitud de la línea.* | El tipo no permite ligar solicitudes. | Quite la solicitud de la línea. |
| *La cantidad (n) supera el saldo de la solicitud (m).* | Está causando más de lo que falta en la solicitud. | Baje la cantidad al saldo. |
| *La referencia de gasto no está en la solicitud.* | La referencia no coincide con la de la solicitud. | Elija la referencia de la solicitud o quite la solicitud de la línea. |
| *El valor unitario (n) es distinto al de la solicitud (m).* | El valor no coincide con la solicitud. | Ponga el valor de la solicitud. |
| *El descuento / el IVA / el centro de costos / la bodega es distinto al de la solicitud.* | Ese dato no coincide con la solicitud. | Corrija el dato o use **Traer solicitud**. |
| *La solicitud de gasto no existe, no es de Solicitud de Gastos o es de otra compañía.* | La solicitud no se puede usar. | Revise la solicitud elegida. |
| *La solicitud no se puede ligar (motivo). Esta regla no admite autorización.* | La solicitud no cumple una condición para ligarse (por ejemplo, no está cerrada). | Revise el estado de la solicitud. |
| *Otra causación está usando el saldo de esta solicitud en este momento. Reintenta.* | Otro usuario causa la misma solicitud. | Espere unos segundos y reintente. |
| *La fecha de la causación es anterior a la de la solicitud.* | La fecha es anterior. | Cambie la fecha de la causación. |
| *El impuesto no está vigente a la fecha de la causación.* | El impuesto venció a esa fecha. | Cambie la fecha o pida al administrador que actualice el impuesto. |
| *La causación o la solicitud están ocupadas. Reintenta en unos segundos.* | Otro usuario guarda estos datos. | Espere unos segundos y reintente. |

## 💰 Retenciones, flete y otros valores

- Las retenciones del proveedor se calculan solo si el subtotal de las líneas alcanza la base de la retención. Retención en la fuente y retención de ICA se calculan sobre el subtotal; la retención de IVA sobre el IVA.
- **Seguro y fletes** y **Otros valores** se suman al total.
- La pantalla, el cierre y la impresión muestran los mismos valores.

## ✏️ Editar una causación

1. Abra la causación desde el listado con la acción **Editar** de su fila. Dentro de la causación no hay botón *Editar*: si su perfil tiene el permiso, cambia los datos y las líneas directamente.
2. Cambie los datos o las líneas. Para una línea nueva pulse **Agregar línea**; para una existente, pulse **Guardar cambios** al terminar. Las líneas no se guardan solas.

Reglas:

- No se puede cambiar el **proveedor** si hay líneas ligadas a una solicitud de gasto.
- Si una línea está ligada a una solicitud, no puede cambiar su proveedor ni su referencia de gasto. Quítela de la solicitud primero.
- Si otro usuario cambió la causación mientras usted la editaba, el sistema no guarda su cambio. Actualice la pantalla y vuelva a hacer el cambio.

## ✅ Cerrar una causación

1. Abra la causación con al menos una línea.
2. Pulse **Cerrar transacción**. En el diálogo «¿Cerrar [número]? Quedará contabilizado y de solo lectura.», confirme.

Al cerrar:

- la causación queda de solo lectura;
- se guarda el **asiento contable** del tipo de causación;
- si el tipo genera cuenta por pagar, la cuenta aparece en la **cartera del proveedor**;
- las unidades causadas se descuentan del saldo de la solicitud ligada.

Si el asiento no cuadra, el cierre se rechaza y la causación queda abierta, sin cambios a medias.

La pestaña **Contabilidad** siempre está visible. Si el documento aún no tiene asiento, la pestaña muestra *Este documento aún no tiene asiento contable*, sin filas. El asiento se recalcula con cada línea guardada y al cerrar.

Una causación cerrada puede imprimirse. En ella no se pueden agregar archivos.

## ⛔ Anular una causación

1. Abra la causación o use **Anular** en el listado.
2. Escriba el motivo y confirme.

Si la causación tiene una solicitud ligada, el aviso le dice que se liberan unidades de solicitudes de gasto: el saldo de la solicitud vuelve a estar disponible y las pantallas abiertas se actualizan.

**No se puede anular** si la causación tiene pagos aplicados. Anule primero esos pagos en Tesorería y luego anule la causación.

## 🗑️ Eliminar una causación

1. Use **Eliminar** en el listado o dentro de la causación. Para confirmar, escriba en el campo **Número del documento** el número de la causación tal como aparece en su título; el botón **Eliminar** se habilita cuando coincide.

Solo se puede eliminar una causación **sin documentos dependientes**. Si tiene pagos u otros documentos ligados, el sistema no la elimina. En ese caso, use **Anular**.

Eliminar requiere el permiso *Eliminar*. El diálogo pide confirmar la eliminación con sus líneas y adjuntos. Si la causación tenía una solicitud ligada, el aviso indica que la solicitud queda libre.

## 🖨️ Imprimir

Puede imprimir una causación cerrada y no anulada, en tamaño carta o A4. El formato muestra los valores, retenciones, valor en letras, el detalle contable y el texto de *Causación de Gastos*. Se distingue entre original y copia.

Si la causación tiene demasiadas líneas para el PDF, el aviso le pide usar **Imprimir** para verla completa.

## 📎 Adjuntos

Puede adjuntar archivos de hasta **10 MB** por causación mientras esté abierta, con el permiso *Actualizar*. Para quitar un adjunto también necesita *Actualizar*. En una causación cerrada no se pueden agregar archivos. Si el archivo supera el cupo, aparece el mensaje *El archivo supera el cupo de 10 MB de la causación.*

## 🔄 Cambios de otros usuarios (en vivo)

- Si otro usuario crea, modifica o elimina una causación, la lista se actualiza sola.
- Si está viendo una causación que otro modificó, aparece un aviso para que actualice la pantalla y vea los cambios.
- Si otro usuario anula o elimina una causación que usted creó, usted recibe un aviso.
- Al causar o anular una solicitud, las pantallas abiertas de la solicitud se actualizan.

## ❓ Preguntas frecuentes

**¿Por qué no veo la opción en el menú?**  
Su perfil no tiene el permiso *Consultar* sobre Causación de Gastos. Pida acceso a un administrador.

**¿Por qué el botón Traer solicitud está deshabilitado?**  
Elija primero el proveedor. El botón siempre está visible, pero solo se activa con un proveedor elegido.

**¿Por qué el diálogo dice que no se pudieron cargar las solicitudes de gasto?**  
Su perfil necesita el permiso *Consultar* sobre Solicitud de Gastos. Pida acceso a un administrador.

**¿Por qué el proveedor no aparece con solicitudes?**  
Solo se listan solicitudes cerradas, no anuladas y con saldo mayor a cero.

**¿Puedo causar un gasto sin solicitud?**  
Sí, si el tipo de causación lo permite. Las líneas sin solicitud se registran igual.

**¿Qué pasa con el saldo si anulo una causación?**  
Si tenía una solicitud ligada, la solicitud recupera ese saldo.

**¿Por qué la pestaña Contabilidad no muestra filas?**  
Mientras el documento no tiene asiento, la pestaña dice *Este documento aún no tiene asiento contable*. El asiento se recalcula con cada línea guardada y al cerrar. Si el asiento no es el que espera, consulte con el administrador.

## 📚 Relacionado

- [Solicitud de Gastos](solicitud-gastos.md): el compromiso de compra que se liga a la causación.
- [Causación de Gastos: enviar el documento soporte a SIIGO](causacion-gastos-documento-soporte-siigo.md): envío del documento soporte a SIIGO.
- [Maestro de Gastos](../maestros/maestro-de-gastos.md): las referencias de gasto de las líneas.
- [Proveedores de Gastos](../maestros/proveedores.md): los proveedores y sus retenciones.
- [Manejo general de la información](../../Generales/manejo-general-informacion.md)
