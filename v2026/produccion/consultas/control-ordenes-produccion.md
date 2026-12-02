[Regresar a Producción](../readme.md)

---

# Control de Órdenes de Producción

![Pantalla de Control de Órdenes de Producción con el rango de fechas y el mensaje inicial](../recursos/img/control/01-inicial.png)

---

## Descripción

Este informe muestra **las Órdenes de Producción lanzadas en un rango de fechas**, con una fila por cada variante de cada orden: qué se produce, cuánto, con qué fechas de entrega y con qué observaciones.

Le sirve para responder preguntas como:

- ¿Qué órdenes se lanzaron esta semana o este mes?
- ¿Cuánto se programó producir de cada variante?
- ¿Qué órdenes están canceladas, inactivas o congeladas?

Este informe filtra por **fecha de la orden**. No usa fecha de corte.

---

## Acceso

1. En el menú principal, haga clic en **Producción**.
2. En **Consultas/Reportes**, haga clic en **Control Órdenes de Producción**.

---

## Permisos

| Permiso | Qué permite |
|---------|-------------|
| **Consultar** | Ver el informe y consultarlo. Sin este permiso la pantalla le indica que su perfil no puede verla, y no se hace ninguna consulta. |
| **Exportar** | Botón **Exportar a Excel**. |
| **Imprimir** | Botón **Exportar a PDF**. |

Si falta un permiso, el botón de exportación no aparece.

---

## Pantalla principal

### Qué ve cada perfil

- **Con permiso para consultar:** ve los filtros, el botón **Consultar** y, después de consultar, la tabla con sus totales.
- **Sin permiso para consultar:** la pantalla indica que su perfil no tiene permiso. No se hace ninguna consulta.

### Filtros

Cambiar un filtro **no consulta**. Después de elegirlos, haga clic en **Consultar**.

| Filtro | Qué hace |
|--------|----------|
| **Fecha Inicial** | Primer día del rango. Obligatorio. |
| **Fecha Final** | Último día del rango. Obligatorio. No puede ser anterior a la fecha inicial. |
| **Mostrar** | **Todas** (la opción inicial), **Activas**, **Canceladas** o **Inactivas**. |

Al abrir la pantalla, el rango ya viene con fechas: la **Fecha Final** es hoy. El rango admite **como máximo 366 días**.

### Mensajes de rango

| Mensaje | Qué hacer |
|---------|-----------|
| «La fecha inicial no puede ser posterior a la final.» | Corrija las fechas para que la inicial sea igual o anterior a la final. |
| «El rango no puede superar 366 días. Acórtalo o consulta por partes.» | Reduzca el rango o consulte por partes (por ejemplo, por trimestre). |

### Cómo leer la tabla

Cada fila es **una variante de una orden**. Una misma orden aparece tantas veces como variantes tenga.

| Columna | Qué significa |
|---------|---------------|
| **ID OP** | Código de la orden, con su consecutivo. |
| **Doc. Referencia** | Documento de referencia que escribió al crear la orden. |
| **Fecha y Hora OP** | Fecha y hora en que se creó la orden. |
| **Fecha de Entrega** | Fecha de entrega comprometida. |
| **Cancelada**, **Activa**, **Congelada** | Estado de la orden. |
| **Observaciones** | Observaciones de la orden. |
| **MvtAtributo** | Variante de la referencia, con sus atributos. |
| **Cantidad Producción** | Cantidad que se va a producir de esa variante. |
| **Cantidad Lote** | Cantidad por lote de esa variante. |

La tabla termina con el **Total producción**, que suma las cantidades de todas las filas del filtro.

Si la consulta no encuentra órdenes, verá «Sin resultados» y «No hay filas con estos filtros. Prueba con otra fecha de corte o quita filtros.». Amplíe el rango o cambie **Mostrar** a **Todas**.

![Tabla de control con filas por variante y el total de producción](../recursos/img/control/02-tabla.png)

---

## Exportar

Los botones de exportación usan **los mismos filtros** de la consulta. Están apagados hasta que haga una consulta.

| Botón | Permiso | Resultado |
|-------|---------|-----------|
| **Exportar a Excel** | Exportar | Archivo de Excel con las filas del rango. |
| **Exportar a PDF** | Imprimir | Documento PDF con el mismo contenido. |

Si el informe es muy grande, la exportación se hace en **segundo plano** y aparece la tarjeta **Calculando…**. Puede seguir trabajando o cerrar la pantalla: le avisaremos en la campana de notificaciones cuando el archivo esté listo. El archivo se conserva **7 días** y solo usted puede descargarlo.

![Tarjeta Calculando durante una exportación pesada](../recursos/img/control/03-calculando.png)

---

## Pantalla completa

Pulse **Pantalla completa** para ver el informe en toda la pantalla. Atajo: tecla **F**. Para volver a la vista normal, tecla **Esc**.

---

## Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---------|-----------|
| «No se pudo consultar el informe» | Sus filtros se conservan. Inténtelo de nuevo. |
| «El rango no puede superar 366 días.» | Consulte por partes. |
| «Tu perfil no tiene permiso para exportar este informe.» | Pida a su administrador que revise sus permisos. |
| «No hay conexión con el servidor. Revisa tu red e inténtalo de nuevo.» | Revise su conexión y vuelva a intentar. |

---

## Preguntas frecuentes

### ¿Por qué no veo un botón (Excel o PDF)?

Su perfil no tiene el permiso de exportar o imprimir. Pida a su administrador que lo revise.

### ¿Por qué una orden aparece varias veces?

Porque el informe muestra **una fila por cada variante** de la orden. Es normal: el **Total producción** suma todas las filas.

### ¿Por qué no aparece una orden que sé que existe?

Revise la **fecha de la orden**: el informe filtra por esa fecha, no por la de entrega ni por la de corte. Revise también el filtro **Mostrar**: si está en **Activas**, no verá las canceladas ni las inactivas.

### ¿Puedo ver el avance de estas órdenes?

Sí, en el informe de [Estado de las Órdenes de Producción](estados-orden-produccion.md), que muestra el avance con semáforo. Para el saldo por tipo de movimiento, use el [Resumen de estados](resumen-estados-orden-produccion.md).

---

[Regresar a Producción](../readme.md)
