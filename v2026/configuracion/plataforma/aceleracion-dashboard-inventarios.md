[Regresar a Configuración](../readme.md)

---

# ⚡ Aceleración de procesos

![Static Badge](https://img.shields.io/badge/Module-Configuracion-orange)
![Static Badge](https://img.shields.io/badge/Submodule-Plataforma-blue)
![Static Badge](https://img.shields.io/badge/Opcion-Aceleracion%20de%20procesos-green)
![Static Badge](https://img.shields.io/badge/Version-V2026-purple)

---

## 📋 Descripción

El **Dashboard de Inventarios** muestra sus cifras de dos formas:

- **Calculando todo al momento**: es la forma normal. Siempre es correcta, pero puede tardar más cuando la compañía tiene mucho movimiento o muchos meses de historia.
- **Acelerado**: el dashboard usa **meses ya calculados** y solo calcula al momento lo que pasó después del último mes calculado. Es más rápido y muestra las mismas cifras.

Esta pantalla le muestra, **empresa por empresa**, en qué forma está cada una, cuánto falta para poder acelerarla y si ya puede activarla. Desde aquí también puede activar, volver atrás, pausar y recalcular.

**Nada se activa solo.** El sistema le avisa cuando una empresa está lista, pero usted decide cuándo activar.

> 🔒 Esta pantalla es **exclusiva del SuperUsuario**. Los demás usuarios no la ven en el menú. Si intentan abrirla, vuelven al Inicio con el mensaje "No tiene acceso a esta opción".

> 📘 Para ver cómo se usa el dashboard, consulte el manual del [Dashboard de Inventarios](../../inventarios/dashboard.md).

---

## 🎯 Acceso

1. En el menú principal, haga clic en **Configuración**.
2. En **Administración de plataforma**, haga clic en **Aceleración de procesos**.

La pantalla tiene una pestaña por cada proceso que se puede acelerar. Hoy la única es **Inventarios**.

---

## 🖥️ Pantalla principal

![Listado de empresas](../recursos/img/aceleracion-procesos/01-listado.png)

Arriba hay un resumen de todas las empresas: cuántas tienen el dashboard acelerado, cuántas se están preparando, cuántas necesitan atención y cuántas están listas para activar.

Debajo hay una tabla con **una fila por empresa**:

| Columna | Qué muestra |
|---------|-------------|
| **Empresa** | Código y nombre de la empresa. |
| **Estado** | Cómo está el dashboard de esa empresa (ver *Cómo leer el estado*). |
| **Avance** | Cuántos meses ya están preparados, por ejemplo **8 de 12 meses**, y la hora aproximada en que terminará. |
| **Cifras al día hasta** | Hasta qué fecha están calculadas las cifras. Si todavía no hay meses preparados, dice **Se calcula al momento**. |
| **¿Listo para activar?** | Cuántos días seguidos van sin diferencias, de 14 necesarios, y si ya puede activarse. |

Use el campo **Buscar empresa** para encontrar una empresa por código o nombre. Haga clic en la flecha de una fila para ver su **detalle** y sus acciones.

### Detalle de una empresa

Al hacer clic en la flecha de una fila se abre el detalle. Ahí aparece una frase que explica el estado y las acciones de esa empresa, con su nombre completo.

![Detalle de una empresa](../recursos/img/aceleracion-procesos/03-detalle-empresa.png)

| Elemento | Para qué sirve |
|----------|----------------|
| **?** (junto al título) | Abre esta ayuda en un panel lateral, sin salir de la pantalla. |
| **Se actualiza solo** | La lista se refresca sola cuando una preparación termina o falla, o cuando alguien cambia una empresa. |
| **Actualizar** | Vuelve a cargar la lista en ese momento. |

> 🔄 Si otro administrador cambia una empresa mientras usted la mira, verá el aviso **Alguien más cambió esta empresa**. Pulse **Ver cómo quedó** para ver el estado actual antes de volver a intentarlo.

---

## 🚦 Cómo leer el estado

Cada empresa tiene uno de estos estados. Si una empresa cumple más de una condición, se muestra el que aparece primero en esta lista.

| Estado | Qué significa | ¿Hay que hacer algo? |
|--------|---------------|----------------------|
| **Necesita atención** | Hay un problema: la preparación falló, lleva más de 2 horas sin avanzar, o la comparación encontró diferencias. | Sí. Lea la explicación del detalle y pulse **Recalcular ahora**. Si hay diferencias, revíselas antes de activar. |
| **Preparando (8 de 12)** | Se están preparando los meses. Los números indican cuántos ya están listos y cuántos faltan. | No. Espere a que termine. |
| **Dashboard acelerado** | La empresa ya usa los meses preparados. | No. Puede volver a cálculo completo cuando quiera. |
| **Solo cálculo completo** | La empresa calcula todo al momento. **No es un error**: simplemente todavía no está activada. | Solo si quiere acelerarla. Vea *Cuándo una empresa está lista*. |

![Empresa preparando sus meses](../recursos/img/aceleracion-procesos/02-preparando.png)

![Empresa que necesita atención](../recursos/img/aceleracion-procesos/04-necesita-atencion.png)

Además, algunas empresas llevan una **marca** aparte del estado:

| Marca | Qué significa |
|-------|---------------|
| **Pausado** | Alguien detuvo la preparación de esa empresa. Lo ya preparado se conserva. |
| **Activado sin evidencia completa** | La empresa se activó con **Activar de todos modos**, sin tener los 14 días completos sin diferencias. La marca no desaparece sola (ver *Activar de todos modos*). |
| **Cálculo apagado por configuración** | La preparación está apagada en la configuración del entorno. Las acciones de pausa y recálculo no están disponibles hasta cambiarla. |

![Empresa activada sin evidencia completa](../recursos/img/aceleracion-procesos/05-activado-sin-evidencia.png)

---

## ✅ Cuándo una empresa está lista

Antes de acelerar el dashboard, el sistema comprueba durante **14 días seguidos** que las cifras rápidas coinciden con el cálculo completo.

- Mientras la empresa está en **Solo cálculo completo**, el sistema compara las dos formas de calcular en segundo plano, cada día.
- Cada día **sin diferencias** suma uno. La columna **¿Listo para activar?** muestra la cuenta, por ejemplo **9 de 14 días sin diferencias**.
- Si aparece **una diferencia**, la cuenta vuelve a cero y la empresa pasa a **Necesita atención** hasta que se revise.
- Cuando llega a **14 días**, la empresa queda **Listo para activar**. El sistema le avisa una sola vez por empresa.

> ℹ️ Las 14 casillas de la columna **¿Listo para activar?** se llenan una por cada día sin diferencias. El texto de al lado siempre dice la cuenta exacta.

---

## ▶️ Activar

Use **Activar** cuando la empresa esté **Listo para activar**.

1. Haga clic en **Activar** en la fila de la empresa (o en su detalle).
2. Lea el aviso y pulse **Activar**.

![Confirmar activar](../recursos/img/aceleracion-procesos/07-confirmar-activar.png)

El sistema vuelve a comprobar los 14 días en ese momento. Si la empresa ya no cumple (por ejemplo, apareció una diferencia), no se activa y le explica el motivo. **Una empresa nunca se activa sin evidencia**, salvo que use **Activar de todos modos**.

Después de activarla, la empresa pasa a **Dashboard acelerado** y los usuarios de Inventarios ven el dashboard más rápido, con las mismas cifras.

### Activar las listas

Si hay varias empresas listas, el botón **Activar las listas (n)**, en el resumen de arriba, las activa todas de una vez.

- Antes de activar, el sistema revisa **cada empresa** y le muestra cuáles se van a activar.
- Si alguna ya no cumple al confirmar, **se deja como está** y se le informa. Ninguna se activa sin evidencia.

![Confirmar activar las listas](../recursos/img/aceleracion-procesos/09-confirmar-activar-listas.png)

Si ninguna empresa está lista, el botón aparece deshabilitado con el texto *Ninguna empresa está lista para activar*.

---

## ⚠️ Activar de todos modos

Use esta acción **solo** si tiene una razón para activar antes de los 14 días, y conoce el riesgo. Por ejemplo, una empresa que necesita el dashboard rápido ya mismo.

El botón **Activar de todos modos** aparece solo en empresas que **todavía no están listas**. Para usarlo:

1. Escriba el **código de la empresa** tal como aparece en la pantalla. Si no coincide, el botón no se habilita.
2. Escriba el **motivo** (entre 10 y 500 caracteres). Queda registrado en el historial.
3. Pulse **Activar de todos modos**.

![Confirmar activar de todos modos](../recursos/img/aceleracion-procesos/08-confirmar-activar-de-todos-modos.png)

Lo que pasa después:

- La empresa queda con la marca **Activado sin evidencia completa**. La marca **no desaparece sola**: se quita cuando la empresa se activa con los 14 días completos, o cuando la vuelve a cálculo completo.
- Todos los SuperUsuarios reciben un aviso de que la empresa se activó sin evidencia completa.
- Si la comparación encuentra diferencias después, la empresa pasa a **Necesita atención**. **No vuelve sola** a cálculo completo: revise y decida.
- No existe una opción para activar **todas** las empresas de esta forma.

---

## ↩️ Volver a cálculo completo

Use **Volver a cálculo completo** cuando quiera que el dashboard de una empresa vuelva a calcular todo al momento.

1. Haga clic en **Volver a cálculo completo** en el detalle de la empresa.
2. Lea el aviso y pulse **Volver a cálculo completo**.

![Confirmar volver a cálculo completo](../recursos/img/aceleracion-procesos/13-confirmar-volver-a-calculo-completo.png)

- No se pierde nada: las cifras son las mismas y puede volver a activar después.
- Si la empresa tenía la marca **Activado sin evidencia completa**, la marca se quita.
- No pide comprobaciones: siempre está disponible.

### Volver todas a cálculo completo

El botón **Volver todas a cálculo completo**, en el resumen de arriba, hace lo mismo con **todas las empresas** en una sola acción. Para volver a acelerarlas, tendrá que activar cada empresa de nuevo, con su propia comprobación.

![Confirmar volver todas](../recursos/img/aceleracion-procesos/12-confirmar-volver-todas.png)

---

## ⏸️ Pausar y reanudar

- **Pausar el cálculo** detiene la preparación de los meses de esa empresa. Lo ya preparado se conserva. Mientras tanto, el dashboard sigue correcto, pero calcula las cifras nuevas al momento: más lento, pero igual de exacto.
- **Reanudar el cálculo** vuelve a preparar los meses.

![Confirmar pausar](../recursos/img/aceleracion-procesos/10-confirmar-pausar.png)

La marca **Pausado** aparece en la fila mientras esté detenida. El botón **Pausar el cálculo de todas** (o **Reanudar el cálculo de todas**), en el resumen, hace lo mismo en toda la instalación.

![Empresa pausada](../recursos/img/aceleracion-procesos/06-pausado.png)

---

## 🔁 Recalcular ahora

Use **Recalcular ahora** para volver a preparar los meses que faltan, por ejemplo cuando una preparación falló o se quedó sin avanzar. No pide confirmación; mientras lo hace, la pantalla muestra **Recalculando {empresa}…**.

- Está en el detalle de cada empresa. Es la acción principal cuando la preparación falló.
- No está disponible si el cálculo está pausado: reanúdelo primero.

---

## 📜 Historial

Pulse **Ver historial** arriba de la tabla para ver los cambios de todas las empresas (puede filtrar por una), o en el detalle de una empresa para ver solo los de ella. Se muestran de la más reciente a la más antigua, con los botones Anterior y Siguiente para pasar de página. Cada fila indica: cuándo, quién y qué hizo (activar, activar sin evidencia completa, volver a cálculo completo, pausar, reanudar o pedir recalcular). Cuando aplica, muestra también el motivo.

![Historial de la empresa](../recursos/img/aceleracion-procesos/11-historial.png)

El historial queda guardado aunque después cambie la empresa. Es la mejor forma de revisar quién activó una empresa sin evidencia completa y por qué.

---

## 🔔 Avisos

El sistema avisa en la **campana de notificaciones** a todos los SuperUsuarios cuando:

- Termina la preparación de las cifras de una empresa.
- Una preparación falla.
- Una empresa cumple los 14 días sin diferencias y queda lista para activar (un aviso por empresa).
- Alguien activa una empresa sin evidencia completa.

El aviso trae un enlace a esta pantalla.

---

## 🧭 Qué ven los demás usuarios

Los usuarios de Inventarios no ven esta pantalla. Sí ven una línea en la parte superior del **Dashboard de Inventarios**, junto a la hora de cálculo:

| Lo que ven | Cuándo |
|------------|--------|
| **Cifras al día hasta el 30 de nov; hoy se calcula al momento** | La empresa tiene el dashboard acelerado. Las cifras de los meses cerrados están al día; lo de hoy se calcula en ese momento. |
| **Cifras calculadas al momento · Preparando el modo rápido: 8 de 12** | La empresa se está preparando. Vea cuántos meses van listos de 12. |
| **Cifras calculadas al momento** | La empresa calcula todo al momento, o necesita atención. |

![Línea del dashboard para un usuario de Inventarios](../recursos/img/aceleracion-procesos/15-resumen-321-acelerado.png)

![Línea del dashboard mientras la empresa se prepara](../recursos/img/aceleracion-procesos/16-resumen-321-preparando.png)

Si es SuperUsuario, en esa misma línea aparece el enlace **Ver seguimiento**, que lo lleva a esta pantalla.

![Línea del dashboard para un SuperUsuario](../recursos/img/aceleracion-procesos/17-resumen-321-superusuario.png)

> ℹ️ Las cifras son correctas en cualquiera de las dos formas. Lo único que cambia es el tiempo de espera.

---

## ❓ Preguntas frecuentes

**¿Las cifras cambian si activo el dashboard acelerado?**
No. Son las mismas cifras, calculadas de otra forma. Por eso el sistema compara las dos formas durante 14 días antes de permitir activar.

**¿Por qué una empresa dice «Solo cálculo completo»?**
Es normal. Significa que la aceleración todavía no está activada en esa empresa. No es un error.

**¿Por qué la cuenta de días volvió a cero?**
Apareció una diferencia entre las dos formas de calcular. Revise la empresa en su detalle antes de activar. La cuenta empieza otra vez desde ese momento.

**¿Qué hago si dice «Necesita atención»?**
Lea la explicación del detalle. Si la preparación falló o se detuvo, pulse **Recalcular ahora**. Si hay diferencias, no active la empresa hasta revisarlas.

**¿Puedo deshacer una activación?**
Sí, con **Volver a cálculo completo**, en un clic y sin requisitos.

**Activé una empresa de todos modos y las cifras no cuadran. ¿Qué hago?**
Vuelva a cálculo completo mientras revisa. Así el dashboard vuelve a mostrar el cálculo completo, que es el correcto.

**¿Por qué el botón Activar aparece deshabilitado?**
La empresa todavía no tiene los 14 días sin diferencias, o la configuración del entorno no permite activar. El botón explica el motivo al pasar el cursor por encima.

**Veo el aviso «La aceleración está limitada en este entorno». ¿Qué significa?**
La configuración del entorno no permite activar el dashboard acelerado, ni siquiera de todos modos. Puede dejar las empresas en cálculo completo. Avise al equipo técnico si necesita cambiarlo.

![Aviso de límite de la configuración](../recursos/img/aceleracion-procesos/14-techo-de-configuracion.png)

**Veo el aviso «La aceleración todavía no está disponible». ¿Qué significa?**
Falta preparar el almacén de control de esta función en la base de datos. Mientras tanto el dashboard calcula todo al momento y funciona con normalidad. Avise al equipo técnico.

---

[Regresar a Configuración](../readme.md)
