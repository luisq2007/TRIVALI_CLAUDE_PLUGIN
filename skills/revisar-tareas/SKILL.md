---
name: revisar-tareas
description: Revisa las tareas de una comunidad de Trivali con el conector de Trivali. Úsala cuando pregunten cuántas tareas se trabajaron, completaron, crearon o vencieron en un período, cuántas cambiaron de estado, cómo va el equipo con las tareas o la carga por responsable.
---

# Revisar tareas de una comunidad

Herramientas de solo lectura del conector `trivali`: `tareas_desempeno` y `tareas_resumen`. Escribe en español neutro con tú. Para la comunidad y el período, sigue `consultar-comunidad`.

## Qué herramienta usar

| Pregunta | Herramienta |
|---|---|
| ¿Cuántas tareas se trabajaron o completaron?, ¿cuántas vencidas?, ¿cuánto tardan?, carga por responsable | `tareas_desempeno` (por defecto, este mes) |
| ¿Cuántas se crearon?, ¿cuántas cambiaron de estado?, ¿de qué estado a cuál?, por mes | `tareas_resumen` (sin período = todo el historial) |

Ambas aceptan `periodo` (`este_mes`, `esta_semana`, `mes_pasado`…) o `desde`/`hasta`, nunca ambos. Di siempre el rango que devuelve `periodo`.

## Cómo leer los números

- **Creadas**: tareas nuevas del período. Incluyen las que generan las tareas recurrentes; si `de_recurrencia` es alto, dilo.
- **Trabajadas**: tareas que **cambiaron de estado** en el período, aunque se hayan creado antes.
- **Completadas**: las que pasaron a **terminada**. Distingue a tiempo y tarde.
- **Cambios de estado**: eventos, no tareas. Una tarea puede cambiar varias veces; usa `tareas_distintas` para hablar de tareas.
- **Vencidas**: fecha límite pasada y todavía abiertas.
- `por_status` en `tareas_resumen` es el estado **actual** de las tareas creadas, no el que tenían al cierre del período.
- Si la comunidad separa las tareas operativas y administrativas, un administrador ve solo las de su tipo. Los totales pueden no coincidir con los de otra persona; acláralo si lo preguntan.

## Qué destacar

1. La respuesta directa (trabajadas, completadas o creadas, según la pregunta).
2. Vencidas y las más atrasadas.
3. Por responsable: quién tiene más carga o más vencidas. Es un dato de gestión del equipo, preséntalo con tono neutro.
4. Origen: cuántas vinieron de formularios, PQRSF o recurrencias, si aporta.

## Ejemplos

**"¿Cuántas tareas se han trabajado este mes?"**
→ `tareas_desempeno { comunidades_id, periodo: "este_mes" }`.
→ "Del 1 al 10 de diciembre se trabajaron 42 tareas: 30 terminadas (26 a tiempo, 4 tarde) y 12 siguen en curso. Hay 5 vencidas, 3 de ellas asignadas a Mantenimiento."

**"¿Cuántas tareas se crearon en noviembre y cuántas cambiaron de estado?"**
→ `tareas_resumen { comunidades_id, desde: "2026-11-01", hasta: "2026-11-30" }`.
→ "En noviembre se crearon 58 tareas (20 de recurrencias). Hubo 97 cambios de estado sobre 51 tareas distintas; 40 pasaron a terminada y 3 a cancelada."

**"¿Quién tiene más tareas vencidas?"**
→ `tareas_desempeno { comunidades_id }` y lee el desglose por responsable. Si el detalle no alcanza, ofrece el tablero: https://trivali.web.app/admin?section=tasks (selecciona la comunidad).

## Reglas

- Solo lectura: no prometas crear, asignar ni cerrar tareas desde aquí; eso se hace en la app.
- No inventes porcentajes si no hay tareas en el período: dilo.
