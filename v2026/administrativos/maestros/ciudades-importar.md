[Regresar a Ciudades](ciudades.md)

---

# 📥 Importar ciudades desde Excel

![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Ciudades-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Crea ciudades nuevas o **actualiza el nombre** de las existentes a partir de un archivo de Excel. Antes de guardar, el sistema le muestra qué va a crear, qué va a actualizar y qué filas tienen errores. **Nunca elimina ciudades.**

Como la compañía puede tener muchas ciudades, **importe por partes**: cada archivo admite hasta **1.000 filas**. Si tiene más, divida la lista en varios archivos y súbalos uno a uno.

> 🔐 Necesita el permiso **Exportar** sobre la opción Ciudades.

---

## 🎯 Acceso

En [Ciudades](ciudades.md), haga clic en **Importar**.

Pasos: **Plantilla y carga → Revisión → Resultado**.

---

## 1️⃣ Plantilla y carga

1. Haga clic en **Descargar plantilla**. Se descarga `ciudades-plantilla.xlsx` con estas columnas: **Código**, **Código alterno**, **Nombre**, **Código departamento**, **Código zona** y **Código país**.
2. Llene **una fila por ciudad**:
   - Si el **código ya existe**, se actualiza solo su **nombre**.
   - Si el **código no existe**, se **crea** la ciudad con todos sus datos.
3. Guarde el archivo y arrástrelo al recuadro, o haga clic en **Seleccionar archivo**.

| Regla | Detalle |
|-------|---------|
| Formato | Excel `.xlsx`. Solo se lee la **primera hoja**. |
| Tamaño | Hasta **1.000 filas** y **1 MB** por archivo. |
| Código, Código alterno, códigos de departamento, zona y país | Solo números. |
| Código departamento, Código zona y Código país | Deben existir en la compañía (departamento y zona) o en el catálogo de países. Si no existen, la fila aparece con error («No existe el departamento …», «No existe la zona …», «No existe el país …»). |
| Nombre | Hasta 50 caracteres, sin comas ni punto y coma. |

![Plantilla y carga](../recursos/img/ciudades/09-importar-plantilla.png)

---

## 2️⃣ Revisión

| Estado | Significado | ¿Se guarda? |
|--------|-------------|:-----------:|
| **Nueva** | El código no existe. | ✅ Sí |
| **Se actualiza** | El código existe y cambia el nombre. | ✅ Sí |
| **Sin cambios** | El código existe y el nombre es igual. | No |
| **Con error** | La fila tiene un problema. Ver el motivo. | No |

Si en una ciudad existente el departamento, la zona, el país o el código alterno son distintos, la revisión lo advierte: **"Solo cambia el nombre"**. Esos datos no se cambian desde el archivo; para cambiarlos, edite la ciudad en la pantalla.

![Revisión](../recursos/img/ciudades/10-importar-revision.png)

---

## 3️⃣ Aplicar y resultado

Haga clic en **Aplicar N cambios**. Se aplican las filas válidas **todas juntas o ninguna**. Si los datos cambiaron desde la revisión, no se guarda nada y debe **Volver a validar**.

![Resultado](../recursos/img/ciudades/11-importar-resultado.png)

Para la siguiente parte, haga clic en **Importar otro archivo**.

---

## ❓ Preguntas frecuentes

**¿En qué orden debo importar?**
Primero los departamentos, luego las zonas y al final las ciudades, para que los códigos existan cuando se importan las ciudades.

**¿Qué pasa si una parte tiene errores?**
Esa parte no se guarda, pero las demás partes que ya aplicó quedan guardadas.
