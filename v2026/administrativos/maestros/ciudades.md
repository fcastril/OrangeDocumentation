[Regresar a Administrativos](../readme.md)

---

# 🏙️ Ciudades

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoII-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Ciudades-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Las **ciudades** son los municipios que usa la compañía en terceros, sucursales, empleados y empresas. Cada ciudad pertenece a un **departamento**, a una **zona** y a un **país**.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** las ciudades de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> ℹ️ La lista de ciudades se carga por páginas desde el servidor, porque puede tener muchos registros. Buscar y ordenar también se hacen en el servidor.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Ciudades**.

---

## 🖥️ Pantalla principal

![Listado de ciudades](../recursos/img/ciudades/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral. |
| **En vivo** | Los cambios de otros usuarios aparecen solos. |
| **Nueva ciudad** | Crea una ciudad. |
| **Buscar por código o nombre** | Busca en el servidor mientras escribe. |
| **Importar** | Crea o actualiza ciudades desde Excel, por partes. Ver [Importar ciudades](ciudades-importar.md). |
| **Exportar a Excel** | Descarga **todas** las ciudades del filtro, no solo la página visible. |
| **Lápiz** / **Papelera** | Editar o eliminar la ciudad de esa fila. Están en la **primera columna**. |
| **Código**, **Código alterno**, **Nombre**, **Departamento**, **Zona**, **País** | Datos de la ciudad. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Ciudades:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nueva ciudad**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

![Solo consulta](../recursos/img/ciudades/08-solo-consulta.png)

---

## ➕ Crear una ciudad

1. Haga clic en **Nueva ciudad**.
2. Complete los campos y haga clic en **Guardar** (o presione **Enter**).

![Crear ciudad](../recursos/img/ciudades/02-crear.png)

| Campo | Obligatorio | Reglas |
|-------|:-----------:|--------|
| **Código** | ✅ | Solo números, hasta 5 dígitos. No se puede repetir en la compañía. |
| **Código alterno** | ✅ | Solo números, hasta 10 dígitos. |
| **Nombre** | ✅ | Hasta 50 caracteres, sin comas ni punto y coma. |
| **Departamento** | ✅ | Busque y elija el departamento por código o nombre. |
| **Zona** | ✅ | Busque y elija la zona por código o nombre. |
| **País** | ✅ | Busque y elija el país. El listado de países es de solo lectura y es común para todas las compañías. |

Los campos **Departamento**, **Zona** y **País** se buscan en una lista que se carga por partes: escriba una parte del código o del nombre y elija el resultado.

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Completa el campo indicado. / Elige el departamento (zona o país). | Complete el campo. |
| Código solo admite números. / Código alterno solo admite números. | Quite letras y símbolos. |
| El nombre no puede tener comas ni punto y coma. | Corrija el nombre. |
| Departamento (zona o país) ya no está disponible en su compañía. | Vuelva a elegir el dato de la lista. |
| Ya existe una ciudad con el código … | Use otro código. |

![Código duplicado](../recursos/img/ciudades/04-codigo-duplicado.png)

![Nombre con separadores](../recursos/img/ciudades/05-nombre-con-separadores.png)

---

## ✏️ Editar una ciudad

1. Haga clic en el **lápiz** de la ciudad.
2. Cambie los datos y haga clic en **Guardar**.

![Editar ciudad](../recursos/img/ciudades/03-editar.png)

Si el departamento, la zona o el país guardados ya no existen, el campo aparece como **Registro anterior**: debe elegir otro antes de guardar.

---

## 🗑️ Eliminar una ciudad

1. Haga clic en la **papelera** de la ciudad.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/ciudades/06-confirmar-eliminar.png)

Una ciudad **no se puede eliminar** si tiene terceros, sucursales, empleados o empresas relacionados:

> No se puede eliminar … : tiene terceros, sucursales, empleados o empresas relacionados.

![Ciudad en uso](../recursos/img/ciudades/07-en-uso.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `ciudades_AAAA-MM-DD.xlsx` con **todas** las ciudades del filtro y el orden actuales.

---

## 🔄 Cambios de otros usuarios

Si otro usuario crea, cambia, elimina o importa ciudades, la lista se actualiza sola y conserva la página, la búsqueda y el orden que tenga. Si está editando una ciudad que otro usuario cambió, verá el aviso y podrá **Ver sus cambios**.

---

## ❓ Preguntas frecuentes

**¿Por qué no encuentro la ciudad que busco en la lista de departamentos?**
Verifique que el departamento esté creado en [Departamentos](departamentos.md) antes de crear la ciudad.

**¿Puedo importar todas las ciudades de una vez?**
No. Un archivo admite hasta 1.000 filas. Vea [Importar ciudades](ciudades-importar.md) para hacerlo por partes.
