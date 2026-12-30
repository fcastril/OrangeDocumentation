[Regresar a Administrativos](../readme.md)

---

# 📅 Festivos

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoI-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Festivos-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261230-yellow)

---

## 📋 Descripción

Los **festivos** son los días no laborables de la compañía. Los usan la nómina y la programación de producción: un festivo no cuenta como día hábil.

La lista de festivos es **una sola** para toda la compañía. La misma lista se ve y se cambia desde **Producción › Configuración › Festivos**, así que un festivo creado en cualquiera de las dos pantallas aparece en la otra.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** los festivos de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> 💡 Cada pestaña del navegador trabaja con **una compañía**. El nombre de la compañía se ve en la barra superior.

> ℹ️ El festivo guarda solo la **fecha**. No tiene descripción: si necesita recordar el motivo, puede anotarlo en otro documento.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Festivos**.

---

## 🗓️ Calendario (vista inicial)

Al entrar verá el **año completo**: los festivos resaltados y los días de nómina liquidada bloqueados.

![Calendario de festivos](../recursos/img/festivos/14-calendario.png)

- **Marcar un festivo:** haga clic en el día. Se guarda al instante.
- **Quitar un festivo:** haga clic otra vez en el día resaltado.
- **Deshacer:** justo después de cambiar un día, el aviso trae el botón **Deshacer**.
- **Cambiar de año:** use las flechas junto al año.
- **Con teclado:** las flechas se mueven por día y semana; **Enter** o la barra espaciadora marcan o quitan.

Marcar requiere el permiso **Crear** y quitar, el permiso **Eliminar**. Sin ellos el calendario es de solo consulta.

Los días de un período de nómina **liquidado** se ven bloqueados, tengan o no festivo: no se pueden cambiar.

![Año con nómina liquidada](../recursos/img/festivos/15-calendario-liquidado.png)

---

## 🖥️ Vista Lista

Use **Calendario / Lista** para cambiar de vista. En la lista puede ver el día de la semana, editar, eliminar y exportar.

![Listado de festivos](../recursos/img/festivos/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral, sin salir de la pantalla. |
| **En vivo** | La pantalla está conectada: los cambios de otros usuarios aparecen solos. |
| **Nuevo festivo** | Crea un festivo. |
| **Buscar por fecha** | Filtra el listado mientras escribe. |
| **Importar** | Crea festivos desde un archivo de Excel. Ver [Importar festivos](festivos-importar.md). |
| **Exportar a Excel** | Descarga el listado con el filtro y el orden que tenga en pantalla. |
| **Lápiz** / **Papelera** | Editar o eliminar el festivo de esa fila. Están en la **primera columna**. |
| **Fecha** | Día del festivo. |
| **Día** | Día de la semana de esa fecha (lo calcula el sistema; no se escribe). |
| **Estado** | **Editable** o **Período liquidado** (ver más abajo). |
| **Última modificación** | Cuándo y quién cambió el festivo por última vez. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Festivos:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nuevo festivo**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

Si su perfil solo tiene **Consultar**, puede ver el calendario y la lista, pero no cambiar nada.

![Solo consulta](../recursos/img/festivos/03-solo-consulta.png)

---

## ➕ Crear un festivo

1. Haga clic en **Nuevo festivo**.
2. Elija la **Fecha** en el calendario y haga clic en **Guardar** (o presione **Enter**).

![Crear festivo](../recursos/img/festivos/04-crear.png)

| Campo | Obligatorio | Reglas |
|-------|:-----------:|--------|
| **Fecha** | ✅ | Día completo, sin hora. Solo puede haber **un** festivo por día. |

Al guardar verá un aviso de confirmación y el festivo aparece en el listado.

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Elige la fecha del festivo. | Seleccione un día en el calendario. |
| Ya existe un festivo el … | Esa fecha ya está en la lista. No se puede repetir el mismo día. |
| La fecha … está en un período de nómina ya liquidado: no se pueden crear, cambiar ni eliminar festivos de ese período. | Vea [Períodos liquidados](#-períodos-liquidados). |

---

## ✏️ Editar un festivo

1. Haga clic en el **lápiz** del festivo.
2. Cambie la fecha y haga clic en **Guardar**.

![Editar festivo](../recursos/img/festivos/05-editar.png)

Si otro usuario eliminó el festivo mientras lo editaba, la ventana se cierra, el festivo desaparece del listado y verá el aviso **"El festivo ya no existe; se quitó de la lista."**.

---

## 🔒 Períodos liquidados

Cuando una nómina ya está **liquidada**, sus fechas quedan cerradas. Para proteger esos cálculos:

- Un festivo cuya fecha cae en un período liquidado **no se puede crear, cambiar ni eliminar**. Esto aplica también a la fecha anterior de un festivo que se quiere mover.
- En el listado, esos festivos muestran la insignia **Período liquidado** (texto, no solo color). Sus botones **Editar** y **Eliminar** aparecen deshabilitados y, al pasar el cursor, indican el motivo.
- Encima de la lista aparece un aviso que explica la regla cuando hay festivos bloqueados.

![Festivos con período liquidado](../recursos/img/festivos/02-periodo-liquidado.png)

> ℹ️ Las nóminas extra (por ejemplo, una prima) **no bloquean** los festivos. Solo bloquea el período de la nómina ordinaria liquidada.

Si necesita cambiar un festivo de un período liquidado, consulte con quien administra la nómina.

---

## 🗑️ Eliminar un festivo

1. Haga clic en la **papelera** del festivo.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/festivos/08-confirmar-eliminar.png)

Al quitar un festivo, ese día vuelve a contar como día hábil. Desde la lista la acción no se puede deshacer; si se equivoca, vuelva a marcar el día en el calendario.

Un festivo de un período liquidado no se puede eliminar; en ese caso verá el aviso de período liquidado en la confirmación (ver la captura siguiente).

![Eliminar con período liquidado](../recursos/img/festivos/09-eliminar-periodo-liquidado.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `festivos_AAAA-MM-DD.xlsx` con **todos** los festivos del filtro actual, no solo los de la página visible.

---

## 📥 Importar

Con el permiso **Exportar**, el botón **Importar** lleva a la carga de un archivo de Excel. Vea [Importar festivos](festivos-importar.md).

---

## 🔄 Cambios de otros usuarios

La pantalla se actualiza sola cuando otro usuario crea, cambia, elimina o importa festivos:

- Si no está editando, verá el listado actualizado y un aviso breve.
- Si está editando el mismo festivo, verá **"Otro usuario modificó este festivo mientras lo editabas."** con la opción **Ver sus cambios**.
- Si el festivo que edita ya fue eliminado, verá **"Otro usuario eliminó este festivo; ya no se puede guardar."**.

---

## ❓ Preguntas frecuentes

**¿Puedo escribir una descripción o el motivo del festivo?**
No. El festivo solo guarda la fecha.

**¿Por qué no puedo cambiar un festivo que sí veo en la lista?**
Probablemente su período de nómina ya está liquidado (aparece la insignia **Período liquidado**). Vea [Períodos liquidados](#-períodos-liquidados).

**¿Los festivos de Producción son los mismos?**
Sí. Producción usa esta misma lista. Un cambio hecho aquí aparece en Producción › Configuración › Festivos, y al revés.

**¿Por qué el día de la semana no lo puedo cambiar?**
El **Día** lo calcula el sistema a partir de la fecha.
