[Regresar a Áreas](areas.md)

---

# 📥 Importar áreas desde Excel

![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Areas-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Crea áreas nuevas o **actualiza el nombre** de las existentes a partir de un archivo de Excel. Antes de guardar, el sistema le muestra qué va a crear, qué va a actualizar y qué filas tienen errores. **Nunca elimina áreas.**

> 🔐 Necesita el permiso **Exportar** sobre la opción Áreas.

---

## 🎯 Acceso

En [Áreas](areas.md), haga clic en **Importar**.

La importación tiene tres pasos: **Plantilla y carga → Revisión → Resultado**.

---

## 1️⃣ Plantilla y carga

1. Haga clic en **Descargar plantilla**. Se descarga `areas-plantilla.xlsx` con las columnas **Código** y **Nombre**.
2. Llene **una fila por área**:
   - Si el **código ya existe**, se actualiza su **nombre**.
   - Si el **código no existe**, se **crea** el área.
3. Guarde el archivo y arrástrelo al recuadro, o haga clic en **Seleccionar archivo**.

| Regla | Detalle |
|-------|---------|
| Formato | Excel `.xlsx`. Solo se lee la **primera hoja**. |
| Encabezado | La primera fila debe tener **Código** y **Nombre**. El orden de las columnas no importa. |
| Tamaño | Hasta **1.000 filas** y **1 MB**. |
| Código | Solo números, hasta 5 dígitos. |
| Nombre | Hasta 40 caracteres, sin comas ni punto y coma. |

![Plantilla y carga](../recursos/img/areas/09-importar-plantilla.png)

---

## 2️⃣ Revisión

| Estado | Significado | ¿Se guarda? |
|--------|-------------|:-----------:|
| **Nueva** | El código no existe. | ✅ Sí |
| **Se actualiza** | El código existe y cambia el nombre. | ✅ Sí |
| **Sin cambios** | El código existe y el nombre es igual. | No |
| **Con error** | La fila tiene un problema. Ver el motivo. | No |

![Revisión](../recursos/img/areas/10-importar-revision.png)

Si un código se repite dentro del mismo archivo, la fila aparece con error («Está repetido en el archivo», con los números de fila). Si la fila de un área existente trae otros datos distintos, el sistema avisa **"Solo cambia el nombre"**: en esta pantalla solo se cambia el nombre.

---

## 3️⃣ Aplicar y resultado

Haga clic en **Aplicar N cambios**. Se aplican las filas válidas **todas juntas o ninguna**. Si los datos cambiaron desde la revisión, verá **"vuelve a validar"** y no se guarda nada.

![Resultado](../recursos/img/areas/11-importar-resultado.png)

---

## ❓ Preguntas frecuentes

**¿La importación borra áreas que no estén en el archivo?**
No. Nunca elimina.

**¿Puedo cambiar el código de un área desde el archivo?**
No. El código es la clave: para cambiarlo, edite el área en la pantalla.
