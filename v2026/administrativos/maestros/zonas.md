[Regresar a Administrativos](../readme.md)

---

# 🗺️ Zonas

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoI-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Zonas-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Las **zonas** son las zonas comerciales de la compañía. Se asignan a ciudades, clientes y vendedores. Cada zona tiene un **código** y un **nombre**.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** las zonas de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> 💡 Cada pestaña del navegador trabaja con **una compañía**.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Zonas**.

---

## 🖥️ Pantalla principal

![Listado de zonas](../recursos/img/zonas/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **En vivo** | Los cambios de otros usuarios aparecen solos. |
| **Nueva zona** | Crea una zona. |
| **Buscar por código o nombre** | Filtra el listado mientras escribe. |
| **Importar** | Crea o actualiza zonas desde Excel. Ver [Importar zonas](zonas-importar.md). |
| **Exportar a Excel** | Descarga el listado con el filtro y el orden de pantalla. |
| **Lápiz** / **Papelera** | Editar o eliminar la zona de esa fila. Están en la **primera columna**. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Zonas:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nueva zona**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

![Solo consulta](../recursos/img/zonas/08-solo-consulta.png)

---

## ➕ Crear una zona

1. Haga clic en **Nueva zona**.
2. Complete los campos y haga clic en **Guardar** (o presione **Enter**).

![Crear zona](../recursos/img/zonas/02-crear.png)

| Campo | Obligatorio | Reglas | Ejemplo |
|-------|:-----------:|--------|---------|
| **Código** | ✅ | Hasta 5 caracteres. Se guarda **siempre en MAYÚSCULAS**. No se puede repetir en la compañía. | `ZN01` |
| **Nombre** | ✅ | Hasta 40 caracteres, sin comas ni punto y coma. | `Zona norte` |

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Completa Código. / Completa Nombre. | Complete el campo. |
| Código admite hasta 5 caracteres. | Acórtelo. |
| El nombre no puede tener comas ni punto y coma. | Use otros signos. El sistema no borra esos caracteres en silencio. |
| Ya existe una zona con el código … | Use otro código. |

![Código duplicado](../recursos/img/zonas/04-codigo-duplicado.png)

![Nombre con separadores](../recursos/img/zonas/05-nombre-con-separadores.png)

---

## ✏️ Editar una zona

1. Haga clic en el **lápiz** de la zona.
2. Cambie los datos y haga clic en **Guardar**.

![Editar zona](../recursos/img/zonas/03-editar.png)

> ⚠️ **Cambiar el código** está permitido, pero verá un aviso: los documentos y archivos externos que usen el código anterior deberán actualizarse.

Si una zona existente tiene una coma o un punto y coma en el nombre, debe corregirlo al editarla para poder guardar.

---

## 🗑️ Eliminar una zona

1. Haga clic en la **papelera** de la zona.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/zonas/06-confirmar-eliminar.png)

Una zona **no se puede eliminar** si tiene ciudades, clientes, vendedores o reglas de cartera relacionados:

> No se puede eliminar … : tiene ciudades, clientes, vendedores o reglas de cartera relacionados.

![Zona en uso](../recursos/img/zonas/07-en-uso.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `zonas_AAAA-MM-DD.xlsx` con **todas** las zonas del filtro actual.

---

## 🔄 Cambios de otros usuarios

Si otro usuario crea, cambia, elimina o importa zonas, la lista se actualiza sola. Si está editando una zona que otro usuario cambió, verá el aviso y podrá **Ver sus cambios**.

---

## ❓ Preguntas frecuentes

**¿Por qué el código se guarda en mayúsculas?**
Así se guarda siempre, sin importar cómo lo escriba.

**¿Puedo eliminar una zona que ya usan las ciudades?**
No. Primero cambie la zona de esas ciudades y luego elimine la zona.
