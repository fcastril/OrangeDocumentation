[Regresar a Departamentos](departamentos.md)

---

# 📥 Importar departamentos desde Excel

![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Departamentos-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Crea departamentos nuevos o **actualiza el nombre** de los existentes a partir de un archivo de Excel. Antes de guardar, el sistema le muestra qué va a crear, qué va a actualizar y qué filas tienen errores. **Nunca elimina departamentos.**

> 🔐 Necesita el permiso **Exportar** sobre la opción Departamentos.

---

## 🎯 Acceso

En [Departamentos](departamentos.md), haga clic en **Importar**.

Pasos: **Plantilla y carga → Revisión → Resultado**.

---

## 1️⃣ Plantilla y carga

1. Haga clic en **Descargar plantilla**. Se descarga `departamentos-plantilla.xlsx` con **Código**, **Nombre**, **Región** y **Código país**.
2. Llene **una fila por departamento**:
   - Si el **código ya existe**, se actualiza solo su **nombre**.
   - Si el **código no existe**, se **crea** el departamento con todos sus datos.
3. Guarde el archivo y arrástrelo al recuadro, o haga clic en **Seleccionar archivo**.

| Regla | Detalle |
|-------|---------|
| Formato | Excel `.xlsx`. Solo se lee la **primera hoja**. |
| Tamaño | Hasta **1.000 filas** y **1 MB**. |
| Código y Código país | Solo números. |
| Nombre | Hasta 100 caracteres, sin comas ni punto y coma. |
| Región | Hasta 50 caracteres, sin comas ni punto y coma. |

![Plantilla y carga](../recursos/img/departamentos/09-importar-plantilla.png)

---

## 2️⃣ Revisión

| Estado | Significado | ¿Se guarda? |
|--------|-------------|:-----------:|
| **Nueva** | El código no existe. | ✅ Sí |
| **Se actualiza** | El código existe y cambia el nombre. | ✅ Sí |
| **Sin cambios** | El código existe y el nombre es igual. | No |
| **Con error** | La fila tiene un problema. Ver el motivo. | No |

Si en una fila de un departamento existente la **Región** o el **Código país** son distintos, la revisión lo advierte: **"Solo cambia el nombre"**. Esos datos no se cambian desde el archivo; para cambiarlos, edite el departamento en la pantalla.

![Revisión](../recursos/img/departamentos/10-importar-revision.png)

---

## 3️⃣ Aplicar y resultado

Haga clic en **Aplicar N cambios**. Se aplican las filas válidas **todas juntas o ninguna**. Si los datos cambiaron desde la revisión, no se guarda nada y debe **Volver a validar**.

![Resultado](../recursos/img/departamentos/11-importar-resultado.png)
