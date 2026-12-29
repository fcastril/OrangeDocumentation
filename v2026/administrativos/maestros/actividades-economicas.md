[Regresar a Administrativos](../readme.md)

---

# 🧾 Actividades económicas

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoI-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-ActividadesEconomicas-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Las **actividades económicas** son las actividades que se pueden asignar a los terceros de la compañía. Cada actividad tiene un **código** numérico y un **nombre**.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** las actividades de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> ℹ️ La lista se carga por páginas desde el servidor, porque puede tener muchos registros.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Actividades económicas**.

---

## 🖥️ Pantalla principal

![Listado de actividades](../recursos/img/actividades-economicas/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **En vivo** | Los cambios de otros usuarios aparecen solos. |
| **Nueva actividad económica** | Crea una actividad. |
| **Buscar por código o nombre** | Busca en el servidor mientras escribe. |
| **Importar** | Crea o actualiza actividades desde Excel. Ver [Importar actividades económicas](actividades-economicas-importar.md). |
| **Exportar a Excel** | Descarga **todas** las actividades del filtro, no solo la página visible. |
| **Lápiz** / **Papelera** | Editar o eliminar la actividad de esa fila. Están en la **primera columna**. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Actividades económicas:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nueva actividad económica**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

![Solo consulta](../recursos/img/actividades-economicas/08-solo-consulta.png)

---

## ➕ Crear una actividad económica

1. Haga clic en **Nueva actividad económica**.
2. Complete los campos y haga clic en **Guardar** (o presione **Enter**).

![Crear actividad](../recursos/img/actividades-economicas/02-crear.png)

| Campo | Obligatorio | Reglas | Ejemplo |
|-------|:-----------:|--------|---------|
| **Código** | ✅ | Solo números, hasta 5 dígitos. No se puede repetir en la compañía. | `4711` |
| **Nombre** | ✅ | Hasta 200 caracteres, sin comas ni punto y coma. | `Comercio al por menor` |

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Completa Código. / Completa Nombre. | Complete el campo. |
| Código solo admite números. | Quite letras y símbolos. |
| El nombre no puede tener comas ni punto y coma. | Corrija el nombre. |
| Ya existe una actividad económica con el código … | Use otro código. |

![Código duplicado](../recursos/img/actividades-economicas/04-codigo-duplicado.png)

![Nombre con separadores](../recursos/img/actividades-economicas/05-nombre-con-separadores.png)

---

## ✏️ Editar una actividad económica

1. Haga clic en el **lápiz** de la actividad.
2. Cambie los datos y haga clic en **Guardar**.

![Editar actividad](../recursos/img/actividades-economicas/03-editar.png)

---

## 🗑️ Eliminar una actividad económica

1. Haga clic en la **papelera** de la actividad.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/actividades-economicas/06-confirmar-eliminar.png)

Una actividad **no se puede eliminar** si tiene terceros relacionados:

> No se puede eliminar … : tiene terceros relacionados.

![Actividad en uso](../recursos/img/actividades-economicas/07-en-uso.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `actividades-economicas_AAAA-MM-DD.xlsx` con **todas** las actividades del filtro actual.

---

## 🔄 Cambios de otros usuarios

Si otro usuario crea, cambia, elimina o importa actividades, la lista se actualiza sola y conserva la página, la búsqueda y el orden. Si está editando una actividad que otro usuario cambió, verá el aviso y podrá **Ver sus cambios**.
