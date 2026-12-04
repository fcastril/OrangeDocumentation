[Regresar a Gastos](../readme.md)

---

# Causación de Gastos (informe)

![Static Badge](https://img.shields.io/badge/Tipo-Consulta-red)
![Static Badge](https://img.shields.io/badge/Module-Gastos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Consultas-blue)
![Static Badge](https://img.shields.io/badge/Opcion-106-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## Descripción

El informe **Causación de Gastos** muestra, documento por documento, lo que se ha causado a los proveedores en un periodo: número, fecha, tercero, valores, impuestos, retenciones y total. Al final trae los totales del filtro completo, separados por tipo de movimiento.

Sirve para revisar las causaciones contra el listado de la pantalla **Causación de Gastos** (opción 102), cambiar la vista de cifras o exportar el resultado a Excel o PDF.

## Acceso

1. En el menú principal, entre a **Gastos**, abra **Consultas y reportes** y elija **Causación de Gastos**.

Permisos:

| Acción | Permiso que necesita |
|--------|----------------------|
| Ver el informe y consultar | Consultar sobre *Causación de Gastos (106)* |
| Exportar a Excel o PDF | Exportar sobre *Causación de Gastos (106)* |

Cada informe de Gastos tiene su propio permiso. Si su perfil no tiene **Consultar**, la pantalla muestra el título **Sin permiso** con el texto «Tu perfil no tiene Consultar sobre Causación de Gastos (consultas). Pide acceso a un administrador.» y no carga datos. Si no tiene **Exportar**, los botones de exportar no aparecen.

![Informe Causación de Gastos consultado: botones de exportar, filtros y totales del filtro](../recursos/img/consultas-causacion-gastos/01-consulta.png)

## Pantalla principal

La pantalla tiene cuatro partes:

- **Banda superior**: el periodo consultado («Del … al …») y la hora de la consulta. Aquí también están los botones **Exportar Excel** y **Exportar PDF**.
- **Filtros**: fecha inicial, fecha final, tipos de movimiento, terceros y el botón **Consultar**.
- **Totales del filtro**: documentos, valor bruto, descuento, subtotal, IVA y total. Abra el detalle **Subtotal por tipo de movimiento** para ver el subtotal de cada tipo y el **TOTAL GENERAL**.
- **Tabla de documentos**: una fila por documento, con paginación de 10, 25, 50 o 100 filas y un buscador.

Las columnas de la tabla son: Tipo, Número, Fecha, Tercero, Dcto. Refer., Vr. Bruto, Vr. Dscto., Subtotal, IVA, ReteFuente, ReteICA, ReteIVA, Segu/Fletes, Otros Valores y Total. El orden es fijo: primero por tipo de movimiento, luego por fecha y por número de documento. No se ordena tocando los encabezados.

![Informe Causación de Gastos con devoluciones: la nota crédito NC-120 sale en negativo y resta en el subtotal y en el total](../recursos/img/consultas-causacion-gastos/02-devoluciones-y-anulados.png)

## Cómo consultar

1. Revise o cambie los filtros. Al entrar, el informe trae el periodo por defecto: **desde hace un mes hasta hoy**. La pantalla no consulta sola.
2. Pulse **Consultar**. Mientras carga, el botón queda deshabilitado.
3. Lea los totales y la tabla. Las cifras de los totales son de **todo el filtro**, no solo de la página que está viendo.

Reglas de los filtros:

- **Fecha inicial** y **fecha final** son obligatorias. La fecha inicial no puede ser posterior a la final, y la fecha final no puede ser futura.
- El periodo no puede superar **366 días**. Si lo supera, el campo muestra el aviso «El rango no puede superar 366 días» y el informe no se consulta.
- **Tipos de movimiento** trae solo los tipos de la pantalla de Causación de Gastos. Si lo deja vacío, se incluyen todos.
- **Terceros** también es opcional; vacío significa todos. Cada filtro de selección admite hasta 50 elementos.
- Cambiar un filtro no consulta el informe: hay que pulsar **Consultar**.

Qué entra y qué no:

- Entran solo los documentos de **Causación de Gastos**.
- Los documentos **anulados nunca aparecen** ni suman en los totales.
- Las **devoluciones y las notas crédito** salen en negativo (con signo menos) y restan en los totales. Los totales son netos.

## Buscar en la tabla

El campo **Buscar por número, tercero o documento…** busca en el servidor, sobre todo el resultado del filtro, no solo en la página. Escriba al menos **2 caracteres** y busca por número de documento, nombre del tercero o documento de referencia. Si no hay coincidencias, la pantalla muestra **0 resultados para «…»** con el texto que escribió.

![Búsqueda sin resultados: «0 resultados» para el texto buscado, con los botones de exportar desactivados](../recursos/img/consultas-causacion-gastos/03-busqueda-sin-coincidencias.png)

## Exportar

1. Con el informe consultado, pulse **Exportar Excel** o **Exportar PDF**. Los botones se activan solo cuando la consulta trae resultados.
2. El archivo sale con los **mismos filtros que ya aplicó** y con la búsqueda que tenga escrita. Los filtros que cambió y no consultó no se usan.
3. Al terminar, el Excel se descarga con el nombre `informe-gastos-causacion-gastos_{fecha inicial}_{fecha final}.xlsx`; el PDF se abre en una pestaña nueva con el nombre `informe-gastos-causacion-gastos_{fecha inicial}_{fecha final}.pdf`.

Topes de exportación:

| Formato | Máximo de filas |
|---------|-----------------|
| Excel | 50.000 |
| PDF | 4.000 |

Si el resultado supera el máximo, el sistema no genera el archivo y le indica el límite. Acote el periodo o los filtros y vuelva a exportar. Si el PDF es demasiado grande, puede exportar a Excel. En Excel los importes son números, listos para sumar.

Mientras se genera el archivo aparece «Generando el archivo…». Si falla, aparece una alerta que puede descartar. La alerta no tiene botón para reintentar: vuelva a pulsar **Exportar Excel** o **Exportar PDF**.

![Exportación en curso: el informe muestra «Generando el archivo…»](../recursos/img/consultas-causacion-gastos/04-exportando-excel.png)

## Qué ve cada perfil

- **Con Consultar**: ve el informe, puede cambiar filtros, consultar, buscar y paginar.
- **Con Consultar y Exportar**: además puede descargar Excel y abrir el PDF en una pestaña nueva.
- **Sin Consultar**: ve el aviso **Sin permiso** y ninguna cifra ni botón.

## Diferencias con el informe anterior

Este informe reemplaza al reporte anterior de Causación de Gastos. Estos son los cambios que notará:

- **Periodo**: antes el rango era de 31 días. Ahora puede consultar hasta **366 días**.
- **Devoluciones y notas crédito**: antes sumaban como positivas. Ahora salen en negativo y restan en los totales.
- **Cada usuario ve lo suyo**: antes el archivo exportado podía salir con los filtros de otro usuario. Ahora cada exportación usa los filtros que usted aplicó.
- **Permiso propio**: el informe se autoriza con su propio permiso de la opción 106.
- **Importes en Excel**: los valores salen como números, no como texto.

## Preguntas frecuentes

**¿Por qué no aparece un documento anulado?**
Los documentos anulados no se incluyen en ningún informe de Gastos, ni en la tabla ni en los totales.

**¿Por qué la nota crédito aparece con signo menos?**
Porque resta. Las devoluciones y notas crédito disminuyen el total del filtro.

**¿Por qué las cifras no coinciden con la página que veo?**
Los totales son del filtro completo, para todas las páginas. La tabla muestra solo la página actual.

**¿Por qué no me deja consultar el periodo?**
Revise que la fecha inicial no sea posterior a la final, que la fecha final no sea futura y que el periodo no supere 366 días.

**Me dice que el resultado supera el máximo para exportar.**
Acote el periodo, use más filtros o exporte a Excel, que admite hasta 50.000 filas.

**El informe dice «No pudimos consultar el informe».**
Intente de nuevo; sus filtros se conservan. Si el problema continúa, avise a soporte.
