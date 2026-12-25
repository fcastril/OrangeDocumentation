[Regresar a Gastos](../readme.md)

---

# Por Proveedores y Referencias (informe)

![Static Badge](https://img.shields.io/badge/Tipo-Consulta-red)
![Static Badge](https://img.shields.io/badge/Module-Gastos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Consultas-blue)
![Static Badge](https://img.shields.io/badge/Opcion-246-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## Descripción

El informe **Por Proveedores y Referencias** muestra lo causado a cada proveedor, agrupado por referencia de gasto (por ejemplo, arrendamiento o servicios). Sirve para saber cuánto se ha gastado con cada proveedor en cada concepto.

Tiene dos vistas: **Detallado**, con cada línea de gasto, y **Resumido**, con un total por referencia. Los importes son los del gasto: no incluyen IVA ni retenciones.

## Acceso

1. En el menú principal, entre a **Gastos**, abra **Consultas y reportes** y elija **Por Proveedores y Referencias**.

Permisos:

| Acción | Permiso que necesita |
|--------|----------------------|
| Ver el informe y consultar | Consultar sobre *Por Proveedores y Referencias (246)* |
| Exportar a Excel o PDF | Exportar sobre *Por Proveedores y Referencias (246)* |

Cada informe tiene su propio permiso. Si su perfil no tiene **Consultar**, la pantalla muestra el título **Sin permiso** con el texto «Tu perfil no tiene Consultar sobre Por Proveedores y Referencias. Pide acceso a un administrador.» y no carga datos.

![Informe Por Proveedores y Referencias en vista Detallado: filtros, totales del filtro y las líneas de cada proveedor](../recursos/img/consultas-por-proveedores-referencias/01-detallado.png)

## Pantalla principal

- **Banda superior**: el periodo consultado y la hora de la consulta, con los botones **Exportar Excel** y **Exportar PDF**.
- **Filtros**: fecha inicial, fecha final, tipos de movimiento, proveedores, referencias de gasto, centros de costo, compradores, bodegas y el botón **Consultar**.
- **Vista**: **Detallado** (por defecto) o **Resumido**.
- **Totales del filtro**: proveedores, líneas, valor bruto, Vr. Dscto. y subtotal. El panel de totales no es desplegable.
- **Bloques por proveedor**: cada proveedor aparece con su código, su nombre y el resumen de bruto, Vr. Dscto. y subtotal. Se muestran **5 proveedores por página**.

Columnas en **Detallado**: proveedor, referencia, y para cada línea: Tipo, Número, Fecha, Cantidad, Valor, Bruto, Vr. Dscto. y Subtotal.

Columnas en **Resumido**: proveedor y referencia, con Bruto, Vr. Dscto. y Subtotal.

![Informe Por Proveedores y Referencias en vista Resumido: un bloque por proveedor con sus referencias y sus subtotales](../recursos/img/consultas-por-proveedores-referencias/02-resumido.png)

## Cómo consultar

1. Revise o cambie los filtros. Al entrar, el periodo por defecto es **desde hace un mes hasta hoy**. La pantalla no consulta sola.
2. Pulse **Consultar**.
3. Revise los totales y los bloques por proveedor. Para cambiar de vista, pulse **Resumido** o **Detallado**: el informe se vuelve a consultar con los filtros que ya tenía aplicados.

Reglas de los filtros:

- **Fecha inicial** y **fecha final** son obligatorias. La inicial no puede ser posterior a la final, y la final no puede ser futura.
- El periodo no puede superar **366 días**.
- Los filtros de selección (tipos, proveedores, referencias, centros de costo, compradores y bodegas) son opcionales. Vacío significa todos. Cada uno admite hasta 50 elementos.
- Cambiar un filtro no consulta: hay que pulsar **Consultar**.

Qué entra y qué no:

- Entran solo los documentos de **Causación de Gastos**.
- Solo entran los proveedores con un tercero válido.
- Los documentos **anulados nunca aparecen** ni suman.
- Las **devoluciones y notas crédito** salen en negativo y restan. Los totales son netos.

## Exportar

1. Con el informe consultado, pulse **Exportar Excel** o **Exportar PDF**. Los botones se activan solo cuando la consulta trae resultados.
2. El archivo usa los **filtros aplicados**, no los que tenga escritos sin consultar, y la vista que esté mostrando.
3. El Excel se descarga como `informe-gastos-por-proveedores-referencias_{fecha inicial}_{fecha final}.xlsx`; el PDF se abre en una pestaña nueva con el nombre `informe-gastos-por-proveedores-referencias_{fecha inicial}_{fecha final}.pdf`.

Topes de exportación:

| Formato | Máximo de filas |
|---------|-----------------|
| Excel | 50.000 |
| PDF | 4.000 |

Si el resultado supera el máximo, no se genera el archivo y el sistema indica el límite. Acote el periodo o los filtros, o exporte a Excel.

## Diferencias con el informe anterior

- **Periodo**: antes había un límite de 31 días en algunos informes y sin límite en otros. Ahora el máximo es **366 días** en todos.
- **Devoluciones y notas crédito**: ahora salen en negativo y restan en los totales.
- **Permisos por opción**: el informe tiene su propio permiso. Antes los informes 248 y 249 dependían del permiso de este informe.
- **Cada usuario ve lo suyo**: cada exportación usa los filtros de quien la pide, no los del último que consultó.
- **Importes**: en Excel los valores salen como números.

## Preguntas frecuentes

**¿Por qué no aparecen algunos proveedores?**
Solo aparecen los proveedores con un tercero válido y con documentos de Causación de Gastos en el periodo.

**¿Por qué el subtotal de un proveedor no coincide con lo que veo en la página?**
Los subtotales son del filtro completo. La página muestra 5 proveedores a la vez.

**¿Por qué no veo IVA ni retenciones?**
Este informe muestra los importes del gasto. Para ver IVA y retenciones por documento, use el informe de Causación de Gastos.

**No me deja consultar y aparece «Sin permiso».**
Su perfil no tiene el permiso Consultar sobre este informe. Pida a un administrador que lo asigne.
