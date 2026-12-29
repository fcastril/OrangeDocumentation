[Regresar a Administrativos](../readme.md)

---

# 🚚 Rutas

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoI-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Rutas-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Las **rutas** son las rutas de entrega y visita de la compañía. Cada ruta tiene un **código** y un **nombre**. Las sucursales de los clientes pueden asignarse a una ruta.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** las rutas de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> 💡 Cada pestaña del navegador trabaja con **una compañía**.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Rutas**.

---

## 🖥️ Pantalla principal

![Listado de rutas](../recursos/img/rutas/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **En vivo** | Los cambios de otros usuarios aparecen solos. |
| **Nueva ruta** | Crea una ruta. |
| **Buscar por código o nombre** | Filtra el listado mientras escribe. |
| **Importar** | Crea o actualiza rutas desde Excel. Ver [Importar rutas](rutas-importar.md). |
| **Exportar a Excel** | Descarga el listado con el filtro y el orden de pantalla. |
| **Lápiz** / **Papelera** | Editar o eliminar la ruta de esa fila. Están en la **primera columna**. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Rutas:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nueva ruta**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

![Solo consulta](../recursos/img/rutas/08-solo-consulta.png)

---

## ➕ Crear una ruta

1. Haga clic en **Nueva ruta**.
2. Complete los campos y haga clic en **Guardar** (o presione **Enter**).

![Crear ruta](../recursos/img/rutas/02-crear.png)

| Campo | Obligatorio | Reglas | Ejemplo |
|-------|:-----------:|--------|---------|
| **Código** | ✅ | Hasta 5 caracteres. Se guarda **siempre en MAYÚSCULAS**. No se puede repetir en la compañía. | `RT01` |
| **Nombre** | ✅ | Hasta 50 caracteres, sin comas ni punto y coma. | `Ruta centro` |

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Completa Código. / Completa Nombre. | Complete el campo. |
| Código admite hasta 5 caracteres. | Acórtelo. |
| El nombre no puede tener comas ni punto y coma. | Use otros signos. El sistema no borra esos caracteres en silencio. |
| Ya existe una ruta con el código … | Use otro código. |

![Código duplicado](../recursos/img/rutas/04-codigo-duplicado.png)

![Nombre con separadores](../recursos/img/rutas/05-nombre-con-separadores.png)

---

## ✏️ Editar una ruta

1. Haga clic en el **lápiz** de la ruta.
2. Cambie los datos y haga clic en **Guardar**.

![Editar ruta](../recursos/img/rutas/03-editar.png)

> ⚠️ **Cambiar el código** está permitido, pero verá un aviso: los documentos y archivos externos que usen el código anterior deberán actualizarse.

---

## 🗑️ Eliminar una ruta

1. Haga clic en la **papelera** de la ruta.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/rutas/06-confirmar-eliminar.png)

Una ruta **no se puede eliminar** si tiene sucursales de clientes relacionadas:

> No se puede eliminar … : tiene sucursales de clientes relacionados.

![Ruta en uso](../recursos/img/rutas/07-en-uso.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `rutas_AAAA-MM-DD.xlsx` con **todas** las rutas del filtro actual.

---

## 🔄 Cambios de otros usuarios

Si otro usuario crea, cambia, elimina o importa rutas, la lista se actualiza sola. Si está editando una ruta que otro usuario cambió, verá el aviso y podrá **Ver sus cambios**.

---

## ❓ Preguntas frecuentes

**¿Por qué el código se guarda en mayúsculas?**
Así se guarda siempre, sin importar cómo lo escriba.
