[Regresar a Producción](../readme.md)

---

# Operaciones

![Listado de operaciones con su tipo, su código, su descripción y sus marcas de en uso y última operación](../recursos/img/operaciones/01-listado.png)

---

## Descripción

Las **operaciones** son los pasos de las rutas de producción: por ejemplo, **corte**, **costura** o **empaque**. Cada operación pertenece a un [tipo de operación](tipos-operacion.md) y se muestra con su **ícono** y su **color** en todas las pantallas de producción.

Desde esta opción puede:

- Ver el listado de operaciones y buscarlas.
- Crear una operación nueva.
- Editar una operación.
- Eliminar una operación que no esté en uso.

Las operaciones se configuran también en [Configuración de producción](../configuracion/configuracion-produccion.md), donde se elige cómo se ejecutan y en qué unidad de tiempo.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Maestros**, haga clic en **Operaciones**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el listado y buscar. |
| **Crear** | Crear una operación nueva. |
| **Actualizar** | Editar una operación. |
| **Eliminar** | Eliminar una operación. |

Si falta un permiso, el botón correspondiente no aparece.

---

## Pantalla principal

La pantalla muestra una tabla con estas columnas:

| Columna | Qué significa |
|---------|---------------|
| **Tipo Operación** | Tipo al que pertenece la operación. |
| **Código Operación** | Código de la operación: letras y números, en MAYÚSCULAS. |
| **Descripción Operación** | Nombre que se muestra en las pantallas, con su ícono y su color. |
| **Última operación** | Marca **Sí** cuando la operación es la última de la ruta. |
| **En uso** | **En uso** si la operación está en alguna ruta o movimiento; **Sin uso** si no lo está. |
| **Acciones** | Botones de la fila: **Editar** y **Eliminar**. |

Use el buscador para filtrar. Si ninguna operación coincide, verá «Ningún registro coincide con la búsqueda.». Si todavía no hay operaciones, verá «Aún no hay registros», con la indicación «Crea el primero.».

Si otra persona cambia una operación mientras usted mira el listado, verá el aviso **En vivo** y la lista se actualiza sola.

---

## Crear una operación

1. Haga clic en **Crear**.
2. Elija el **Tipo Operación**. Es obligatorio.
3. Escriba el **Código Operación**: letras y números, en MAYÚSCULAS, hasta 20 caracteres. Es obligatorio.
4. Escriba la **Descripción Operación**. Es obligatoria.
5. Opcional: marque **Es última operación** si esta operación es la última de la ruta.
6. Elija el **ícono** y el **color**, como se explica en la siguiente sección.
7. Revise la **Vista previa**.
8. Haga clic en **Guardar**. Verá «Registro creado correctamente.».

### Marcar la última operación

Al marcar **Es última operación**, lea el aviso: **la última operación no se traslada**, es decir, no aparece en los saldos de los movimientos de producción.

Si ya hay otra operación marcada como última en su compañía, verá el aviso: «Ya hay otra operación marcada como última en esta compañía: … Puedes guardar igual, pero revisa que sea la correcta.». Puede guardar, pero revise que la marca quede en la operación correcta.

### Ícono

Elija el ícono de una lista. Si no elige ninguno, se usa el ícono asignado por defecto según la paleta. Puede buscar un ícono por nombre.

### Color

El color se elige de la **paleta** o se escribe como un nombre (por ejemplo, `red` o `blue`) o como un código hexadecimal (por ejemplo, `#RRGGBB`).

- Si deja el color **vacío**, el sistema asigna uno de la paleta.
- El texto del chip se calcula solo, en blanco o en casi negro, para que se lea bien sobre el color.
- Si escribe un color no válido, verá: «Color no válido: usa un nombre (black, red, blue…) o un hex (#RRGGBB).».

### Vista previa

La **Vista previa** muestra cómo se ve la operación en las pantallas: como **Chip**, en modo **Compacto** o **En tablas**. Si no eligió ícono o color, la vista previa muestra el que el sistema asignó por defecto.

Si la operación tiene su ícono y su color configurados, verá «Ícono y color configurados.».

Mensajes al guardar:

| Mensaje | Qué hacer |
|---------|-----------|
| «Ya existe una operación con ese código. No se guardó nada.» | Cambie el código. |
| «El código de la operación no es válido: letras y números, hasta 20 caracteres.» | Corrija el código. |
| «El color no es válido: use un nombre (black, red…) o un hex (#RRGGBB).» | Corrija el color. |
| «El tipo de operación elegido no es válido.» | Vuelva a elegir el tipo. |
| «Campo obligatorio.» | Escriba el dato que falta. |

---

## Editar una operación

1. Haga clic en **Editar** en la fila de la operación.
2. Cambie los datos que necesite.
3. Haga clic en **Guardar**. Verá «Registro actualizado correctamente.».

Si la operación ya no existe, verá: «El registro ya no existe. El listado se actualizó.».

---

## Eliminar una operación

1. Haga clic en **Eliminar** en la fila de la operación.
2. Confirme: «¿Está seguro de eliminar este Registro? No podrá recuperarlo.». Responda **Sí** o **No**.
3. Verá «Registro eliminado correctamente.».

**No se puede eliminar una operación en uso.** Si está en uso, verá: «No se puede eliminar mientras esté en uso.», con el detalle: cuántas referencias la usan en su ruta y cuántos movimientos de producción la usan. Para eliminarla, primero quite la operación de esas rutas o anule esos movimientos.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No se pudo cargar el listado» | Su búsqueda se conserva. Inténtelo de nuevo. |
| «Tu perfil no tiene permiso para esta acción.» | Pida a su administrador que revise sus permisos. |
| «No se pudo completar la operación. No se guardó nada; inténtalo de nuevo.» | Vuelva a intentar. |
| «Sin respuesta del servidor. Inténtalo de nuevo; no se duplicará nada.» | Vuelva a intentar. |

---

## Preguntas frecuentes

### ¿Por qué no puedo eliminar una operación?

Porque está **en uso**: está en una ruta de producción o tiene movimientos. Quítela de esas rutas o anule esos movimientos primero.

### ¿Qué pasa si marco la operación como última?

La operación **no se traslada**: no aparece en los saldos de los movimientos de producción. Úsela solo para el último paso de la ruta.

### ¿Por qué veo el color «black» en una operación?

En el sistema anterior, «black» significaba «sin color configurado». Si lo ve, el sistema usa el color de la paleta. Puede cambiarlo en **Editar**.

### ¿Por qué el ícono no es el mismo que tenía en el sistema anterior?

Los íconos del sistema anterior se traducen a íconos equivalentes del sistema actual. Si una equivalencia no existe, se muestra el ícono de la paleta.

### ¿Cómo cambio el tiempo de la operación?

En [Configuración de producción](../configuracion/configuracion-produccion.md), sección **Operaciones**: allí se elige la ejecución y la unidad de tiempo de cada operación.

---

[Regresar a Producción](../readme.md)
