[Regresar a Gastos](../readme.md)

---

# Por Tipo Movimiento y Referencias (informe)

![Static Badge](https://img.shields.io/badge/Tipo-Consulta-red)
![Static Badge](https://img.shields.io/badge/Module-Gastos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Consultas-blue)
![Static Badge](https://img.shields.io/badge/Opcion-249-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## Descripción

El informe **Por Tipo Movimiento y Referencias** muestra lo causado a cada proveedor, agrupado por tipo de movimiento y, dentro de cada tipo, por referencia de gasto.

Tiene dos vistas:

- **Detallado** (por defecto): por proveedor, luego por tipo de movimiento, con cada documento y su referencia.
- **Resumido**: por tipo de movimiento y referencia, con el **TOTAL GENERAL** al final. Esta vista es nueva frente al informe anterior.

Los importes son los del gasto: no incluyen IVA ni retenciones.

## Acceso

1. En el menú principal, entre a **Gastos**, abra **Consultas y reportes** y elija **Por Tipo Movimiento y Referencias**.

Permisos:

| Acción | Permiso que necesita |
|--------|----------------------|
| Ver el informe y consultar | Consultar sobre *Por Tipo Movimiento y Referencias (249)* |
| Exportar a Excel o PDF | Exportar sobre *Por Tipo Movimiento y Referencias (249)* |

Este informe tiene su propio permiso sobre la opción 249. Si no tiene **Consultar**, la pantalla muestra el título **Sin permiso** con el texto «Tu perfil no tiene Consultar sobre Por Tipo Movimiento y Referencias. Pide acceso a un administrador.» y no carga datos.

![Informe Por Tipo Movimiento y Referencias en vista Detallado: filtros, totales del filtro y las líneas de cada proveedor](../recursos/img/consultas-por-tipo-movimiento-referencias/01-detallado.png)

## Pantalla principal

- **Banda superior**: el periodo consultado y la hora de la consulta, con los botones **Exportar Excel** y **Exportar PDF**.
- **Filtros**: fecha inicial, fecha final, tipos de movimiento, proveedores, referencias de gasto, centros de costo, compradores, bodegas y el botón **Consultar**.
- **Vista**: **Detallado** (por defecto) o **Resumido**.
- **Totales del filtro**: proveedores (o tipos de movimiento, en la vista Resumido), líneas, valor bruto, Vr. Dscto. y subtotal. El panel de totales no es desplegable.
- **Bloques**: en Detallado, cada proveedor tiene su bloque con el resumen de bruto, descuento y subtotal. Se muestran **5 proveedores por página**.

Columnas en **Detallado**: proveedor y tipo de movimiento, y para cada documento: Número, Fecha, Referencia, Bruto, Vr. Dscto. y Subtotal.

Columnas en **Resumido**: tipo de movimiento y referencia, con Bruto, Vr. Dscto. y Subtotal.

![Informe Por Tipo Movimiento y Referencias en vista Resumido: cada tipo de movimiento con sus referencias, subtotales y el total general](../recursos/img/consultas-por-tipo-movimiento-referencias/02-resumida.png)

## Cómo consultar

1. Revise o cambie los filtros. Al entrar, el periodo por defecto es **desde hace un mes hasta hoy**. La pantalla no consulta sola.
2. Pulse **Consultar**.
3. Revise los totales y los bloques. Al cambiar entre **Detallado** y **Resumido**, el informe se vuelve a consultar con los filtros ya aplicados.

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
3. El Excel se descarga como `informe-gastos-por-tipo-movimiento-referencias_{fecha inicial}_{fecha final}.xlsx`; el PDF se abre en una pestaña nueva con el nombre `informe-gastos-por-tipo-movimiento-referencias_{fecha inicial}_{fecha final}.pdf`.

Topes de exportación:

| Formato | Máximo de filas |
|---------|-----------------|
| Excel | 50.000 |
| PDF | 4.000 |

Si el resultado supera el máximo, no se genera el archivo y el sistema indica el límite. Acote el periodo o los filtros, o exporte a Excel.

## Diferencias con el informe anterior

- **Vista Resumido**: es nueva. Muestra tipo de movimiento y referencia, con el TOTAL GENERAL.
- **Periodo**: el máximo es ahora **366 días**.
- **Devoluciones y notas crédito**: salen en negativo y restan en los totales.
- **Permiso propio**: antes este informe usaba el permiso del informe 246. Ahora tiene su propio permiso sobre la opción 249.
- **Cada usuario ve lo suyo**: cada exportación usa los filtros de quien la pide.
- **Nombre del PDF**: el archivo PDF lleva el nombre de este informe, no el de otro.

## Preguntas frecuentes

**¿Cuál es la diferencia entre Detallado y Resumido?**
Detallado muestra cada documento dentro de cada proveedor. Resumido suma por tipo de movimiento y referencia, sin proveedores.

**¿Por qué no aparecen algunos proveedores?**
Solo aparecen los proveedores con un tercero válido y con documentos de Causación de Gastos en el periodo.

**No me deja consultar y aparece «Sin permiso».**
Su perfil no tiene el permiso Consultar sobre la opción 249. Pida a un administrador que lo asigne.
