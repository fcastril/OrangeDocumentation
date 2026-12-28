[Regresar a Contabilidad](../readme.md)

---

# ESTADO DE LA SITUACIÓN FINANCIERA

## Qué es

El **Estado de la situación financiera** muestra, en una sola hoja, lo que la empresa tiene (**activos**), lo que debe (**pasivos**) y lo que es de los dueños (**patrimonio**), agrupado por rubros.

Los rubros se separan en **corrientes** y **no corrientes**. Las cifras del período que elige se comparan con las de otro período, y se calcula el cambio en pesos y en porcentaje.

Es el mismo informe que el balance general, con el nombre que usa la norma NIIF.

El informe no se calcula solo: elija el período, revise **Comparar contra** y pulse **Consultar**.

Para ver cada cuenta por separado, use el [Balance comparativo](balance-comparativo.md). Para ver los ingresos, costos y gastos del período, use el [Estado de resultados](estado-resultados.md).

## Cómo llegar

- Abra **Contabilidad** en el menú principal y luego **Consultas/Reportes > Estado de la situación financiera** (opción 367).
- Necesita permiso de **Consultar** sobre esa opción. Si no la ve, pida a su administrador que se la asigne.

## Permisos

Lo que ve depende de sus permisos:

- **Consultar**: puede elegir el período, la comparación y consultar el estado.
- **Exportar**: puede descargar el estado en **Exportar Excel**.
- **Imprimir**: puede abrir el estado en **Exportar PDF**.

Sin **Exportar** o sin **Imprimir**, el botón correspondiente no aparece. La consulta sigue funcionando.

## Período y Comparar contra

- **Período**: elija el mes que quiere revisar de la lista. La lista muestra si cada período está **Abierto** o **Cerrado**.
- **Comparar contra**: elige con qué período se compara el estado. Tiene tres opciones:
  - **Mismo mes del año anterior** (la opción por defecto).
  - **Mes anterior**.
  - **Cierre del año anterior (31 dic)**.

La opción **Mismo mes del año anterior** viene seleccionada cada vez que abre la pantalla. El sistema no recuerda la última opción que usó.

Bajo la barra aparece la ayuda **Por defecto se compara con el mismo mes del año anterior**. Si la comparación elegida no es válida, la pantalla muestra **La comparación elegida no es válida**.

![Estado de la situación financiera publicable](recursos/img/estado-situacion-financiera/01-publicable.png)

## Cómo se lee el resultado

El estado tiene estas columnas:

- **Rubro**: el nombre del rubro o del total.
- **Período elegido**: las cifras del mes que eligió.
- **Comparado con**: las cifras del período comparado. El encabezado indica la fecha de corte que corresponde.
- **Cambio** y **Cambio %**: la diferencia entre ambas columnas.

Las cifras están en pesos colombianos (COP), sin decimales. Los negativos llevan el signo **−**. Cuando una cifra no existe, la pantalla muestra **Sin dato**, nunca cero, y explica el motivo.

Los subtotales y los totales aparecen en **negrita** y con línea, para distinguirlos de las cuentas.

### Activos

- **Activo corriente**: efectivo y equivalentes, inversiones a corto plazo, clientes y deudores, inventarios y otros activos corrientes.
- **Activo no corriente**: propiedades, planta y equipo, intangibles, valorizaciones y otros activos no corrientes.
- **Total activo**.

### Pasivos

- **Pasivo corriente**: proveedores, cuentas por pagar, impuestos por pagar, obligaciones financieras, beneficios a empleados, provisiones y otros pasivos corrientes.
- **Pasivo no corriente**: obligaciones financieras a largo plazo y otros pasivos no corrientes.
- **Total pasivo**.

### Patrimonio

El patrimonio aparece con una línea por componente, en este orden:

1. **Capital** (cuenta 31).
2. **Superávit de capital** (cuenta 32).
3. **Reservas** (cuenta 33).
4. **Revalorización del patrimonio** (cuenta 34).
5. **Otros componentes del patrimonio**: agrupa las cuentas 35 (dividendos o participaciones decretados) y 39 (ajustes por inflación).
6. **Resultados del ejercicio cerrado** (cuenta 36), solo si tiene saldo: utilidad o pérdida ya cerrada, pendiente de trasladar.
7. **Resultados de años anteriores** (cuenta 37).
8. **Superávit por valorizaciones** (cuenta 38).
9. **Resultado del ejercicio**: la utilidad del año en curso, calculada por el sistema.
10. **Total patrimonio**.

La **utilidad del año** se suma al patrimonio. Por eso el estado cuadra: activos iguales a pasivos más patrimonio.

Algunas cuentas no se muestran en el estado: la cuenta 59 y las cuentas de orden (clases 8 y 9), según lo decidido para la compañía.

![Patrimonio con superávit y revalorización](recursos/img/estado-situacion-financiera/02-patrimonio-con-superavit.png)

## Estado del informe

Arriba del estado aparecen el sello y el estado de publicación. Son los mismos del [Balance comparativo](balance-comparativo.md#estado-del-informe):

- **Cerrado** o **Preliminar**, con la fecha del último corte de saldos guardados.
- **Publicable**, **Con advertencias** o **Bloqueado**.

Si el estado no es **Publicable**, aparece el aviso **Informe PRELIMINAR** con el motivo.

- **Publicable**: todas las revisiones cuadran. Puede exportar el estado como oficial.
- **Con advertencias**: las cifras cuadran, pero hay datos por revisar. No impide exportar.
- **Bloqueado**: alguna revisión no cuadra (por ejemplo, el activo no es igual al pasivo más el patrimonio). Puede ver el estado, pero los archivos salen marcados **PRELIMINAR – NO PUBLICABLE**.

El panel de revisiones indica cuántas revisiones no cuadran y tiene un enlace a la pantalla de revisiones de cuadre. Para ver cada revisión con su diferencia, consulte la sección [Revisiones de cuadre](balance-comparativo.md#revisiones-de-cuadre) del Balance comparativo.

![Estado bloqueado por una revisión de cuadre](recursos/img/estado-situacion-financiera/03-bloqueado.png)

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

Si el estado no es **Publicable**, el encabezado dice **PRELIMINAR / NO PUBLICABLE** y el nombre del archivo termina en **_PRELIMINAR**. Esas cifras no son oficiales.

Las revisiones de cuadre no se exportan.

Mientras se genera el archivo, la pantalla muestra **Generando el archivo…**. Si falla, aparece **No se pudo generar el archivo. Inténtelo de nuevo.** y no se descarga nada.

## Si faltan saldos

Si algún mes del período cerrado se calculó desde el libro contable porque sus saldos guardados no están al día, el panel de revisiones lo indica.

- Si tiene permiso de **Consultar** sobre **Recálculo de saldos** (opción 285), puede ir a ese proceso desde el aviso de la pantalla de [Balance comparativo](balance-comparativo.md#si-faltan-saldos).
- Si no tiene ese permiso, pida a su administrador que recalcule los saldos del período.

## Preguntas frecuentes

**¿Por qué el estado dice «Sin dato» en una fila?**
Porque no hay información del período con el que se compara. Cero sería un saldo registrado; «Sin dato» significa que no hay cifra que mostrar.

**¿Por qué el estado no cuadra?**
Revise el aviso de **Bloqueado** y las revisiones de cuadre. Las causas más comunes son cuentas sin rubro o saldos que no están al día. Si la diferencia continúa, consulte con su contador.

**¿Por qué no veo cierta cuenta en el patrimonio?**
Cada componente del patrimonio tiene su propia línea. Las cuentas 35 y 39 se agrupan en **Otros componentes del patrimonio**. La cuenta 59 y las cuentas de orden no aparecen en este estado.

**¿Por qué el resultado del ejercicio no coincide con la cuenta 36?**
Son cosas distintas. La cuenta 36 muestra la utilidad o pérdida de un año ya cerrado y todavía no trasladada. **Resultado del ejercicio** muestra la utilidad del año en curso, calculada por el sistema.

**¿Puedo exportar las cuentas de cada rubro?**
El estado se exporta por rubros. Para ver las cuentas, use el [Balance comparativo](balance-comparativo.md).

**¿Por qué no veo los botones Exportar Excel o Exportar PDF?**
Porque su usuario no tiene el permiso de **Exportar** o de **Imprimir** sobre esta opción. Pida a su administrador que se lo asigne.
