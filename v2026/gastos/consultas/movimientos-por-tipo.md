[Regresar a Gastos](../readme.md)

---

# Por Tipo Movimiento (informe)

![Static Badge](https://img.shields.io/badge/Tipo-Consulta-red)
![Static Badge](https://img.shields.io/badge/Module-Gastos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Consultas-blue)
![Static Badge](https://img.shields.io/badge/Opcion-247-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## Descripción

El informe **Por Tipo Movimiento** muestra cada documento de los tipos de movimiento que usted elija, agrupado por tipo, con sus valores e impuestos, y los totales de cada tipo y el **TOTAL GENERAL**.

Sirve para revisar los movimientos de Gastos por tipo de movimiento. Los tipos que puede elegir son los de Causación de Gastos y los de Solicitud de Gastos.

## Acceso

1. En el menú principal, entre a **Gastos**, abra **Consultas y reportes** y elija **Por Tipo Movimiento**.

Permisos:

| Acción | Permiso que necesita |
|--------|----------------------|
| Ver el informe y consultar | Consultar sobre *Por Tipo Movimiento (247)* |
| Exportar a Excel o PDF | Exportar sobre *Por Tipo Movimiento (247)* |

Si su perfil no tiene **Consultar** sobre este informe, la pantalla muestra «No tienes acceso a esta consulta» y no carga datos.

![Informe Por Tipo Movimiento consultado con dos tipos de movimiento, totales y tabla](../recursos/img/consultas-movimientos-por-tipo/01-consulta.png)

## Pantalla principal

- **Banda superior**: el periodo consultado y la hora de la consulta, con los botones **Exportar Excel** y **Exportar PDF**.
- **Filtros**: fecha inicial, fecha final, tipos de movimiento, centros de costo, bodegas y el botón **Consultar**.
- **Totales**: el número de movimientos y de tipos, con el **SUBTOTAL** de cada tipo y el **TOTAL GENERAL**. El panel de totales no es desplegable: todo se ve a la vista.
- **Tabla de movimientos**: un renglón por documento, en orden fijo por tipo de movimiento y consecutivo. Tiene un buscador.

Las columnas son: Tipo movto, Consecutivo, Doc. referencia, Fecha, Tercero, Documento, Cantidad, Vr. bruto, Vr. Dscto., Subtotal, IVA, Retefuente, ReteICA, ReteIVA, Segu/Fletes, Otros valores y Total.

![Informe antes de consultar: filtros elegidos y el mensaje «Elige los filtros y pulsa Consultar»](../recursos/img/consultas-movimientos-por-tipo/02-inicial.png)

## Cómo consultar

1. Al entrar, la pantalla no consulta sola. Elija el periodo y al menos un tipo de movimiento.
2. Pulse **Consultar**.
3. Revise los totales y la tabla.

Reglas de los filtros:

- **Fecha inicial** y **fecha final** son obligatorias. La inicial no puede ser posterior a la final, y la final no puede ser futura.
- El periodo no puede superar **366 días**, igual que los informes de proveedores y de Causación de Gastos. Si no cambia las fechas, la pantalla carga el último mes.
- **Tipos de movimiento** es obligatorio: elija al menos uno. Trae los tipos de Causación de Gastos y de Solicitud de Gastos.
- **Centros de costo** y **Bodegas** son opcionales. Vacío significa todos.
- Cambiar un filtro no consulta: hay que pulsar **Consultar**.

Si la consulta tarda demasiado, la pantalla le pide acotar el periodo o los tipos de movimiento y volver a intentar.

## Buscar en la tabla

El buscador busca en el servidor por tipo, consecutivo, documento de referencia o tercero. Escriba al menos **2 caracteres**. Si no hay coincidencias, la tabla dice que no hay movimientos que coincidan con la búsqueda. Use **Limpiar búsqueda** para volver a ver todo el resultado.

## Exportar

1. Con el informe consultado, pulse **Exportar Excel** o **Exportar PDF**. Los botones se activan solo cuando la consulta trae resultados.
2. El archivo usa los **filtros aplicados**, no los que tenga escritos sin consultar.
3. El Excel se descarga como `movimientos-por-tipo-gastos_{fecha inicial}_{fecha final}.xlsx`; el PDF se abre en una pestaña nueva con el nombre `movimientos-por-tipo-gastos_{fecha inicial}_{fecha final}.pdf`.

Topes de exportación:

| Formato | Máximo de movimientos |
|---------|-----------------------|
| Excel | 50.000 |
| PDF | 4.000 |

Si el resultado supera el máximo, no se genera el archivo y el sistema indica el límite. Para el PDF, filtre más o exporte a Excel.

Mientras se genera el archivo aparece «Generando el archivo…». Si falla, aparece la alerta «No pudimos generar el archivo. Inténtalo de nuevo; tus filtros se conservan.». La alerta se puede descartar y no tiene botón para reintentar: vuelva a pulsar **Exportar Excel** o **Exportar PDF**.

## Diferencias con el informe anterior

- **Permiso propio**: este informe se autoriza con su propio permiso sobre la opción 247.
- **Cada usuario ve lo suyo**: cada exportación usa los filtros de quien la pide, no los del último que consultó otro usuario.
- **Importes**: en Excel los valores salen como números, y el archivo lleva el nombre y el título de este informe.

## Preguntas frecuentes

**¿Por qué no puedo consultar un periodo de más de un año?**
Este informe admite hasta 366 días. Para periodos más largos, consulte por tramos de hasta 366 días.

**¿Por qué me pide elegir un tipo de movimiento?**
Es obligatorio. Elija uno o varios tipos antes de consultar.

**¿Por qué no aparecen documentos anulados?**
Los documentos anulados nunca se incluyen en los informes de Gastos.

**¿Por qué la consulta dice que tardó demasiado?**
Acote el periodo o elija menos tipos de movimiento, y vuelva a consultar. Si sigue igual, avise a soporte.
