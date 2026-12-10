[Regresar a Talento Humano](readme.md)

---

# CONCEPTOS

## Qué es

Los **conceptos** son las partidas con las que se arma la nómina de los empleados: el salario, el auxilio de transporte, los aportes a salud y pensión, las primas, las incapacidades, entre otros. Cada concepto indica si **suma** al pago (**Devengado**), si **resta** del pago (**Deducible**) o si **no aplica** a la nómina.

Desde aquí consulta, crea, edita, copia y elimina los conceptos de su compañía.

> **Importante:** la nómina usa los conceptos para calcular los pagos. Antes de cambiar uno, confirme con su contador. Un cambio afecta los cálculos que se hagan después de guardarlo.

## Cómo llegar

- Abra **Talento Humano** en el menú principal y luego **Maestros > Conceptos**.
- Necesita permiso de **Consultar** sobre Conceptos. Si no ve la opción, pida a su administrador que se lo asigne.

## Permisos

- **Consultar**: ve el listado, abre cada concepto en modo de solo lectura y puede ver su **vista previa del efecto**.
- **Crear**: ve el botón **Nuevo concepto** y puede **copiar** un concepto para crear otro. Para copiar también necesita Consultar.
- **Actualizar**: puede editar un concepto, sus provisiones y apropiaciones, y su prestación social.
- **Eliminar**: ve el botón **Eliminar** en cada fila.

Si solo tiene **Consultar**, no ve los botones **Nuevo concepto**, **Copiar**, **Editar** ni **Eliminar**. Puede abrir cada concepto con **Abrir**, que lo muestra en solo lectura, sin botón **Guardar**.

## Pantalla principal

La pantalla muestra una tabla con las columnas **Código**, **Nombre**, **Tipo** y **Última modificación**. La columna **Tipo** dice **Devengado**, **Deducible** o **No aplica**, con texto además del color. Al entrar, los conceptos aparecen ordenados por código, de la A a la Z.

![Listado de conceptos](recursos/img/conceptos/01-listado.png)

- **Buscar**: escriba parte del código o del nombre. No importan las mayúsculas ni las tildes.
- **Ordenar**: pulse el encabezado de una columna.
- **Páginas**: la tabla se divide en páginas, con controles de abajo.
- **Abrir**: abre el concepto para verlo. Con permiso de **Actualizar**, el mismo botón lo abre para cambiarlo.

Estados de la pantalla:

- **Cargando**: mientras se obtiene la lista.
- **Vacío**: la compañía todavía no tiene conceptos. Si tiene permiso de crear, verá el botón **Nuevo concepto**.
- **Sin resultados**: la búsqueda no encuentra nada. Cambie el texto para buscar de nuevo.
- **Error**: la lista no carga. Pulse **Reintentar**.

![Conceptos vacíos](recursos/img/conceptos/02-vacio.png)

Esta pantalla no exporta ni importa archivos de Excel.

## Crear un concepto

1. Pulse **Nuevo concepto**.
2. Complete los datos del concepto y, en **Cómo se trata en la nómina**, marque las casillas que correspondan.
3. Si el concepto tiene provisiones, prestaciones o apropiaciones, agréguelas en sus secciones.
4. Pulse **Guardar**.

![Crear un concepto](recursos/img/conceptos/03-crear.png)

El diálogo tiene un solo botón **Guardar**. Todo lo del concepto se guarda junto: los datos, las casillas y las provisiones, apropiaciones y prestaciones. Si algún dato no cumple, **no se guarda nada**.

### Datos del concepto

- **Código**: obligatorio. Hasta 5 letras, números o guiones. Se guarda en mayúsculas. No puede repetirse en la compañía.
- **Nombre**: obligatorio. Hasta 50 caracteres. No admite comas ni punto y coma.
- **Tipo**: obligatorio. **Devengado** (suma al pago), **Deducible** (resta del pago) o **No aplica**.
- **Cuenta contable**: obligatoria. Busque por código o nombre. Solo aparecen cuentas que reciben movimientos.
- **Naturaleza del movimiento**: obligatoria. **Crédito** o **Débito**.
- **Porcentaje**: de 0 a 300, con hasta 4 decimales. **Se escribe 19, no 0,19.**
- **Tercero**: opcional. Si no lo necesita, déjelo en **Sin tercero**.
- **Código alterno** y **Código del reloj**: opcionales, hasta 6 caracteres cada uno.

Si un dato no cumple, el aviso aparece junto a ese campo, y el resumen de arriba del diálogo le indica cuántos datos debe corregir. El diálogo conserva lo que escribió.

### Cómo se trata en la nómina

Aquí marca las casillas que describen el concepto. Son trece:

- **Salario ordinario** y **Resta al salario ordinario (solo horas)**: no pueden estar marcadas juntas. Si marca una, la otra se desactiva y aparece la nota **Solo una de las dos**.
- **Auxilio de transporte**, **Constituye salario**, **Auxilio**, **Ingresos y retenciones**, **Otros ingresos**, **Gastos de representación**, **Prefijo contable**, **Prestación social** e **Incapacidad**.
- **Gravado**, **AFC**: pendiente de redacción del contador.

> **Pendiente de redacción del contador.** Las explicaciones de **Gravado**, **AFC** y **Auxilio** todavía no están definidas. Bajo cada una de esas casillas aparece un texto provisional. Su contador entregará la redacción definitiva.

- **Incapacidad**: si la marca, debe elegir el **Tipo de incapacidad**: **Común**, **Profesional** o **Laboral**.

![Banderas con texto provisional](recursos/img/conceptos/06-banderas-provisionales.png)

Si marca **Salario ordinario** y **Resta al salario ordinario** a la vez, el sistema no guarda el concepto nuevo. Un concepto que ya tenía ambas casillas se puede editar en otros campos, pero no puede volver a marcarlas juntas.

![Casillas que se excluyen entre sí](recursos/img/conceptos/05-banderas-excluyentes.png)

### Nómina electrónica

- **Incluir en nómina electrónica**: marque la casilla si el concepto debe ir en la nómina electrónica.
- **Concepto de nómina electrónica**: elija el concepto de la lista. Es opcional.

Si marca **Incluir en nómina electrónica** y no elige el concepto de nómina electrónica, verá el aviso **Falta el concepto de nómina electrónica; sin él este concepto no se enviará**. Es solo un aviso: no le impide guardar.

### Validación al guardar

Cuando algo no cumple, la pantalla no guarda y le muestra los errores juntos: en el resumen de arriba, en cada campo y en el renglón de la sección que falla. Corrija los datos y vuelva a pulsar **Guardar**.

![Validación al guardar](recursos/img/conceptos/04-validacion.png)

## Editar un concepto

1. Busque el concepto y pulse **Abrir** en su fila.
2. Cambie los datos que necesite.
3. Pulse **Guardar**.

Si no cambia nada, la pantalla no guarda nada y se cierra.

Si cambia el **código** de un concepto que ya existía, la pantalla le muestra el aviso **Cambiar el código puede afectar cómo lo ven los reportes** antes de guardar. Puede seguir con el cambio o cancelarlo.

## Provisiones y apropiaciones

Las provisiones y apropiaciones dicen cómo se contabiliza el concepto. Aparecen en la sección **Provisiones y apropiaciones**, que se abre sola cuando el concepto tiene renglones.

Los renglones se muestran en una **tabla**, una fila por apropiación. Cada renglón tiene:

- **Comprobante**.
- **Cuenta contable débito** y **Cuenta contable crédito**, con su tercero si lo necesita.
- **Porcentaje de la empresa** **o** **Valor**. Solo uno de los dos. Si escribe ambos, la pantalla lo rechaza. Ninguno de los dos en 0 tampoco se acepta.
- Las casillas del renglón: **Prefijo contable DB**, **Prefijo contable CD**, **ARL** y **Base de cálculo constituye salario**.

Para agregar un renglón, pulse **Agregar apropiación**, complete el renglón y pulse **Agregar renglón**. Para cambiar uno, pulse **Editar** en su fila y luego **Aplicar cambios**. Para quitarlo, pulse **Quitar** y confirme en la misma fila.

Los renglones se guardan con el botón **Guardar** del concepto, no antes.

![Provisiones y apropiaciones](recursos/img/conceptos/07-apropiaciones.png)

![Editar una apropiación](recursos/img/conceptos/08-apropiacion-editar.png)

## Prestación social

La sección **Prestación social** aparece solo cuando marca la casilla **Prestación social**. Tiene dos tablas:

- **Conceptos que se aplican**: una fila por concepto que suma a la base de la prestación, con las casillas **Horas** y **Valor** para indicar qué se suma.
- **Valores por contrato**: una fila por cada tipo de contrato, con los **Días para liquidación completa**, los **Días a pagar** y el **Multiplicador**, que puede ser **Novedad** o **Valor**. Si elige **Valor**, aparece el campo **Valor multiplicador**.

En una pantalla pequeña, cada tabla tiene su propio recuadro y se desliza a los lados. La página no se mueve de lado.

Si tiene conceptos o valores cargados, **no puede desmarcar Prestación social**. La pantalla le indica: **Quita primero los conceptos que se aplican y los valores por contrato**. Quítelos, y luego desmarque la casilla.

![Prestación social con datos](recursos/img/conceptos/09-prestacion-social.png)

## Vista previa del efecto

La **vista previa del efecto** explica, en palabras, cómo está configurado un concepto guardado. Se abre dentro del concepto, en la sección **Vista previa del efecto**.

Muestra:

- **Efecto**: **Devenga (suma)**, **Deduce (resta)** o **No aplica**.
- **Su base**: las casillas marcadas y, si tiene prestación social, los conceptos que suman a su base.
- **Apropiaciones**: el comprobante, las cuentas débito y crédito, y el porcentaje o valor.
- **Prestaciones que lo toman como base**.
- **Dónde se usa**: solo cuántos empleados, parámetros o conceptos lo usan, sin nombres de personas.

La vista previa **no calcula valores de nómina** y **no cambia nada**. Se muestra el concepto **guardado**: si tiene cambios sin guardar, la pantalla lo dice.

![Vista previa de un concepto que deduce](recursos/img/conceptos/10-vista-previa-deduce.png)

![Vista previa con prestación social](recursos/img/conceptos/11-vista-previa-prestacion.png)

La vista previa no aparece en un concepto nuevo. Se ve cuando el concepto ya está guardado.

## Copiar un concepto

Si necesita un concepto parecido a otro, use **Copiar** en la fila del concepto. Necesita permisos de **Crear** y **Consultar**.

1. Pulse **Copiar** en la fila.
2. Se abre **Nuevo concepto** con los datos, las casillas, las provisiones y las prestaciones del original.
3. El **Código** queda vacío. Escriba un código nuevo.
4. Revise los datos y pulse **Guardar**.

Copiar **no guarda nada** hasta que pulse **Guardar**. Si cancela, la copia se descarta y el concepto original no cambia. Si alguna cuenta o tercero del original ya no es válido, la pantalla lo indica al guardar.

![Copiar un concepto](recursos/img/conceptos/12-copiar.png)

## Eliminar un concepto

1. Pulse **Eliminar** en la fila del concepto.
2. Revise el código y el nombre en el diálogo. La pantalla también dice que se eliminarán sus provisiones, conceptos que se aplican y valores por contrato.
3. Confirme.

![Confirmar eliminar](recursos/img/conceptos/13-eliminar-confirmar.png)

Si el concepto ya se usa en otros módulos, no se elimina. La pantalla indica que **tiene información relacionada en otros módulos**. El concepto y sus detalles siguen intactos.

![Concepto en uso](recursos/img/conceptos/14-eliminar-en-uso.png)

## Cambios de otros usuarios en vivo

Si otro usuario crea, cambia o elimina un concepto, la lista se actualiza sola, la fila cambiada se resalta por unos segundos y aparece un aviso. Su búsqueda, su orden y la página en que está se conservan.

Si tiene abierto un concepto que otro usuario cambió, verá el aviso **Otro usuario modificó este concepto.** Pulse **Ver sus cambios** para cargar la versión nueva; si guarda sin hacerlo, reemplazará los cambios del otro usuario. Si otro usuario lo eliminó, verá el aviso **Otro usuario eliminó este concepto. Ya no se puede guardar.** y el botón **Guardar** se deshabilita.

## Ayuda

Pulse el botón **?** junto al título **Conceptos** para abrir este manual sin salir de la pantalla.

![Ayuda abierta](recursos/img/conceptos/15-ayuda.png)

## Preguntas frecuentes

**¿Por qué no veo el botón Nuevo concepto?**
Su usuario no tiene permiso para crear. Pida a su administrador que se lo asigne.

**¿Por qué no veo Copiar ni Editar?**
Con solo permiso de **Consultar** puede ver el concepto en solo lectura. Para copiar necesita **Crear** y **Consultar**; para editar, **Actualizar**.

**¿Qué significan Gravado, AFC y Auxilio?**
Pendiente de redacción del contador. Por ahora la pantalla muestra un texto provisional bajo cada casilla. Consulte con su contador antes de marcarlas.

**¿Por qué no puedo marcar Salario ordinario y Resta al salario ordinario juntas?**
Son excluyentes: un concepto solo puede ser una de las dos cosas. Desmarque una antes de marcar la otra.

**¿Qué pasa si marco Incluir en nómina electrónica sin elegir el concepto?**
Verá un aviso, pero el concepto se guarda. Sin el concepto de nómina electrónica, el concepto no se enviará en esa nómina.

**¿Por qué el porcentaje no acepta 0,19?**
Escriba el porcentaje tal como se lee: **19**.

**¿Por qué no puedo eliminar un concepto?**
Otro módulo de la compañía lo está usando. Mientras esté en uso, no se elimina.

**¿Por qué no aparece la sección Prestación social?**
Solo aparece cuando marca la casilla **Prestación social**.

**¿Por qué no veo la vista previa en un concepto nuevo?**
La vista previa muestra un concepto guardado. Guarde el concepto y ábralo de nuevo.
