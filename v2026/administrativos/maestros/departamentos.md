[Regresar a Administrativos](../readme.md)

---

# 🏛️ Departamentos

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoI-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Departamentos-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Los **departamentos** (o estados, según el país) agrupan las ciudades. Cada departamento tiene un **código**, un **nombre**, una **región** y el **código del país**.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** los departamentos de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Departamentos**.

---

## 🖥️ Pantalla principal

![Listado de departamentos](../recursos/img/departamentos/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **En vivo** | Los cambios de otros usuarios aparecen solos. |
| **Nuevo departamento** | Crea un departamento. |
| **Buscar por código, nombre o región** | Filtra el listado mientras escribe. |
| **Importar** | Crea o actualiza departamentos desde Excel. Ver [Importar departamentos](departamentos-importar.md). |
| **Exportar a Excel** | Descarga el listado con el filtro y el orden de pantalla. |
| **Lápiz** / **Papelera** | Editar o eliminar el departamento de esa fila. Están en la **primera columna**. |
| **Código**, **Nombre**, **Región**, **Código país** | Datos del departamento. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Departamentos:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nuevo departamento**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

![Solo consulta](../recursos/img/departamentos/08-solo-consulta.png)

---

## ➕ Crear un departamento

1. Haga clic en **Nuevo departamento**.
2. Complete los campos y haga clic en **Guardar** (o presione **Enter**).

![Crear departamento](../recursos/img/departamentos/02-crear.png)

| Campo | Obligatorio | Reglas | Ejemplo |
|-------|:-----------:|--------|---------|
| **Código** | ✅ | Solo números, hasta 5 dígitos. No se puede repetir en la compañía. | `11` |
| **Nombre** | ✅ | Hasta 100 caracteres, sin comas ni punto y coma. | `Antioquia` |
| **Región** | ✅ | Hasta 50 caracteres, sin comas ni punto y coma. | `Andina` |
| **Código país** | ✅ | Solo números, hasta 5 dígitos. Es un dato de texto: no busca otra lista. | `57` |

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Completa el campo indicado. | Todos los campos son obligatorios. |
| Código solo admite números. / Código país solo admite números. | Quite letras y símbolos. |
| El nombre no puede tener comas ni punto y coma. | Corrija el nombre. El sistema no lo cambia por usted. |
| Ya existe un departamento con el código … | Use otro código. |

![Código duplicado](../recursos/img/departamentos/04-codigo-duplicado.png)

![Nombre con separadores](../recursos/img/departamentos/05-nombre-con-separadores.png)

---

## ✏️ Editar un departamento

1. Haga clic en el **lápiz** del departamento.
2. Cambie los datos y haga clic en **Guardar**.

![Editar departamento](../recursos/img/departamentos/03-editar.png)

> ⚠️ Si un departamento ya registrado tiene una coma o un punto y coma en el nombre, al editarlo debe corregirlo para poder guardar.

---

## 🗑️ Eliminar un departamento

1. Haga clic en la **papelera** del departamento.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/departamentos/06-confirmar-eliminar.png)

Un departamento **no se puede eliminar** si tiene ciudades relacionadas:

> No se puede eliminar … : tiene ciudades relacionadas.

![Departamento en uso](../recursos/img/departamentos/07-en-uso.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `departamentos_AAAA-MM-DD.xlsx` con **todos** los departamentos del filtro actual.

---

## 🔄 Cambios de otros usuarios

Si otro usuario crea, cambia, elimina o importa departamentos, la lista se actualiza sola. Si está editando un departamento que otro usuario cambió, verá el aviso y podrá **Ver sus cambios**.

---

## ❓ Preguntas frecuentes

**¿Por qué el código del país no es una lista para elegir?**
Es un código numérico que se guarda tal cual, como en la configuración anterior.
