[Regresar al Inicio](../README.md)

---

# GASTOS (V2026)

Manuales de las pantallas de Gastos en la nueva versión.

## Maestros

- [Maestro de Gastos](maestros/maestro-de-gastos.md): lista de las referencias de gasto con búsqueda y filtros por estado y subgrupo, cómo crear, editar, inactivar y eliminar una referencia, y cómo importar referencias desde Excel.
  - [Detalle de una referencia de gasto](maestros/maestro-de-gastos-detalle.md): los datos de la referencia, la configuración contable y las referencias por proveedor.
- [Proveedores](maestros/proveedores.md): lista de los proveedores (los mismos de Compras), cómo crearlos o reutilizar un tercero existente, editarlos con sus contactos, logo y adjuntos, eliminarlos y exportar o importar desde Excel.
  - Envío a SIIGO: el proveedor se envía solo al guardar y el botón **Enviar a SIIGO** sirve para reenviarlo (sección *Enviar a SIIGO* del manual).
- [Compradores](maestros/compradores.md): lista de los compradores, cómo crearlos, editarlos con su logo y adjuntos, eliminarlos y exportar o importar desde Excel.

## Consultas y reportes

- [Causación de Gastos (informe)](consultas/causacion-gastos.md): lo causado documento por documento en un periodo, con totales por tipo de movimiento, devoluciones en negativo, búsqueda y exportar a Excel o PDF.
- [Por Proveedores y Referencias](consultas/por-proveedores-referencias.md): lo causado a cada proveedor por referencia de gasto, en vista Detallada o Resumida, sin IVA ni retenciones.
- [Por Proveedores y Tipo Movimiento](consultas/por-proveedores-tipo-movimiento.md): lo causado a cada proveedor por tipo de movimiento, con cada documento o solo el total por tipo.
- [Por Tipo Movimiento y Referencias](consultas/por-tipo-movimiento-referencias.md): lo causado por tipo de movimiento y referencia, en vista Detallada o la nueva vista Resumida.
- [Por Tipo Movimiento](consultas/movimientos-por-tipo.md): los documentos de los tipos de movimiento que elija, con totales por tipo y exportar a Excel o PDF.

Los informes admiten hasta 366 días por consulta, salvo Por Tipo Movimiento, que admite 1 mes (31 días). Todos exportan con topes de 50.000 filas en Excel y 4.000 en PDF, y cada uno tiene su propio permiso de Consultar y de Exportar.

## Movimientos

- [Causación de Gastos: enviar el documento soporte a SIIGO](movimientos/causacion-gastos-documento-soporte-siigo.md): requisitos del documento soporte, cómo enviarlo a SIIGO, qué significa cada estado y las preguntas frecuentes. [pendiente: pantalla 102]
