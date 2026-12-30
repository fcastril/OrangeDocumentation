[Regresar al Inicio](../README.md)

---

# Producción (V2026)

Manuales del módulo de Producción: órdenes de producción, movimientos de producción entre operaciones, consultas e informes, y los maestros y la configuración que usan.

## Cómo está organizado el menú

El menú de **Producción** tiene tres grupos, en este orden:

| Grupo | Opciones |
|-------|----------|
| **Maestros** | Referencias (se abre en Inventarios), Tipos de Operación, Operaciones, Configuración de producción, Capacidad de terceros y planta |
| **Movimientos** | Órdenes de Producción, Movimientos de Producción |
| **Consultas/Reportes** | Trazabilidad, Control Órdenes de Producción, Estado Órdenes de Producción, Resumen de estados, Gantt |

Solo aparecen las opciones para las que su perfil tiene el permiso **Consultar**. Un grupo sin opciones visibles no se muestra. Al entrar al módulo se abre el [Inicio](dashboard.md).

## Inicio

- [Inicio de Producción (Dashboard)](dashboard.md): cómo va la planta ahora, en cinco bandas por pregunta (qué requiere atención, cómo vamos, dónde está el trabajo, quién tiene espacio, y cómo evoluciona). Incluye el mapa de ocupación de las próximas 8 semanas (**¿Quién puede recibir más trabajo?**), la ocupación mensual, la vista mensual ampliada y el **modo monitor** para una pantalla de planta.

## Movimientos

- [Órdenes de Producción](movimientos/ordenes-produccion.md): crear, editar, congelar y descongelar, agregar observaciones, iniciar la producción y eliminar órdenes. Incluye la fecha de entrega sugerida y la [Planeación de la orden](movimientos/planeacion-orden.md): revisar la planta y los materiales antes de lanzarla.
- [Movimientos de Producción](movimientos/traslados-produccion.md): registrar lo que pasa de una operación a otra, con la capacidad del taller destino, la fecha de entrega sugerida y la entrega real de la operación de origen. Incluye editar, anular, imprimir y consultar los saldos disponibles.

## Consultas/Reportes

- [Trazabilidad de la orden](consultas/trazabilidad-orden-produccion.md): la ficha completa de una orden, con sus pestañas: orden, movimientos, operaciones, observaciones, explosión de materiales e historial de estados. En Operaciones, la insignia de ocupación de cada responsable.
- [Control de Órdenes de Producción](consultas/control-ordenes-produccion.md): las órdenes lanzadas en un rango de fechas, con una fila por variante.
- [Estado de las Órdenes de Producción](consultas/estados-orden-produccion.md): cuánto falta por producir en cada orden, con semáforo de avance, tiempo pendiente, exportación y, al agrupar por responsable, cuánto tiene ocupado cada uno de su capacidad.
- [Resumen de estados](consultas/resumen-estados-orden-produccion.md): el saldo de las órdenes de un tipo de movimiento a una fecha de corte, por orden y operación, o por responsable.
- [Gantt de producción](consultas/gantt.md): qué tiene asignado cada responsable en cada operación, con fechas de inicio y de entrega, semáforo de entrega, línea de tiempo y la columna «¿Puede recibir más?» para elegir al taller que tiene espacio.

## Maestros

- [Tipos de Operación](maestros/tipos-operacion.md): la clasificación de las operaciones (por ejemplo, corte, confección o acabados).
- [Capacidad de terceros y planta](capacidad-terceros.md): cuánto puede producir cada taller externo y cada área de la planta, cuánto tiene ocupado, sus alertas y los avisos de la campana para las alertas críticas. Incluye la importación desde Excel ([Importar capacidad](capacidad-terceros-importar.md)).
- [Operaciones](maestros/operaciones.md): las operaciones de las rutas de producción, con su tipo, su ícono, su color y la marca de última operación.

## Configuración

- [Configuración de producción](configuracion/configuracion-produccion.md): capacidades de la compañía, unidad de tiempo por defecto, minutos productivos por día, días hábiles, días no laborables y la configuración de cada operación.

---

[Regresar al Inicio](../README.md)
