[Regresar a Administrativos](../readme.md)

---

# 📅 Días no laborables

![Static Badge](https://img.shields.io/badge/Tipo-MaestroTipoI-red)
![Static Badge](https://img.shields.io/badge/Module-Administrativos-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Maestros-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Dias_no_laborables-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261230-yellow)

---

## 📋 Descripción

Los **días no laborables** son las fechas en que la compañía no trabaja, además de los domingos, que no hace falta registrar. Los usan la nómina y la programación de producción: un día no laborable no cuenta como día hábil.

La lista de días no laborables es **una sola** para toda la compañía. La misma lista se ve y se cambia desde **Producción › Configuración › Días no laborables**, así que un día no laborable creado en cualquiera de las dos pantallas aparece en la otra.

En esta pantalla puede **consultar, crear, editar, eliminar, exportar e importar** los días no laborables de la compañía con la que está trabajando.

> 📘 La búsqueda, el orden, la paginación y la exportación funcionan igual en todas las tablas: ver [Manejo general de la información](../../Generales/manejo-general-informacion.md).

> 💡 Cada pestaña del navegador trabaja con **una compañía**. El nombre de la compañía se ve en la barra superior.

> ℹ️ El día no laborable guarda solo la **fecha**. No tiene descripción: si necesita recordar el motivo, puede anotarlo en otro documento.

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Administrativos**.
2. En **Maestros**, haga clic en **Días no laborables**.

---

## 🗓️ Calendario (vista inicial)

Al entrar verá el **año completo**: los días no laborables resaltados y los días de nómina liquidada bloqueados.

![Calendario de días no laborables](../recursos/img/festivos/14-calendario.png)

- **Marcar un día no laborable:** haga clic en el día. Se guarda al instante.
- **Quitar un día no laborable:** haga clic otra vez en el día resaltado.
- **Deshacer:** justo después de cambiar un día, el aviso trae el botón **Deshacer**.
- **Cambiar de año:** use las flechas junto al año.
- **Con teclado:** las flechas se mueven por día y semana; **Enter** o la barra espaciadora marcan o quitan.

Marcar requiere el permiso **Crear** y quitar, el permiso **Eliminar**. Sin ellos el calendario es de solo consulta.

Los días de un período de nómina **liquidado** se ven bloqueados, tengan o no día no laborable: no se pueden cambiar.

![Año con nómina liquidada](../recursos/img/festivos/15-calendario-liquidado.png)

---

## 🖥️ Vista Lista

Use **Calendario / Lista** para cambiar de vista. En la lista puede ver el día de la semana, editar, eliminar y exportar.

![Listado de días no laborables](../recursos/img/festivos/01-listado.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral, sin salir de la pantalla. |
| **En vivo** | La pantalla está conectada: los cambios de otros usuarios aparecen solos. |
| **Nuevo día no laborable** | Crea un día no laborable. |
| **Buscar por fecha** | Filtra el listado mientras escribe. |
| **Importar** | Crea días no laborables desde un archivo de Excel. Ver [Importar días no laborables](festivos-importar.md). |
| **Exportar a Excel** | Descarga el listado con el filtro y el orden que tenga en pantalla. |
| **Lápiz** / **Papelera** | Editar o eliminar el día no laborable de esa fila. Están en la **primera columna**. |
| **Fecha** | Día del día no laborable. |
| **Día** | Día de la semana de esa fecha (lo calcula el sistema; no se escribe). |
| **Estado** | **Editable** o **Período liquidado** (ver más abajo). |
| **Última modificación** | Cuándo y quién cambió el día no laborable por última vez. |

**¿No ve algún botón?** Cada acción depende de los permisos de su perfil sobre la opción Días no laborables:

| Permiso | Qué habilita |
|---------|--------------|
| Consultar | Ver la pantalla. |
| Crear | **Nuevo día no laborable**. |
| Actualizar | **Lápiz** (editar). |
| Eliminar | **Papelera** (eliminar). |
| Exportar | **Exportar a Excel** e **Importar**. |

Si su perfil solo tiene **Consultar**, puede ver el calendario y la lista, pero no cambiar nada.

![Solo consulta](../recursos/img/festivos/03-solo-consulta.png)

---

## ➕ Crear un día no laborable

1. Haga clic en **Nuevo día no laborable**.
2. Elija la **Fecha** en el calendario y haga clic en **Guardar** (o presione **Enter**).

![Crear día no laborable](../recursos/img/festivos/04-crear.png)

| Campo | Obligatorio | Reglas |
|-------|:-----------:|--------|
| **Fecha** | ✅ | Día completo, sin hora. Solo puede haber **un** día no laborable por día. |

Al guardar verá un aviso de confirmación y el día no laborable aparece en el listado.

### ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Elige la fecha del día no laborable. | Seleccione un día en el calendario. |
| Ya existe un día no laborable el … | Esa fecha ya está en la lista. No se puede repetir el mismo día. |
| La fecha … está en un período de nómina ya liquidado: no se pueden crear, cambiar ni eliminar días no laborables de ese período. | Vea [Períodos liquidados](#-períodos-liquidados). |

---

## ✏️ Editar un día no laborable

1. Haga clic en el **lápiz** del día no laborable.
2. Cambie la fecha y haga clic en **Guardar**.

![Editar día no laborable](../recursos/img/festivos/05-editar.png)

Si otro usuario eliminó el día no laborable mientras lo editaba, la ventana se cierra, el día no laborable desaparece del listado y verá el aviso **"El día no laborable ya no existe; se quitó de la lista."**.

---

## 🔒 Períodos liquidados

Cuando una nómina ya está **liquidada**, sus fechas quedan cerradas. Para proteger esos cálculos:

- Un día no laborable cuya fecha cae en un período liquidado **no se puede crear, cambiar ni eliminar**. Esto aplica también a la fecha anterior de un día no laborable que se quiere mover.
- En el listado, esos días no laborables muestran la insignia **Período liquidado** (texto, no solo color). Sus botones **Editar** y **Eliminar** aparecen deshabilitados y, al pasar el cursor, indican el motivo.
- Encima de la lista aparece un aviso que explica la regla cuando hay días no laborables bloqueados.

![Días no laborables con período liquidado](../recursos/img/festivos/02-periodo-liquidado.png)

> ℹ️ Las nóminas extra (por ejemplo, una prima) **no bloquean** los días no laborables. Solo bloquea el período de la nómina ordinaria liquidada.

Si necesita cambiar un día no laborable de un período liquidado, consulte con quien administra la nómina.

---

## 🗑️ Eliminar un día no laborable

1. Haga clic en la **papelera** del día no laborable.
2. Confirme con **Eliminar**.

![Confirmar eliminación](../recursos/img/festivos/08-confirmar-eliminar.png)

Al quitar un día no laborable, ese día vuelve a contar como día hábil. Desde la lista la acción no se puede deshacer; si se equivoca, vuelva a marcar el día en el calendario.

Un día no laborable de un período liquidado no se puede eliminar; en ese caso verá el aviso de período liquidado en la confirmación (ver la captura siguiente).

![Eliminar con período liquidado](../recursos/img/festivos/09-eliminar-periodo-liquidado.png)

---

## 📤 Exportar a Excel

Haga clic en **Exportar a Excel**. Se descarga `festivos_AAAA-MM-DD.xlsx` con **todos** los días no laborables del filtro actual, no solo los de la página visible.

---

## 📥 Importar

Con el permiso **Exportar**, el botón **Importar** lleva a la carga de un archivo de Excel. Vea [Importar días no laborables](festivos-importar.md).

---

## 🔄 Cambios de otros usuarios

La pantalla se actualiza sola cuando otro usuario crea, cambia, elimina o importa días no laborables:

- Si no está editando, verá el listado actualizado y un aviso breve.
- Si está editando el mismo día no laborable, verá **"Otro usuario modificó este día no laborable mientras lo editabas."** con la opción **Ver sus cambios**.
- Si el día no laborable que edita ya fue eliminado, verá **"Otro usuario eliminó este día no laborable; ya no se puede guardar."**.

---

## ❓ Preguntas frecuentes

**¿Puedo escribir una descripción o el motivo del día no laborable?**
No. El día no laborable solo guarda la fecha.

**¿Por qué no puedo cambiar un día no laborable que sí veo en la lista?**
Probablemente su período de nómina ya está liquidado (aparece la insignia **Período liquidado**). Vea [Períodos liquidados](#-períodos-liquidados).

**¿Los días no laborables de Producción son los mismos?**
Sí. Producción usa esta misma lista. Un cambio hecho aquí aparece en Producción › Configuración › Días no laborables, y al revés.

**¿Por qué el día de la semana no lo puedo cambiar?**
El **Día** lo calcula el sistema a partir de la fecha.
