[Regresar a Administrativos](../readme.md)

---

# 📘 Manuales

![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Documentacion-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Manuales-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Esta pantalla guarda los **manuales** de Administrativos de su compañía. Cada documento tiene un **código**, una **descripción** y uno o varios **archivos de versión**, para que todo el equipo use siempre la versión vigente.

> 💡 Cada pestaña del navegador trabaja con **una compañía**. El nombre de la compañía se ve en la barra superior.

> 📘 Pulse el botón **?** junto al título para abrir esta ayuda desde la misma pantalla.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. Abra el grupo **Documentación** y haga clic en **Manuales**.

Si su usuario no tiene el permiso **Consultar**, la pantalla muestra el aviso **No tienes acceso a esta sección**.

Permisos de la pantalla:

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver la lista y abrir o descargar los archivos. |
| **Crear** | Ver el botón **Nuevo documento** y guardar un manual nuevo. |
| **Actualizar** | Editar la descripción y el código del manual, agregar versiones y editar versiones. |
| **Eliminar** | Quitar una versión y eliminar el manual completo. |

Con solo **Consultar**, la pantalla muestra los documentos en modo de lectura.

---

## 🖥️ Pantalla principal

La pantalla muestra una tabla con un renglón por manual.

| Columna | Qué significa |
|---------|---------------|
| **Acciones** (primera) | **Editar** (o **Ver**, si no tiene Actualizar), **Abrir archivo** y **Eliminar** (solo con ese permiso). |
| **Código** | Identificador del manual. Siempre va en mayúsculas. |
| **Descripción** | Para qué sirve el manual. |
| **Última versión** | Número de la versión más reciente. Si aún no tiene versiones, aparece **Sin versión**. |
| **Archivo** | Nombre y extensión del archivo de la última versión. |
| **Usuario** | Quién guardó la última versión. |
| **Fecha** | Cuándo se guardó, en la zona horaria de su compañía. |

Arriba de la tabla encontrará:

- **Nuevo documento** (verde): abre el formulario para guardar un manual nuevo. Solo aparece con el permiso **Crear**.
- **Buscar**: escriba una parte del código, de la descripción o del nombre del documento.
- **Versiones**: filtro con dos opciones, **Todos** y **Solo sin versión**. Use **Limpiar filtros** para volver a ver todo.

![Lista de manuales](../recursos/img/documentacion/01-manuales-lista.png)

Si la sección no tiene manuales, verá **Aún no hay documentos**. Con el permiso **Crear** le indica que guarde el primero.

![Sin manuales](../recursos/img/documentacion/02-manuales-vacio.png)

---

## ➕ Crear un manual

1. Con el permiso **Crear**, haga clic en **Nuevo documento**.
2. Complete los datos del documento y del primer archivo de versión.
3. Haga clic en **Guardar**.

![Nuevo documento](../recursos/img/documentacion/03-manuales-crear.png)

Si el código ya existe en la compañía, verá el aviso de código repetido y debe usar otro.

---

## ✏️ Editar un manual y sus versiones

- **Editar** cambia la descripción y el código. Si cambia el código, verá un aviso antes de guardar.
- **Agregar versión** guarda un archivo nuevo como la versión vigente. Una versión con el mismo número no se puede repetir.
- **Editar versión** corrige los datos de una versión ya guardada.

![Editar manual](../recursos/img/documentacion/04-manuales-editar.png)

---

## 🗑️ Eliminar

- **Quitar versión**: elimina solo esa versión. Pide confirmación.
- **Eliminar documento**: elimina el manual completo con todas sus versiones. Pide confirmación y no se puede deshacer.

![Confirmar eliminación](../recursos/img/documentacion/05-manuales-eliminar.png)

---

## 📂 Abrir un archivo

Haga clic en **Abrir archivo** para ver o descargar la versión vigente. Los PDF se abren en una pestaña nueva; los demás formatos se descargan.

---

## 🔄 Cambios de otros usuarios

La lista se actualiza sola cuando otro usuario guarda, cambia o elimina un documento. Si estaba editando un documento que otro usuario eliminó, verá el aviso y no podrá guardarlo.

---

## ❓ Preguntas frecuentes

**¿Por qué no veo el botón Nuevo documento?**
Su perfil no tiene el permiso **Crear** sobre esta opción.

**¿Qué pasa si subo una versión nueva?**
La versión nueva queda como vigente; las anteriores se conservan, salvo que las quite.
