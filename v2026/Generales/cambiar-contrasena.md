[Regresar al Inicio](../README.md)

---

# 🔑 Cambiar contraseña

![Static Badge](https://img.shields.io/badge/Tipo-General-lightgrey)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

![Static Badge](https://img.shields.io/badge/Actualizacion-20261229-yellow)

---

## 📋 Descripción

Desde esta pantalla usted define una **contraseña nueva** para su usuario. Hay tres situaciones:

| Situación | Qué pasa |
|-----------|----------|
| **Cambio voluntario** | Usted decide cambiarla desde el menú de su usuario, cuando quiera. |
| **Cambio obligatorio** | Al ingresar, el sistema le pide una contraseña nueva antes de dejarlo trabajar. Pasa cuando la contraseña actual no cumple la política de seguridad o cuando el administrador le asignó una contraseña temporal. |
| **Cambio periódico** | La contraseña vence cada **90 días**. Cuando llega ese plazo, al ingresar verá la pantalla de cambio obligatorio. |

> 💡 La contraseña es la **misma** en el sistema anterior (orange.net). Si cambia la contraseña en OrangeERP, también es la que usará en el sistema anterior.

---

## 🚪 Acceso

En la barra superior, haga clic en **su nombre de usuario** y elija **Cambiar contraseña**.

![Pantalla de cambio de contraseña](recursos/img/cambiar-contrasena/01-pantalla.png)

---

## 🖥️ Pantalla principal

La pantalla tiene tres campos y una lista de requisitos:

| Elemento | Qué es |
|----------|--------|
| **Contraseña actual** | La contraseña con la que ingresa hoy. |
| **Contraseña nueva** | La contraseña que quiere usar desde ahora. |
| **Confirma la contraseña nueva** | Repítala para evitar errores de escritura. |
| **Requisitos de la contraseña nueva** | Una lista que se marca en vivo mientras escribe. Un ✔ indica que el requisito se cumple. |
| **Cambiar contraseña** | Guarda el cambio. |

- Puede **mostrar u ocultar** lo que escribe.
- Puede **pegar** la contraseña desde otro lugar.
- En el cambio voluntario aparece el botón **Volver** para salir sin cambiar nada.
- En el cambio obligatorio **no puede salir de la pantalla** hasta cambiar la contraseña. La única salida es **Cerrar sesión**.

---

## 📏 Requisitos de la contraseña nueva

![Requisitos que se marcan mientras escribe](recursos/img/cambiar-contrasena/02-requisitos.png)

| Requisito |
|-----------|
| Al menos **10 caracteres** (máximo 128). |
| Incluye al menos **una letra**. |
| Incluye al menos **un número o un símbolo**. |
| Es **distinta de su usuario** y no contiene su nombre de usuario. |
| Es **distinta de la contraseña actual**. |
| No es una contraseña **muy común** (por ejemplo, `12345678` o `password`). |
| No usa **secuencias o repeticiones** (por ejemplo, `123456` o `aaaaaa`). |
| **No es una de sus últimas 5 contraseñas**. |
| La **confirmación** coincide con la contraseña nueva. |

> 💡 Una frase larga y fácil de recordar cumple bien: por ejemplo, combinar tres palabras y un número.

---

## ✏️ Cambiar la contraseña (paso a paso)

1. Haga clic en su **nombre de usuario** y elija **Cambiar contraseña**. Si el cambio es obligatorio, la pantalla aparece sola.
2. Escriba su **contraseña actual**.
3. Escriba la **contraseña nueva**. Cada requisito pasa a ✔ cuando se cumple.
4. Repítala en **Confirma la contraseña nueva**.
5. Haga clic en **Cambiar contraseña**.

Si todo está bien, verá **"Contraseña actualizada"** con el mensaje *Listo, ya puedes continuar*. En el cambio obligatorio pasará directamente a la pantalla de inicio. En el cambio voluntario siga trabajando como antes.

![Cambio exitoso](recursos/img/cambiar-contrasena/04-cambio-exitoso.png)

> ⚠️ Al cambiar la contraseña **se cierran sus otras sesiones**: si la tenía abierta en otro equipo o navegador, tendrá que ingresar de nuevo allí con la contraseña nueva.

---

## 🔒 Cambio obligatorio

Verá esta pantalla al ingresar cuando:

- Su contraseña actual **no cumple** la política de seguridad.
- Su **contraseña venció** (cada 90 días).
- El administrador le asignó una **contraseña temporal**.

En ese caso el encabezado dice *Cambia tu contraseña* y la pantalla explica por qué debe cambiarla. Mientras no la cambie, no puede usar OrangeERP.

![Contraseña que no cumple la política](recursos/img/cambiar-contrasena/03-no-cumple-politica.png)

---

## ⚠️ ¿Qué puede salir mal?

| Mensaje | Qué hacer |
|---------|-----------|
| Este campo es obligatorio. | Complete el campo que falta. |
| La confirmación no coincide con la contraseña nueva. | Escriba la misma contraseña nueva en los dos campos. |
| No pudimos cambiar la contraseña. Verifica los datos e inténtalo de nuevo. | Revise que la **contraseña actual** esté bien escrita (mayúsculas, bloqueo de mayúsculas). |
| La contraseña nueva no cumple la política de seguridad. Revisa los requisitos. | Lea el o los **motivos** que aparecen debajo y ajuste la contraseña. |
| Ya la usaste antes / Es una contraseña muy común / No puede contener tu usuario… | Elija una contraseña diferente que cumpla el motivo indicado. |
| Demasiados intentos fallidos: el acceso está bloqueado temporalmente. | Espere unos minutos e inténtelo de nuevo. Si persiste, consulte al administrador. |
| El servicio no está disponible en este momento. | Inténtelo más tarde. Si continúa, contacte a soporte. |

---

## ❓ Preguntas frecuentes

**¿Puedo cambiar la contraseña antes de los 90 días?**
Sí. El plazo es el máximo; puede cambiarla cuando quiera desde el menú de su usuario.

**¿Cuándo empieza a contar el plazo de 90 días?**
Se cuenta desde el último cambio de contraseña hecho en OrangeERP. Si nunca la ha cambiado en OrangeERP, el plazo empieza en su ingreso.

**Olvidé mi contraseña. ¿Qué hago?**
Por ahora OrangeERP no envía la contraseña por correo. Pida a su administrador que le asigne una contraseña temporal; al ingresar con ella, el sistema le pedirá cambiarla.

**¿Qué pasa con la contraseña que usaba en el sistema anterior?**
Es la misma. Al cambiarla en OrangeERP, la nueva también sirve en el sistema anterior.

**¿Puedo volver a usar una contraseña anterior?**
No. Las últimas 5 contraseñas no se pueden repetir.

---

## ❓ Ayuda

Dentro de la aplicación, el botón **?** junto al título de la pantalla abre este manual en un panel lateral. Ver [Manejo general de la información](manejo-general-informacion.md#-ayuda-en-cada-pantalla).

Para más información sobre el ingreso y el cierre de sesión por inactividad, ver [Ingresar a OrangeERP](ingreso.md).
