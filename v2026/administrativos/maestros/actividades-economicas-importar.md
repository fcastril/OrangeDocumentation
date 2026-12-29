[Regresar a Actividades económicas](actividades-economicas.md)

---

# 📥 Importar actividades económicas desde Excel

![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-ActividadesEconomicas-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Crea actividades nuevas o **actualiza el nombre** de las existentes a partir de un archivo de Excel. Antes de guardar, el sistema le muestra qué va a crear, qué va a actualizar y qué filas tienen errores. **Nunca elimina actividades.**

> 🔐 Necesita el permiso **Exportar** sobre la opción Actividades económicas.

---

## 🎯 Acceso

En [Actividades económicas](actividades-economicas.md), haga clic en **Importar**.

Pasos: **Plantilla y carga → Revisión → Resultado**.

---

## 1️⃣ Plantilla y carga

1. Haga clic en **Descargar plantilla**. Se descarga `actividades-economicas-plantilla.xlsx` con **Código** y **Nombre**.
2. Llene **una fila por actividad**:
   - Si el **código ya existe**, se actualiza su **nombre**.
   - Si el **código no existe**, se **crea** la actividad.
3. Guarde el archivo y arrástrelo al recuadro, o haga clic en **Seleccionar archivo**.

| Regla | Detalle |
|-------|---------|
| Formato | Excel `.xlsx`. Solo se lee la **primera hoja**. |
| Tamaño | Hasta **1.000 filas** y **1 MB**. |
| Código | Solo números, hasta 5 dígitos. |
| Nombre | Hasta 200 caracteres, sin comas ni punto y coma. |

![Plantilla y carga](../recursos/img/actividades-economicas/09-importar-plantilla.png)

---

## 2️⃣ Revisión

| Estado | Significado | ¿Se guarda? |
|--------|-------------|:-----------:|
| **Nueva** | El código no existe. | ✅ Sí |
| **Se actualiza** | El código existe y cambia el nombre. | ✅ Sí |
| **Sin cambios** | El código existe y el nombre es igual. | No |
| **Con error** | La fila tiene un problema. Ver el motivo. | No |

![Revisión](../recursos/img/actividades-economicas/10-importar-revision.png)

---

## 3️⃣ Aplicar y resultado

Haga clic en **Aplicar N cambios**. Se aplican las filas válidas **todas juntas o ninguna**. Si los datos cambiaron desde la revisión, no se guarda nada y debe **Volver a validar**.

![Resultado](../recursos/img/actividades-economicas/11-importar-resultado.png)
