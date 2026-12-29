[Regresar a Administrativos](../readme.md)

---

# 🏢 Áreas

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoI-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Areas-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Las **áreas** son las dependencias de la compañía (por ejemplo, administración, producción o mantenimiento). Cada área tiene un **código** numérico y un **nombre**.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** las áreas de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> 💡 Cada pestaña del navegador trabaja con **una compañía**. Las áreas de una compañía no se ven en otra.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Áreas**.

---

## 🖥️ Pantalla principal

![Listado de áreas](../recursos/img/areas/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **En vivo** | Los cambios de otros usuarios aparecen solos. |
| **Nueva área** | Crea un área. |
| **Buscar por código o nombre** | Filtra el listado mientras escribe. No distingue mayúsculas ni tildes. |
| **Importar** | Crea o actualiza áreas desde Excel. Ver [Importar áreas](areas-importar.md). |
| **Exportar a Excel** | Descarga el listado con el filtro y el orden que tenga en pantalla. |
| **Lápiz** / **Papelera** | Editar o eliminar el área de esa fila. Están en la **primera columna**. |
| **Código**, **Nombre**, **Última modificación** | Datos del área. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Áreas:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nueva área**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

![Solo consulta](../recursos/img/areas/07-solo-consulta.png)

---

## ➕ Crear un área

1. Haga clic en **Nueva área**.
2. Complete los campos y haga clic en **Guardar** (o presione **Enter**).

![Crear área](../recursos/img/areas/02-crear.png)

| Campo | Obligatorio | Reglas | Ejemplo |
|-------|:-----------:|--------|---------|
| **Código** | ✅ | Solo números, hasta 5 dígitos. No se puede repetir en la compañía. | `10` |
| **Nombre** | ✅ | Hasta 40 caracteres, sin comas ni punto y coma. | `Administración` |

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Completa Código. / Completa Nombre. | Complete el campo. |
| Código solo admite números. | Quite letras y símbolos. |
| Nombre admite hasta 40 caracteres. | Acórtelo. |
| El nombre no puede tener comas ni punto y coma. | Use espacios o guiones en su lugar. El sistema no borra esos signos en silencio. |
| Ya existe un área con el código … | Use otro código. |

![Código duplicado](../recursos/img/areas/04-codigo-duplicado.png)

![Nombre con separadores](../recursos/img/areas/05-nombre-con-separadores.png)

---

## ✏️ Editar un área

1. Haga clic en el **lápiz** del área.
2. Cambie los datos y haga clic en **Guardar**.

![Editar área](../recursos/img/areas/03-editar.png)

> ⚠️ **Cambiar el código** está permitido, pero verá un aviso: los documentos y archivos externos que usen el código anterior deberán actualizarse.

Si un área que ya existía tiene una coma o un punto y coma en el nombre, al editarla debe corregir el nombre para poder guardar.

Si otro usuario eliminó el área mientras la editaba, verá **"Otro usuario eliminó esta área; ya no se puede guardar."**.

---

## 🗑️ Eliminar un área

1. Haga clic en la **papelera** del área.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/areas/06-confirmar-eliminar.png)

Un área **no se puede eliminar** si tiene activos fijos o contratistas relacionados. En ese caso verá:

> No se puede eliminar … : tiene activos fijos o contratistas relacionados.

![Área en uso](../recursos/img/areas/08-en-uso.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `areas_AAAA-MM-DD.xlsx` con **todas** las áreas del filtro actual, no solo las de la página visible.

---

## 🔄 Cambios de otros usuarios

Si otro usuario crea, cambia, elimina o importa áreas, la lista se actualiza sola y verá un aviso. Si está editando un área que otro usuario cambió, verá **"Otro usuario modificó esta área mientras lo editabas."** con la opción **Ver sus cambios**.

---

## ❓ Preguntas frecuentes

**¿Puedo tener dos áreas con el mismo código?**
No. El código es único dentro de la compañía.

**¿Por qué el código solo acepta números?**
El código del área es numérico, de hasta 5 dígitos.
