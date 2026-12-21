[Regresar a Contabilidad](../readme.md)

---

# BALANCE COMPARATIVO

## Qué es

El **Balance comparativo** muestra el saldo de cada cuenta en cuatro momentos:

- **Mes elegido**: el saldo del mes que usted elige.
- **Mes anterior**: el saldo del mes inmediatamente anterior.
- **Mismo mes del año anterior**: el saldo del mismo mes, un año antes.
- **Cierre del año anterior**: el saldo al 31 de diciembre del año anterior.

Además, calcula cuánto cambió cada cuenta frente a la columna que usted elige en **Comparar contra**, en pesos y en porcentaje.

Sirve para ver cómo se movieron los saldos y para revisar que las cifras cuadren entre sí antes de usarlas o exportarlas.

El informe no se calcula solo: elija el período, revise **Comparar contra** y pulse **Consultar**.

Para el estado de la situación financiera y el estado de resultados, consulte el [Estado de la situación financiera](estado-situacion-financiera.md) y el [Estado de resultados](estado-resultados.md).

## Cómo llegar

- Abra **Contabilidad** en el menú principal y luego **Consultas/Reportes > Balance comparativo** (opción 366).
- Necesita permiso de **Consultar** sobre esa opción. Si no la ve, pida a su administrador que se la asigne.

## Permisos

Lo que ve depende de sus permisos:

- **Consultar**: puede elegir el período, consultar el balance, ver las revisiones de cuadre y las cuentas sin rubro.
- **Exportar**: puede descargar el informe en **Exportar Excel**.
- **Imprimir**: puede abrir el informe en **Exportar PDF**.

Sin **Exportar** o sin **Imprimir**, el botón correspondiente no aparece. La consulta sigue funcionando.

## Período y Comparar contra

- **Período**: elija el mes que quiere revisar de la lista. La lista muestra si cada período está **Abierto** o **Cerrado**.
- **Comparar contra**: elige con qué columna se calcula la variación. Tiene tres opciones:
  - **Mismo mes del año anterior** (la opción por defecto).
  - **Mes anterior**.
  - **Cierre del año anterior (31 dic)**.

La opción **Mismo mes del año anterior** viene seleccionada cada vez que abre la pantalla. El sistema no recuerda la última opción que usó.

Si la opción elegida no puede usarse, la pantalla muestra **La comparación elegida no es válida**. Elija una de las tres opciones de la lista.

![Filtros del balance comparativo](recursos/img/balance-comparativo/01-publicable.png)

## Cómo se lee el resultado

La tabla tiene estas columnas:

- **Cuenta** y **Nombre**.
- **Mes elegido**, **Mes anterior**, **Mismo mes del año anterior** y **Cierre del año anterior**: el saldo de cada cuenta en cada momento.
- **Variación contra** la columna comparada, en pesos y en **%**. La columna comparada aparece resaltada y marcada como **(columna comparada)**.

Las cifras están en pesos colombianos (COP), sin decimales. Los negativos llevan el signo **−** y las variaciones llevan **+** o **−**.

Cuando una cifra no existe, la pantalla muestra **Sin dato**, nunca cero. Por ejemplo, si no hay información de ese mes, la columna se ve vacía con el aviso **Sin datos para este período**.

### Cuentas mayores y cuentas de movimiento

- Las **cuentas mayores** agrupan otras cuentas. Aparecen en **negrita** y con sangría según su nivel.
- Las **cuentas de movimiento** son las que reciben asientos. Se identifican porque son las que se pueden abrir para ver sus terceros (ver [Terceros de una cuenta](#terceros-de-una-cuenta)).

### De dónde sale cada columna

Encima de la tabla, el recuadro **De dónde sale cada columna** indica para cada columna:

- **Saldos guardados**: el sistema tomó el saldo ya calculado y guardado.
- **Calculado del libro contable**: el saldo guardado no estaba al día, así que el sistema lo calculó desde los asientos.
- **Sin datos para este período**: no hay información contable de ese mes.

Al final de la tabla aparecen los **Totales por columna**: la suma de los saldos deudores y la suma de los saldos acreedores de cada columna. 

La tabla muestra 25 filas por página. Puede cambiar a 10, 50 o 100 filas por página.

![Balance comparativo con cuentas mayores y de movimiento](recursos/img/balance-comparativo/02-comparar-mes-anterior.png)

## Estado del informe

Arriba del informe aparecen dos marcas.

### Sello del período

- **Cerrado**: el período ya está cerrado.
- **Preliminar**: el período sigue abierto o los saldos guardados no están completos. Las cifras pueden cambiar.

Junto al sello aparece **Último corte guardado** con la fecha del último corte de saldos guardados.

### Revisiones de cuadre: publicable o no

El panel **Revisiones de cuadre** resume si las cifras cuadran entre sí:

- **Publicable**: todas las revisiones cuadran. Puede exportar el informe como oficial.
- **Con advertencias**: las cifras cuadran, pero hay datos por revisar. No impiden exportar. Aparece el aviso **Informe PRELIMINAR** con el motivo.
- **Bloqueado**: alguna revisión no cuadra. Puede ver el informe, pero los archivos salen marcados **PRELIMINAR – NO PUBLICABLE**. No use esas cifras como oficiales hasta corregir la diferencia.

Si el período es **Preliminar**, el aviso **Informe PRELIMINAR** también aparece, con la explicación de que el período sigue abierto.

## Revisiones de cuadre

Pulse **Ver las revisiones** para ver las siete comprobaciones. Cada una indica qué revisa, su resultado, la diferencia y qué hacer. La tolerancia es **cero pesos**.

| Revisión | Qué comprueba |
|---|---|
| 1 | El activo es igual al pasivo más el patrimonio, en el mes elegido. |
| 2 | El activo es igual al pasivo más el patrimonio, en el período anterior. |
| 3 | La utilidad del estado de resultados es la misma que la del estado de la situación financiera. |
| 4 | La utilidad coincide con el estado de cambios en el patrimonio. |
| 5 | El patrimonio coincide con el estado de cambios en el patrimonio. |
| 6 | El efectivo final coincide con el flujo de efectivo. |
| 7 | Para empresas del Grupo 3: el activo es igual al pasivo más el patrimonio. |

Cada revisión tiene uno de tres resultados:

- **En orden**: cuadra.
- **No cuadra**: hay una diferencia. Revise las cuentas sin rubro y los asientos del período, y luego consulte otra vez.
- **No aplica**: no corresponde a esta empresa o todavía no está disponible. Las revisiones 4, 5 y 6 se activan con los estados financieros de una próxima entrega, y la 7 solo aplica al Grupo 3.

Además, la pantalla puede mostrar **Datos por revisar**. Son avisos que no bloquean el informe:

- **Algunos meses de un período cerrado se leyeron del libro** porque los saldos guardados no estaban al día. Vea [Si faltan saldos](#si-faltan-saldos).
- **En el libro contable, débitos y créditos del período no suman lo mismo.**
- **Hay cuentas con saldo que no pertenecen a ningún rubro del informe.** Vea [Cuentas sin rubro](#cuentas-sin-rubro).

![Revisiones de cuadre con el informe bloqueado](recursos/img/balance-comparativo/03-bloqueado.png)

## Cuentas sin rubro

Pulse **Ver cuentas sin rubro** desde el aviso, o entre por las revisiones de cuadre. Esta pantalla lista las cuentas con saldo que no están asignadas a ningún rubro del estado de la situación financiera ni del estado de resultados.

Muestra:

- Los totales: cuántas cuentas son, la suma de sus saldos y la suma sin signo.
- Para cada cuenta: cuenta, nombre, en qué informe aparece, saldo y **prefijo sugerido**.

Esta pantalla es solo de consulta. Para corregirlas, pida al administrador contable que cree la regla del prefijo sugerido. Mientras existan cuentas sin rubro, el balance puede no cuadrar.

Si no hay cuentas por corregir, la pantalla muestra **Todas las cuentas con saldo tienen rubro**.

![Revisiones de cuadre y cuentas sin rubro](recursos/img/balance-comparativo/04-revisiones.png)

## Terceros de una cuenta

Para ver quiénes componen el saldo de una cuenta de movimiento, haga clic en su nombre. Se abre el diálogo **Terceros de la cuenta** con:

- **Documento** y **Tercero**.
- **Saldo inicial**, **Débitos**, **Créditos** y **Saldo final** del mes elegido.

El diálogo se puede recorrer por páginas. Si la cuenta no tiene terceros con movimiento, muestra **La cuenta no tiene terceros con movimiento en este rango**.

Los terceros se ven **solo en pantalla**. No se incluyen en Excel ni en PDF.

## Si faltan saldos

Si una columna de un período cerrado se calculó desde el libro porque sus saldos guardados no están al día, aparece el aviso **Datos por revisar** con el texto de recálculo.

- Si tiene permiso de **Consultar** sobre **Recálculo de saldos** (opción 285), pulse **Ir a Recálculo de saldos**. El recálculo corre en segundo plano.
- Si no tiene ese permiso, pida a su administrador que recalcule los saldos del período.

Cuando termine un proceso de recálculo mientras usted mira el informe, la pantalla se actualiza sola con las cifras nuevas.

Si la pantalla dice **Aún no hay saldos para este período**, los saldos no están disponibles todavía. Inténtelo en unos minutos o pida el recálculo a su administrador.

## Consultar

1. Elija el **Período**.
2. Elija la opción de **Comparar contra**. Déjela en **Mismo mes del año anterior** si no necesita otra.
3. Pulse **Consultar**. Mientras se consulta, la pantalla muestra el estado de carga.
4. Revise el sello, el estado de las revisiones y el resultado.

Si cambia el período o **Comparar contra**, el resultado anterior no se actualiza: pulse **Consultar** otra vez.

Si no hay información contable en el período, la pantalla muestra **No hay información contable en este período**. Elija otro período o consulte con su contador.

Si la consulta falla, aparece un mensaje de error con el botón **Reintentar**. Sus filtros se conservan.

## Exportar

Puede descargar el informe con el período y la comparación que tiene puestos al pulsar el botón. Si cambió algo, consulte otra vez antes de exportar.

- **Exportar Excel**: necesita permiso de **Exportar**. Descarga un archivo de Excel.
- **Exportar PDF**: necesita permiso de **Imprimir**. Abre el documento en una pestaña nueva, desde donde puede imprimirlo o guardarlo.

El encabezado de Excel y PDF incluye la **razón social**, el **NIT** y el **logo** de la compañía (si la compañía tiene logo cargado), el período, el sello **Cerrado** o **Preliminar**, la fecha del último corte, el estado de las revisiones y la columna contra la que se comparó.

Si el informe no es **Publicable**, el encabezado dice **PRELIMINAR / NO PUBLICABLE** y el nombre del archivo termina en **_PRELIMINAR**. Esas cifras no son oficiales.

Las revisiones de cuadre y las cuentas sin rubro no se exportan. Los terceros tampoco.

El balance comparativo admite hasta **5.000 filas** por exportación. Si el resultado supera ese límite, la pantalla no genera el archivo y se lo indica. Acote el período y exporte otra vez.

Mientras se genera el archivo, la pantalla muestra **Generando el archivo…**. Si falla, aparece **No se pudo generar el archivo. Inténtelo de nuevo.** y no se descarga nada.

## Preguntas frecuentes

**¿Por qué veo «Sin dato» y no cero?**
Porque no hay información para ese período. Cero sería un saldo registrado; «Sin dato» significa que no hay cifra que mostrar.

**¿Por qué el informe dice PRELIMINAR?**
Porque el período sigue abierto o porque una revisión de cuadre no está en orden. Lea el motivo que aparece junto al aviso y revise las revisiones de cuadre.

**¿Por qué no veo los botones Exportar Excel o Exportar PDF?**
Porque su usuario no tiene el permiso de **Exportar** o de **Imprimir** sobre esta opción. Pida a su administrador que se lo asigne.

**¿Por qué el balance no cuadra?**
Revise las revisiones de cuadre. Las causas más comunes son cuentas sin rubro o saldos guardados que no están al día. Si la diferencia continúa, consulte con su contador.

**¿Por qué la comparación siempre empieza en el mismo mes del año anterior?**
Porque el sistema no recuerda la opción de **Comparar contra**. Cada vez que abre la pantalla, vuelve a **Mismo mes del año anterior**.

**¿Puedo exportar los terceros de una cuenta?**
No. Los terceros solo se ven en pantalla.

**¿Por qué una cuenta aparece en negrita sin terceros?**
Las cuentas en negrita son cuentas mayores. Solo las cuentas de movimiento tienen terceros para abrir.
