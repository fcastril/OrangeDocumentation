[Regresar a Gastos](../readme.md)

---

# Por Proveedores y Tipo Movimiento (informe)

![Static Badge](https://img.shields.io/badge/Tipo-Consulta-red)
![Static Badge](https://img.shields.io/badge/Module-Gastos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Consultas-blue)
![Static Badge](https://img.shields.io/badge/Opcion-248-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## Descripción

El informe **Por Proveedores y Tipo Movimiento** muestra lo causado a cada proveedor, agrupado por tipo de movimiento. En la vista **Detallado** ve cada documento de cada tipo; en la vista **Resumido** ve un total por tipo.

Los importes son los del gasto: no incluyen IVA ni retenciones.

## Acceso

1. En el menú principal, entre a **Gastos**, abra **Consultas y reportes** y elija **Por Proveedores y Tipo Movimiento**.

Permisos:

| Acción | Permiso que necesita |
|--------|----------------------|
| Ver el informe y consultar | Consultar sobre *Por Proveedores y Tipo Movimiento (248)* |
| Exportar a Excel o PDF | Exportar sobre *Por Proveedores y Tipo Movimiento (248)* |

Este informe tiene su propio permiso. Si su perfil no tiene **Consultar** sobre él, la pantalla muestra el título **Sin permiso** con el texto «Tu perfil no tiene Consultar sobre Por Proveedores y Tipo Movimiento. Pide acceso a un administrador.», aunque tenga acceso a otro informe de Gastos.

![Informe Por Proveedores y Tipo Movimiento en vista Detallado: filtros, totales del filtro y los documentos de cada proveedor por tipo](../recursos/img/consultas-por-proveedores-tipo-movimiento/01-detallado.png)

## Pantalla principal

- **Banda superior**: el periodo consultado y la hora de la consulta, con los botones **Exportar Excel** y **Exportar PDF**.
- **Filtros**: fecha inicial, fecha final, tipos de movimiento, proveedores, referencias de gasto, centros de costo, compradores, bodegas y el botón **Consultar**.
- **Vista**: **Detallado** (por defecto) o **Resumido**.
- **Totales del filtro**: proveedores, líneas, valor bruto, Vr. Dscto. y subtotal. El panel de totales no es desplegable.
- **Bloques por proveedor**: cada proveedor tiene su código, su nombre y el resumen de bruto, Vr. Dscto. y subtotal. Se muestran **5 proveedores por página**.

Columnas en **Detallado**: proveedor, tipo de movimiento, y para cada documento: Número, Fecha, Bruto, Vr. Dscto. y Subtotal.

Columnas en **Resumido**: proveedor y tipo de movimiento, con Bruto, Vr. Dscto. y Subtotal.

![Informe Por Proveedores y Tipo Movimiento en vista Resumido: cada proveedor con sus tipos de movimiento y sus subtotales](../recursos/img/consultas-por-proveedores-tipo-movimiento/02-resumido.png)

## Cómo consultar

1. Revise o cambie los filtros. Al entrar, el periodo por defecto es **desde hace un mes hasta hoy**. La pantalla no consulta sola.
2. Pulse **Consultar**.
3. Revise los totales y los bloques por proveedor. Al cambiar entre **Detallado** y **Resumido**, el informe se vuelve a consultar con los filtros ya aplicados.

Reglas de los filtros:

- **Fecha inicial** y **fecha final** son obligatorias. La inicial no puede ser posterior a la final, y la final no puede ser futura.
- El periodo no puede superar **366 días**.
- Los demás filtros son opcionales. Vacío significa todos. Cada uno admite hasta 50 elementos.
- Cambiar un filtro no consulta: hay que pulsar **Consultar**.

Qué entra y qué no:

- Entran solo los documentos de **Causación de Gastos**.
- Solo entran los proveedores con un tercero válido.
- Los documentos **anulados nunca aparecen** ni suman.
- Las **devoluciones y notas crédito** salen en negativo y restan. Los totales son netos.

## Exportar

1. Con el informe consultado, pulse **Exportar Excel** o **Exportar PDF**. Los botones se activan solo cuando la consulta trae resultados.
2. El archivo usa los **filtros aplicados** y la vista que esté mostrando.
3. El Excel se descarga como `informe-gastos-por-proveedores-tipo-movimiento_{fecha inicial}_{fecha final}.xlsx`; el PDF se abre en una pestaña nueva con el nombre `informe-gastos-por-proveedores-tipo-movimiento_{fecha inicial}_{fecha final}.pdf`.

Topes de exportación:

| Formato | Máximo de filas |
|---------|-----------------|
| Excel | 50.000 |
| PDF | 4.000 |

Si el resultado supera el máximo, no se genera el archivo y el sistema indica el límite. Acote el periodo o los filtros, o exporte a Excel.

## Diferencias con el informe anterior

- **Periodo**: el máximo es ahora **366 días**.
- **Devoluciones y notas crédito**: salen en negativo y restan en los totales.
- **Permiso propio**: antes este informe usaba el permiso del informe 246. Ahora tiene su propio permiso sobre la opción 248.
- **Cada usuario ve lo suyo**: cada exportación usa los filtros de quien la pide.
- **Importes**: en Excel los valores salen como números.

## Preguntas frecuentes

**¿Por qué veo el informe 246 pero no este?**
Cada informe tiene su propio permiso. Pida a un administrador el permiso Consultar sobre la opción 248.

**¿Por qué no aparecen algunos proveedores?**
Solo aparecen los proveedores con un tercero válido y con documentos de Causación de Gastos en el periodo.

**¿Por qué no veo IVA ni retenciones?**
Este informe muestra los importes del gasto. Para ver IVA y retenciones por documento, use el informe de Causación de Gastos.
