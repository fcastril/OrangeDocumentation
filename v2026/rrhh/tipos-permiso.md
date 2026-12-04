[Regresar a Talento Humano](readme.md)

---

# TIPOS DE PERMISO

## Qué es

Los **tipos de permiso** son las razones por las que un empleado pide un permiso, por ejemplo, **Cita médica** o **Calamidad doméstica**. Cada tipo tiene un código y un nombre. Las solicitudes de permiso de la compañía usan estos tipos.

Desde aquí consulta, crea, edita y elimina los tipos de permiso de su compañía.

## Cómo llegar

- Abra **Talento Humano** en el menú principal y luego **Maestros > Tipos de permiso**.
- Necesita permiso de **Consultar** sobre Tipos de permiso. Si no ve la opción, pida a su administrador que se lo asigne.

## Permisos

- **Consultar**: ve el listado y puede buscar, ordenar y cambiar de página.
- **Crear**: ve el botón **Nuevo tipo de permiso**.
- **Actualizar**: puede abrir un tipo, cambiarlo y guardarlo.
- **Eliminar**: ve el botón **Eliminar** en cada fila.

Si solo tiene **Consultar**, no ve los botones de crear, editar ni eliminar.

## Pantalla principal

La pantalla muestra una tabla con las columnas **Código**, **Nombre** y **Última modificación**. Al entrar, aparece primero el último tipo registrado.

![Listado de tipos de permiso](recursos/img/tipos-permiso/01-listado.png)

- **Buscar**: escriba parte del código o del nombre. No importan las mayúsculas ni las tildes.
- **Ordenar**: pulse el encabezado de una columna.
- **Páginas**: la tabla se divide en páginas, con controles de abajo.

Estados de la pantalla:

- **Cargando**: mientras se obtiene la lista.
- **Vacío**: la compañía todavía no tiene tipos de permiso. Si tiene permiso de crear, verá el botón **Nuevo tipo de permiso**.
- **Sin resultados**: la búsqueda no encuentra nada. Cambie el texto para buscar de nuevo.
- **Error**: la lista no carga. Pulse **Reintentar**.

![Tipos de permiso vacíos](recursos/img/tipos-permiso/02-vacio.png)

## Crear un tipo de permiso

1. Pulse **Nuevo tipo de permiso**.
2. Escriba el **Código** y el **Nombre**.
3. Pulse **Guardar**.

![Crear un tipo de permiso](recursos/img/tipos-permiso/03-crear.png)

Campos:

- **Código**: obligatorio, hasta 10 caracteres. Puede usar letras, números y guiones. Se guarda en mayúsculas.
- **Nombre**: obligatorio, hasta 100 caracteres. No admite comas ni punto y coma.

Si un campo no cumple, el aviso aparece junto a ese campo y el diálogo conserva lo que escribió.

- El código no puede repetirse en la compañía. Si ya existe, la pantalla no guarda y le indica el error junto al código.

![Validación al guardar](recursos/img/tipos-permiso/04-crear-validacion.png)

## Editar un tipo de permiso

1. Busque el tipo y pulse **Editar** en su fila.
2. Cambie los datos que necesite.
3. Pulse **Guardar**.

Si no cambia nada, la pantalla no guarda nada.

Si cambia el código de un tipo que ya existía, la pantalla le muestra un aviso antes de guardar: **Vas a cambiar el código** del tipo de permiso existente. El cambio no afecta a las solicitudes que ya usan el tipo, porque se reconocen por dentro del sistema y no por el código.

![Editar un tipo de permiso](recursos/img/tipos-permiso/05-editar.png)

## Eliminar un tipo de permiso

1. Pulse **Eliminar** en la fila del tipo.
2. Revise el código y el nombre en el diálogo y confirme.

![Confirmar eliminar](recursos/img/tipos-permiso/06-eliminar-confirmar.png)

Si el tipo ya se usa en otros módulos, por ejemplo en solicitudes de permiso, no se elimina. La pantalla indica que el tipo **tiene información relacionada en otros módulos**, y el tipo sigue en la lista.

![Tipo en uso](recursos/img/tipos-permiso/07-eliminar-en-uso.png)

Esta pantalla no exporta ni importa archivos de Excel.

## Cambios de otros usuarios en vivo

Si otro usuario crea, cambia o elimina un tipo, la lista se actualiza sola, la fila cambiada se resalta por unos segundos y aparece un aviso. Su búsqueda, su orden y la página en que está se conservan.

Si tiene abierto el diálogo de un tipo que otro usuario cambió, verá el aviso **Otro usuario modificó este tipo de permiso mientras lo editabas. Si guardas, reemplazarás sus cambios.** Con el botón **Ver sus cambios** el diálogo se rehace con la versión nueva. Si el tipo fue eliminado mientras lo edita, el botón **Guardar** se deshabilita.

## Preguntas frecuentes

**¿Por qué no veo el botón Nuevo tipo de permiso?**
Su usuario no tiene permiso para crear. Pida a su administrador que se lo asigne.

**¿Por qué no veo los botones Editar o Eliminar?**
Su usuario no tiene permiso para cambiar o eliminar. Pida a su administrador que lo revise.

**¿Por qué no puedo eliminar un tipo de permiso?**
Otro módulo de la compañía lo está usando. Mientras esté en uso, no se elimina.

**¿Puedo cambiar el código de un tipo que ya se usa?**
Sí. Antes de guardar, la pantalla muestra un aviso con el código anterior. Los demás módulos reconocen el tipo por dentro del sistema, no por el código.

**¿Puedo cargar varios tipos desde un archivo de Excel?**
No. Por ahora, los tipos de permiso se registran uno a uno en esta pantalla.
