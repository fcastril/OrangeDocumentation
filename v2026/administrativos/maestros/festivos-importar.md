[Regresar a Días no laborables](festivos.md)

---

# 📥 Importar días no laborables desde Excel

![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Dias_no_laborables-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Crea días no laborables nuevos a partir de un archivo de Excel. Antes de guardar, el sistema le muestra qué va a crear, qué fechas ya están registradas y qué filas tienen errores. **Nunca elimina días no laborables.**

La clave de cada fila es la **fecha**. Si la fecha ya existe, la fila aparece como **Sin cambios**: como el día no laborable solo tiene fecha, no hay nada que actualizar.

> 🔐 Necesita el permiso **Exportar** sobre la opción Días no laborables (es el mismo permiso de Exportar a Excel).

---

## 🎯 Acceso

En [Días no laborables](festivos.md), haga clic en **Importar** (junto a **Exportar a Excel**).

La importación tiene tres pasos: **Plantilla y carga → Revisión → Resultado**.

---

## 1️⃣ Plantilla y carga

![Plantilla y carga](../recursos/img/festivos/10-importar-plantilla.png)

1. Haga clic en **Descargar plantilla**. Se descarga `festivos-plantilla.xlsx` con la columna **Fecha**.
2. Llene **una fila por día no laborable** con la fecha.
3. Guarde el archivo y arrástrelo al recuadro, o haga clic en **Seleccionar archivo**.

| Regla | Detalle |
|-------|---------|
| Formato | Excel `.xlsx`. Solo se lee la **primera hoja**. |
| Encabezado | La primera fila debe tener **Fecha** (con o sin tilde, en mayúsculas o minúsculas). |
| Tamaño | Hasta **1.000 filas** y **1 MB**. Si tiene más, divida el archivo. |
| Filas vacías | Se ignoran; en **Revisión** se indica cuántas se omitieron. |
| Fecha | Día completo, sin hora. |

Si el archivo no sirve (no es Excel, le faltan columnas, está vacío o es muy grande), verá el motivo y no se envía nada.

---

## 2️⃣ Revisión

El sistema valida cada fila **sin guardar nada** y muestra un resumen con cuatro cifras:

![Revisión](../recursos/img/festivos/11-importar-revision.png)

| Estado | Significado | ¿Se guarda? |
|--------|-------------|:-----------:|
| **Nueva** | La fecha no existe y se puede crear. | ✅ Sí |
| **Sin cambios** | La fecha ya está registrada. | No (no hace falta) |
| **Con error** | La fila no se puede usar. Ver el motivo en la fila. | No |

Puede filtrar las filas por estado. Los errores más comunes:

| Mensaje | Qué hacer |
|---------|-----------|
| Falta la fecha. | Complete la celda. |
| La fecha no es válida. | Escriba una fecha real (por ejemplo, 2027-05-01). |
| Está repetido en el archivo (filas …). | Deje solo una de esas filas. |
| El período de nómina de esa fecha ya está liquidado. | Esa fecha no se puede crear. Vea [Períodos liquidados](festivos.md#-períodos-liquidados). |

Si corrige el archivo, haga clic en **Cambiar archivo** y repita la revisión.

---

## 3️⃣ Aplicar y resultado

Haga clic en **Aplicar N cambios**. Se guardan **todas** las filas nuevas válidas, o **ninguna**: si algo falla al guardar, no queda nada a medias.

![Resultado](../recursos/img/festivos/12-importar-resultado.png)

Al terminar verá **Importación terminada** con el número de nuevas, sin cambios y con error. Desde ahí puede **Ver el listado** o **Importar otro archivo**.

### Si los datos cambiaron antes de aplicar

Si otro usuario cambió los días no laborables, o un período de nómina se liquidó después de la revisión, la importación **no se aplica**. Verá el aviso **"Los datos cambiaron desde la revisión … No se guardó nada: vuelve a validar."**.

![Conflicto](../recursos/img/festivos/13-importar-conflicto.png)

Haga clic en **Volver a validar** para revisar el archivo con los datos actuales.

---

## ❓ Preguntas frecuentes

**¿Puedo importar días no laborables para varios años?**
Sí, mientras el archivo no pase de 1.000 filas. Para más, divídalo.

**¿La importación borra días no laborables que no estén en el archivo?**
No. Solo agrega fechas nuevas.

**¿Y si una fecha ya existe con otro horario?**
Un día no laborable es un día completo; la fecha ya registrada aparece como **Sin cambios**.
