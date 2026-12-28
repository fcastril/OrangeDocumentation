[Regresar a Contabilidad](../readme.md)

---

# ESTADO DE RESULTADOS

## Qué es

El **Estado de resultados** muestra cuánto vendió la empresa, cuánto le costó producir o vender, cuánto gastó y cuánto ganó o perdió.

Presenta las cifras por **rubros** (ingresos, costos, gastos y utilidades) en dos columnas de tiempo:

- **Mes**: lo ocurrido en el mes que usted elige.
- **Acumulado del año**: lo ocurrido desde enero hasta ese mes.

Cada cifra se compara con el período que elija en **Comparar contra**, y se calcula el cambio del acumulado en pesos y en porcentaje.

El informe no se calcula solo: elija el período, revise **Comparar contra** y pulse **Consultar**.

Para ver la situación de la empresa a una fecha, use el [Estado de la situación financiera](estado-situacion-financiera.md). Para ver cada cuenta por separado, use el [Balance comparativo](balance-comparativo.md).

## Cómo llegar

- Abra **Contabilidad** en el menú principal y luego **Consultas/Reportes > Estado de resultados** (opción 368).
- Necesita permiso de **Consultar** sobre esa opción. Si no la ve, pida a su administrador que se la asigne.

## Permisos

Lo que ve depende de sus permisos:

- **Consultar**: puede elegir el período, la comparación, consultar el estado y ver las cuentas de cada rubro.
- **Exportar**: puede descargar el estado en **Exportar Excel**.
- **Imprimir**: puede abrir el estado en **Exportar PDF**.

Sin **Exportar** o sin **Imprimir**, el botón correspondiente no aparece. La consulta sigue funcionando.

## Período y Comparar contra

- **Período**: elija el mes que quiere revisar de la lista. La lista muestra si cada período está **Abierto** o **Cerrado**.
- **Comparar contra**: elige con qué se compara el resultado. Tiene tres opciones:
  - **Mismo mes y acumulado del año anterior** (la opción por defecto).
  - **Mes anterior**.
  - **Año anterior completo**.

La opción por defecto viene seleccionada cada vez que abre la pantalla. El sistema no recuerda la última opción que usó.

Bajo la barra aparece la ayuda **Por defecto se compara con el mismo mes del año anterior**.

**Caso especial de enero**: si consulta enero y compara contra **Mes anterior**, el mes anterior es diciembre del año pasado. Por eso el **Acumulado comparado** y su cambio aparecen como **Sin dato**, con el aviso: *Estás viendo enero y comparas con el mes anterior (diciembre del año pasado): el acumulado comparado no tiene dato.*

![Estado de resultados publicable](recursos/img/estado-resultados/01-publicable.png)

## Cómo se lee el resultado

La tabla tiene estas columnas:

- **Rubro**: el nombre del rubro o del total.
- **Mes** y **Acumulado del año**: las cifras del período elegido.
- **Mes comparado** y **Acumulado comparado**: las cifras contra las que se compara.
- **Cambio del acumulado** y **Cambio % del acumulado**: la diferencia entre el acumulado del año y el acumulado comparado.

Las cifras están en pesos colombianos (COP), sin decimales. Cuando una cifra no existe, la pantalla muestra **Sin dato**, nunca cero.

Los **costos y gastos se muestran en positivo** y se restan en cada subtotal. Por eso no verá signos menos en esas filas.

Los subtotales y los totales aparecen en **negrita** y con línea.

### Rubros del estado

1. **Ingresos de actividades ordinarias**: las ventas y servicios del período.
2. **Costos de producción**: va en fila propia, antes de la utilidad bruta. No modifica los costos de venta.
3. **Costo de ventas**.
4. **Utilidad bruta**: ingresos menos costos.
5. **Gastos de administración**.
6. **Gastos de ventas**.
7. **Utilidad operacional**.
8. **Otros ingresos**.
9. **Otros gastos**.
10. **Costos financieros**.
11. **Utilidad antes de impuestos**.
12. **Impuesto de renta**.
13. **Utilidad neta del período**.

### Ver las cuentas de cada rubro

Cada rubro tiene el botón **Ver cuentas**. Al pulsarlo se despliegan las cuentas que lo componen, con su nombre y sus cifras. Para cerrarlas, pulse **Ocultar cuentas**.

- Las **cuentas mayores** aparecen en **negrita** y con sangría según su nivel.
- Las **cuentas de movimiento** son las que reciben asientos. Al hacer clic en una, se abre el diálogo **Terceros de la cuenta** con los terceros que la componen en el año hasta el mes elegido (ver el [Balance comparativo](balance-comparativo.md#terceros-de-una-cuenta)).

Las cuentas desplegadas y los terceros se ven **solo en pantalla**. No se incluyen en Excel ni en PDF.

## Acumulado del año

El **Acumulado del año** suma los movimientos desde enero hasta el mes elegido. No toma en cuenta los documentos de cierre del año.

Con **Año anterior completo**, el acumulado comparado es el año anterior entero.

## Estado del informe

Arriba del estado aparecen el sello y el estado de publicación. Son los mismos del [Balance comparativo](balance-comparativo.md#estado-del-informe):

- **Cerrado** o **Preliminar**, con la fecha del último corte de saldos guardados.
- **Publicable**, **Con advertencias** o **Bloqueado**.

Si el estado no es **Publicable**, aparece el aviso **Informe PRELIMINAR** con el motivo. Puede ver el estado, pero los archivos salen marcados **PRELIMINAR – NO PUBLICABLE** y no son oficiales.

El panel de revisiones indica cuántas revisiones no cuadran y tiene un enlace a la pantalla de revisiones de cuadre. Por ejemplo, la revisión que compara la utilidad del estado de resultados con la del estado de la situación financiera. Para ver cada revisión, consulte el [Balance comparativo](balance-comparativo.md#revisiones-de-cuadre).

![Estado bloqueado por una revisión de cuadre](recursos/img/estado-resultados/02-bloqueado.png)

## Consultar

1. Elija el **Período**.
2. Elija la opción de **Comparar contra**.
3. Pulse **Consultar**. Mientras se consulta, la pantalla muestra el estado de carga.
4. Revise el sello, el estado de publicación y las cifras.

Si cambia el período o la comparación, el resultado anterior no se actualiza: pulse **Consultar** otra vez.

Si no hay información contable en el período, la pantalla muestra **No hay información contable en este período**. Elija otro período o consulte con su contador.

Si la consulta falla, aparece un mensaje de error con el botón **Reintentar**. Sus filtros se conservan.

## Exportar

- **Exportar Excel**: necesita permiso de **Exportar**. Descarga un archivo de Excel.
- **Exportar PDF**: necesita permiso de **Imprimir**. Abre el documento en una pestaña nueva, desde donde puede imprimirlo o guardarlo.

El encabezado incluye la **razón social**, el **NIT** y el **logo** de la compañía (si tiene logo cargado), el período, el sello, la fecha del último corte, el estado de las revisiones y la comparación elegida.

Los archivos salen **por rubros**. Las cuentas desplegadas y los terceros no se exportan.

Si el estado no es **Publicable**, el encabezado dice **PRELIMINAR / NO PUBLICABLE** y el nombre del archivo termina en **_PRELIMINAR**.

Mientras se genera el archivo, la pantalla muestra **Generando el archivo…**. Si falla, aparece **No se pudo generar el archivo. Inténtelo de nuevo.** y no se descarga nada.

## Si faltan saldos

Si algún mes del período cerrado se calculó desde el libro contable porque sus saldos guardados no están al día, el panel de revisiones lo indica.

- Si tiene permiso de **Consultar** sobre **Recálculo de saldos** (opción 285), puede ir a ese proceso desde el aviso de la pantalla de [Balance comparativo](balance-comparativo.md#si-faltan-saldos).
- Si no tiene ese permiso, pida a su administrador que recalcule los saldos del período.

## Preguntas frecuentes

**¿Por qué el acumulado comparado dice «Sin dato» en enero?**
Porque al comparar enero contra el mes anterior, se compara con diciembre del año pasado, y el acumulado de ese período no existe en este informe. Para comparar con algo que sí tiene dato, elija **Año anterior completo** o **Mismo mes y acumulado del año anterior**.

**¿Por qué el costo de producción aparece aparte?**
Porque se muestra en su propia fila, antes de la utilidad bruta. Así se ve su peso sin mezclarlo con el costo de ventas.

**¿Por qué los costos aparecen en positivo?**
Porque el estado los muestra como importes y los resta en cada subtotal.

**¿Por qué mi utilidad no coincide con el estado de la situación financiera?**
El estado de resultados y el de la situación financiera deben coincidir. Si no coinciden, el estado queda **Bloqueado** y la revisión lo indica. Revise las cuentas sin rubro y consulte con su contador.

**¿Puedo exportar las cuentas de cada rubro?**
No. Las cuentas y los terceros solo se ven en pantalla. Para exportar cuentas, use el [Balance comparativo](balance-comparativo.md).

**¿Por qué no veo los botones Exportar Excel o Exportar PDF?**
Porque su usuario no tiene el permiso de **Exportar** o de **Imprimir** sobre esta opción. Pida a su administrador que se lo asigne.
