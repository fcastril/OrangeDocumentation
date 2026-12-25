[Regresar a Talento Humano](readme.md)

---

# RETENCIÓN EN LA FUENTE

## Qué es

La **retención en la fuente** es la tabla de rangos que usa la compañía para calcular la retención en la fuente de la nómina. Cada rango se expresa en **UVT** (Unidad de Valor Tributario) e indica desde qué valor hasta qué valor aplica, qué porcentaje de retención tiene y, si corresponde, una adición en UVT.

Desde aquí consulta, crea, edita y elimina los rangos de su compañía.

**Importante:** esta pantalla no trae ni cambia valores legales. Los rangos y los porcentajes los define su empresa con su contador. Lo que usted escribe aquí es lo que la nómina usa.

## Cómo llegar

- Abra **Talento Humano** en el menú principal y luego **Maestros > Retención en la fuente**.
- Necesita permiso de **Consultar** sobre Retención en la fuente. Si no ve la opción, pida a su administrador que se lo asigne.

## Permisos

- **Consultar**: ve el listado y puede buscar, ordenar y cambiar de página.
- **Crear**: ve el botón **Nuevo rango**.
- **Actualizar**: puede abrir un rango, cambiarlo y guardarlo.
- **Eliminar**: ve el botón **Eliminar** en cada fila.

Si solo tiene **Consultar**, no ve los botones de crear, editar ni eliminar.

## Pantalla principal

La pantalla muestra una tabla con las columnas **Desde (UVT)**, **Hasta (UVT)**, **Porcentaje de retención**, **Adición (UVT)** y **Última modificación**. Los porcentajes se ven como **19 %**, no como 0,19.

![Listado de retención en la fuente](recursos/img/retencion-fuente/01-listado.png)

- **Buscar**: escriba cualquier valor del rango. Por ejemplo, un número o un porcentaje.
- **Ordenar**: pulse el encabezado de una columna.
- **Páginas**: la tabla se divide en páginas, con controles de abajo.

La lista se muestra tal como está guardada. La pantalla no cambia ningún valor por usted.

Estados de la pantalla:

- **Cargando**: mientras se obtiene la lista.
- **Vacío**: la compañía todavía no tiene rangos. Si tiene permiso de crear, verá el botón **Nuevo rango**.
- **Sin resultados**: la búsqueda no encuentra nada. Cambie el texto para buscar de nuevo.
- **Error**: la lista no carga. Pulse **Reintentar**.

![Retención en la fuente vacía](recursos/img/retencion-fuente/02-vacio.png)

## Crear un rango

1. Pulse **Nuevo rango**.
2. Escriba **Desde (UVT)**, **Hasta (UVT)**, el **Porcentaje de retención (%)** y la **Adición (UVT)**.
3. Pulse **Guardar**.

![Crear un rango](recursos/img/retencion-fuente/03-crear.png)

Campos:

- **Desde (UVT)**: obligatorio. Número entero entre 1 y 9999.
- **Hasta (UVT)**: obligatorio. Número entero entre 1 y 9999.
- **Porcentaje de retención (%)**: número entero de 0 a 100. Escriba **19** para 19 %. No admite decimales.
- **Adición (UVT)**: número entero de 0 a 9999.

Si los campos de porcentaje o de adición se dejan vacíos, se guardan como 0.

Si un campo no cumple, el aviso aparece junto a ese campo y el diálogo conserva lo que escribió.

La pantalla no revisa si los rangos se cruzan, ni si el valor **Hasta** es menor que el **Desde**. Revise los valores con su contador antes de guardar.

![Validación al guardar](recursos/img/retencion-fuente/04-crear-validacion.png)

## Editar un rango

1. Busque el rango y pulse **Editar** en su fila.
2. Cambie los datos que necesite. El porcentaje aparece como **19**, el mismo número que escribió.
3. Pulse **Guardar**.

Si no cambia nada, la pantalla no guarda nada.

![Editar un rango](recursos/img/retencion-fuente/05-editar.png)

## Eliminar un rango

1. Pulse **Eliminar** en la fila del rango.
2. Revise el rango en el diálogo. El texto muestra el rango, con este formato (dato de ejemplo): **Desde 1 hasta 100 UVT, 10 %**.
3. Confirme.

![Confirmar eliminar](recursos/img/retencion-fuente/06-eliminar-confirmar.png)

Esta pantalla no bloquea la eliminación por uso. Antes de eliminar un rango, confirme con su contador que la nómina ya no lo necesita.

Esta pantalla no exporta ni importa archivos de Excel.

## Cambios de otros usuarios en vivo

Si otro usuario crea, cambia o elimina un rango, la lista se actualiza sola, la fila cambiada se resalta por unos segundos y aparece un aviso. Su búsqueda, su orden y la página en que está se conservan.

Si tiene abierto el diálogo de un rango que otro usuario cambió, verá el aviso **Otro usuario modificó este rango mientras lo editabas. Si guardas, reemplazarás sus cambios.** Con el botón **Ver sus cambios** el diálogo se rehace con la versión nueva. Si el rango fue eliminado mientras lo edita, el botón **Guardar** se deshabilita.

## Preguntas frecuentes

**¿La aplicación calcula o corrige los porcentajes?**
No. La pantalla guarda lo que usted escribe y no cambia ningún valor de la tabla.

**¿Dónde están los valores legales de la retención?**
Esta pantalla no los trae. Los rangos y porcentajes los define su empresa con su contador.

**¿Por qué no puedo guardar un porcentaje con decimales?**
El porcentaje se escribe con números enteros, de 0 a 100. Si su contador necesita otro valor, consúltelo antes de cambiar la tabla.

**¿Por qué no veo el botón Nuevo rango?**
Su usuario no tiene permiso para crear. Pida a su administrador que se lo asigne.

**¿Por qué no veo el botón Eliminar?**
Su usuario no tiene permiso para eliminar. Pida a su administrador que lo revise.
