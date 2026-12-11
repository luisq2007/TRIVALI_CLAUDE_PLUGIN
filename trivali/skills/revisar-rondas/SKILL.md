---
name: revisar-rondas
description: Revisa el cumplimiento de las rondas de vigilancia de una comunidad de Trivali con el conector de Trivali. Úsala cuando pregunten cómo van las rondas, qué rondas se perdieron, el porcentaje de cumplimiento de una semana o un rango, o qué pasó en las rondas de ayer u hoy.
---

# Revisar rondas de una comunidad

Herramientas de solo lectura del conector `trivali`: `buscar_comunidades`, `rondas_resumen`, `rondas_ultimo_dia` y `rondas_perdidas`. Escribe en español neutro con tú.

## Cómo empezar

1. Si no dijeron la comunidad, pregúntala y busca su id con `buscar_comunidades`. Un administrador o gerente de comunidad solo ve sus comunidades; si una herramienta responde "No tienes acceso a esa comunidad", "No tienes el permiso de rondas" o "El módulo de rondas no está habilitado", díselo tal cual y no intentes otro camino.
2. Elige la herramienta:
   - "¿Cómo van las rondas?", "cumplimiento de la semana" → `rondas_resumen` (`desde`/`hasta` en AAAA-MM-DD; por defecto los últimos 7 días, máximo 92).
   - "¿Qué pasó ayer / hoy?" → `rondas_ultimo_dia`: trae `ultimo_dia_completo` (ayer en la comunidad) y `hoy_hasta_ahora`.
   - "¿Cuáles se perdieron?", "¿cuáles llegaron tarde?" → `rondas_perdidas` (filtro `estados`; paginada, pide más páginas solo si hace falta).
3. Si `modulo_rondas_activo` es false, avísalo antes de interpretar los números.

## Cómo leer el porcentaje

**Cumplimiento = (cumplidas a tiempo + cumplidas tarde) / esperadas.**

- **Esperadas** son las rondas programadas del rango; las canceladas no cuentan.
- Las **pendientes** (todavía no vence su plazo) cuentan como esperadas en `cumplimiento_pct`, pero no son fallas. Si el rango incluye hoy, usa `cumplimiento_evaluado_pct` (excluye las que aún no vencen) y aclara cuántas siguen pendientes.
- Una ronda tarde **sí cuenta** como cumplida, pero dilo aparte: un 95 % con muchas tardías no es lo mismo que un 95 % puntual.
- Muestra siempre el número junto al porcentaje: "88 % (44 de 50)".

## Qué significa cada estado

| Estado | Significa |
|---|---|
| A tiempo (`cumplida_a_tiempo`) | Se completó dentro de la ventana programada. |
| Tarde (`cumplida_tarde`) | Se completó, pero fuera de la ventana. |
| Omitida (`omitida`) | Venció el plazo y nadie la inició. |
| Incompleta (`incompleta`) | Se inició y se abandonó sin terminar; faltaron estaciones. Es lo que el resumen llama "iniciadas sin terminar". |
| Pendiente (`pendiente`) | Aún está dentro de su plazo. |
| Cancelada (`cancelada`) | Se canceló; no cuenta como esperada. |

**Estaciones omitidas** son puntos que el guardia saltó dentro de rondas que sí hizo; pueden existir aunque el cumplimiento sea alto.

## Qué destacar del último día

En este orden, y breve:

1. Cumplimiento del día y cuántas rondas quedan pendientes hoy.
2. Rondas omitidas o incompletas, con la hora programada.
3. Rondas tarde con un retraso notable.
4. Estaciones omitidas, sobre todo si se repite la misma.
5. Incidentes o problemas reportados durante las rondas.
6. Rondas mucho más cortas de lo normal, si la duración lo muestra.

Si todo salió bien, dilo en una línea.

## Reglas

- **Horas en la zona horaria de la comunidad** (`comunidad.zona_horaria` del resultado). El servidor manda UTC (`Z`); conviértelas y usa formato de 12 horas con a. m./p. m.
- **Sin rankings por guardia.** No ordenes ni compares guardias, ni digas quién cumple más o menos. Puedes nombrar al guardia de una ronda concreta si el dato viene en el detalle.
- Son datos de solo lectura: no prometas cambiar horarios ni rondas desde aquí; eso se hace en la app.
- Si la comunidad no tiene rondas programadas en el rango, dilo y no inventes un porcentaje.
