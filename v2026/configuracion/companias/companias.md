[Regresar a Configuración](../readme.md)

---

# 🏢 Compañías

---

## 📋 Descripción

La pantalla **Compañías** muestra las compañías de Orange 2026 y permite abrir la ficha de cada una para ver y mantener sus datos.

Este manual explica la sección **Operación** de la ficha, donde se indica si la compañía lleva contabilidad. Esa decisión afecta a los recibos, egresos, compras, ventas y demás documentos de la compañía: vea [Empresas sin contabilidad](../../tesoreria/movimientos/recibos-egresos.md#-empresas-sin-contabilidad).

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Configuración**.
2. Haga clic en **Compañías**. En la lista, abra la ficha de la compañía.

---

## 🔐 Permisos

| Perfil | Qué puede hacer con «¿La empresa lleva contabilidad?» |
|--------|--------------------------------------------------------|
| **SuperUsuario** | Ver el valor y cambiarlo. El cambio pide un motivo y el código de la compañía. |
| **Administrador de la compañía** | Ver el valor en solo lectura. No puede cambiarlo. |

---

## 🔀 ¿La empresa lleva contabilidad?

Esta opción indica si los documentos de la compañía generan **asientos contables** en Orange 2026.

- **Sí**: los documentos nuevos generan asientos contables. Es el valor por defecto de una compañía nueva.
- **No**: los documentos se guardan igual, pero **no generan asientos contables**. Sus pagos, facturas y saldos siguen en los informes de Tesorería y de cartera.

### Quién puede cambiarla

Solo el **SuperUsuario** puede cambiar esta opción. El administrador de la compañía la ve deshabilitada, con el texto: *Solo el SuperUsuario puede cambiar este valor. Si necesita modificarlo, comuníquese con soporte de Orange.*

### Cómo cambiarla

1. Abra la ficha de la compañía y vaya a la sección **Operación**.
2. Cambie **¿La empresa lleva contabilidad?**.
3. Se abre un diálogo de confirmación. Lea el aviso:
   - Para **dejar de llevar contabilidad** (de Sí a No), el diálogo dice cuántos asientos tiene la compañía. Esos asientos se conservan y se pueden consultar; no se borran. Si la compañía no tiene asientos, lo indica.
   - Para **empezar a llevar contabilidad** (de No a Sí), el diálogo indica que los documentos nuevos generarán asientos y que los documentos anteriores **no se contabilizan solos**. Para contabilizarlos use [Reconstruir contabilidad](../../contabilidad/reconstruir.md) (opción 299).
4. Escriba el **motivo del cambio**. Es obligatorio.
5. Escriba el **código de la compañía** para confirmar.
6. Haga clic en **Confirmar y guardar**. Este botón se habilita solo cuando hay motivo y el código es el correcto.

Si el cambio se guarda, verá un aviso de confirmación. Si no se puede guardar, el diálogo muestra el motivo.

> ℹ️ El cambio se aplica al **siguiente documento** que se guarde en la compañía.

### Qué pasa con los asientos existentes

- Cambiar la opción **no borra** los asientos que ya existen.
- Cambiar la opción **no genera** asientos para los documentos anteriores.
- Al apagarla, los documentos anteriores conservan sus asientos. Los documentos nuevos no generan asientos.
- Al encenderla, los documentos anteriores siguen sin asientos hasta que los contabilice con [Reconstruir contabilidad](../../contabilidad/reconstruir.md) (opción 299). Esa opción tiene su propia comprobación previa y confirmación.

### Advertencia de configuración

Si la opción no coincide con los permisos contables de la compañía (por ejemplo, la compañía no lleva contabilidad, pero los permisos de Contabilidad siguen activos), la ficha muestra una advertencia. La advertencia solo informa: no cambia ningún valor, y tampoco hay un botón que lo corrija.

### Registro de cambios

Cada cambio queda en la bitácora de la compañía, con el valor anterior y el nuevo, el motivo, el usuario y la fecha y hora (UTC).

---

## ❓ Preguntas frecuentes

**¿Puedo cambiar esta opción como administrador de la compañía?**
No. Solo el SuperUsuario puede cambiarla. Si necesita un cambio, comuníquese con soporte de Orange.

**¿Al apagarla se borran los asientos contables?**
No. Los asientos existentes se conservan y se pueden consultar.

**¿Al encenderla se crean los asientos de los documentos anteriores?**
No. Para contabilizarlos use [Reconstruir contabilidad](../../contabilidad/reconstruir.md) (opción 299).

**¿Por qué mis recibos no generan asientos?**
Porque la compañía no lleva contabilidad. Vea [Empresas sin contabilidad](../../tesoreria/movimientos/recibos-egresos.md#-empresas-sin-contabilidad).
