[Regresar a Producción](../readme.md)

---

# Tipos de Operación

![Listado de tipos de operación con su código, su nombre y la marca de en uso](../recursos/img/tipos-operacion/01-listado.png)

---

## Descripción

Los **tipos de operación** clasifican las operaciones de producción: por ejemplo, **corte**, **confección** o **acabados**. Cada [operación](operaciones.md) pertenece a un tipo.

Desde esta opción puede:

- Ver el listado de tipos y buscarlos.
- Crear un tipo nuevo.
- Editar un tipo.
- Eliminar un tipo que no esté en uso.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Maestros**, haga clic en **Tipos de Operación**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el listado y buscar. |
| **Crear** | Crear un tipo nuevo. |
| **Actualizar** | Editar un tipo. |
| **Eliminar** | Eliminar un tipo. |

Si falta un permiso, el botón correspondiente no aparece. Si la pantalla no le permite consultar, verá: «No tienes acceso a esta opción».

---

## Pantalla principal

La pantalla muestra una tabla con estas columnas:

| Columna | Qué significa |
|---------|---------------|
| **Código** | Código del tipo: letras y números, en MAYÚSCULAS. |
| **Nombre** | Nombre del tipo. |
| **En uso** | **En uso** si hay operaciones asociadas al tipo; **Sin uso** si no las hay. |
| **Acciones** | Botones de la fila: **Editar** y **Eliminar**. |

Use el buscador para filtrar por código o por nombre. Si ningún tipo coincide, verá «Ningún registro coincide con la búsqueda.». Si todavía no hay tipos, verá «Aún no hay registros», con la indicación «Crea el primero.».

Si otra persona crea, cambia o elimina un tipo mientras usted mira el listado, verá el aviso **En vivo** y la lista se actualiza sola.

---

## Crear un tipo de operación

1. Haga clic en **Crear**.
2. Escriba el **Código**. Use letras y números, hasta 20 caracteres. Se guarda en MAYÚSCULAS. Es obligatorio.
3. Escriba el **Nombre**. Es obligatorio, hasta 100 caracteres y sin comas.
4. Haga clic en **Guardar**. Verá «Registro creado correctamente.».

Si quiere salir sin guardar, haga clic en **Cancelar**.

Mensajes al guardar:

| Mensaje | Qué hacer |
|---------|-----------|
| «Campo obligatorio.» | Escriba el dato que falta. |
| «Ya existe un tipo de operación con ese código. No se guardó nada.» | Cambie el código. |
| «El código del tipo no es válido: letras y números, hasta 20 caracteres.» | Corrija el código. |
| «El nombre del tipo no es válido: obligatorio, hasta 100 caracteres y sin comas.» | Corrija el nombre. |
| «No se pudo guardar» | Revise los mensajes en rojo, corrija y guarde otra vez. |

---

## Editar un tipo de operación

1. Haga clic en **Editar** en la fila del tipo.
2. Cambie los datos que necesite.
3. Haga clic en **Guardar**. Verá «Registro actualizado correctamente.».

Si otra persona cambió el registro antes que usted, el listado se actualiza y verá el aviso correspondiente. Revise el dato y vuelva a intentarlo.

---

## Eliminar un tipo de operación

1. Haga clic en **Eliminar** en la fila del tipo.
2. Confirme: «¿Está seguro de eliminar este Registro? No podrá recuperarlo.». Responda **Sí** o **No**.
3. Verá «Registro eliminado correctamente.».

**No se puede eliminar un tipo que está en uso.** Si tiene operaciones asociadas, verá: «Tiene operaciones asociadas.». Para poder eliminarlo, primero cambie esas operaciones a otro tipo o elimínelas (ver [Operaciones](operaciones.md)).

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No se pudo cargar el listado» | Su búsqueda se conserva. Inténtelo de nuevo. |
| «El registro ya no existe. El listado se actualizó.» | El tipo fue eliminado por otra persona. Revise el listado. |
| «Tu perfil no tiene permiso para esta acción.» | Pida a su administrador que revise sus permisos. |
| «Sin respuesta del servidor. Inténtalo de nuevo; no se duplicará nada.» | Vuelva a intentar. |

---

## Preguntas frecuentes

### ¿Por qué no puedo eliminar un tipo?

Porque está **en uso**: tiene operaciones asociadas. Cambie esas operaciones a otro tipo o elimínelas primero.

### ¿Qué significa «Sin uso»?

Que ninguna operación está asociada a ese tipo, así que se puede eliminar.

### ¿Por qué el código aparece en mayúsculas?

Los códigos se guardan siempre en MAYÚSCULAS.

---

[Regresar a Producción](../readme.md)
