---
name: revisar-rondas
description: Revisa el cumplimiento de las rondas de vigilancia de una comunidad de Trivali con el conector de Trivali. Úsala cuando pregunten cómo van las rondas, qué rondas se perdieron, el porcentaje de cumplimiento de una semana o un rango, o qué pasó en las rondas de ayer u hoy, o qué días de la semana o del mes no se hicieron qué rondas.
---

# Revisar rondas de una comunidad

Herramientas de solo lectura del conector `trivali`: `buscar_comunidades`, `rondas_resumen`, `rondas_ultimo_dia` y `rondas_perdidas`. Escribe en español neutro con tú.

## Cómo empezar

1. Si no dijeron la comunidad, pregúntala y busca su id con `buscar_comunidades`. Un administrador o gerente de comunidad solo ve sus comunidades; si una herramienta responde "No tienes acceso a esa comunidad", "No tienes el permiso de rondas" o "El módulo de rondas no está habilitado", díselo tal cual y no intentes otro camino.
2. Elige la herramienta:
   - "¿Cómo van las rondas?", "cumplimiento de la semana" → `rondas_resumen` (por defecto los últimos 7 días, máximo 92).
   - "¿Qué pasó ayer / hoy?" → `rondas_ultimo_dia`: trae `ultimo_dia_completo` (ayer en la comunidad) y `hoy_hasta_ahora`.
   - "¿Cuáles se perdieron?", "¿cuáles llegaron tarde?" → `rondas_perdidas` (filtro `estados`; paginada, pide más páginas solo si hace falta).
   - "¿Qué días no se hicieron qué rondas?" → `rondas_perdidas` con `agrupar_por: "dia"` y `estados: ["omitida", "incompleta"]`. Devuelve `por_dia: [{ fecha, rondas: [{ ronda_nombre, hora_programada_local, estado }] }]`.
3. Período: `rondas_resumen` y `rondas_perdidas` aceptan `periodo` (`hoy`, `ayer`, `esta_semana`, `semana_pasada`, `este_mes`, `mes_pasado`, `ultimos_7_dias`, `ultimos_30_dias`) **o** `desde`/`hasta` en AAAA-MM-DD, nunca ambos. Se resuelve en la zona horaria de la comunidad y la semana va de lunes a domingo. Di siempre el rango que devuelve `periodo`.
4. Si `modulo_rondas_activo` es false, avísalo antes de interpretar los números.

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

## Qué días no se hicieron qué rondas

Con `agrupar_por: "dia"`, presenta un día por línea, solo los días con fallas, y cada ronda con su hora en la zona de la comunidad y su estado:

> Del lunes 7 al domingo 13 de diciembre en Demópolis:
> - **Martes 8:** Perímetro (10:00 p. m., omitida).
> - **Jueves 10:** Perímetro (2:00 a. m., incompleta) y Torre B (6:00 a. m., omitida).
>
> Los demás días se hicieron todas las rondas programadas.

Si en el período aún quedan días por venir (por ejemplo, "esta semana" un miércoles), aclara hasta qué día hay datos.

## Ejemplos

**"¿Qué días esta semana no han realizado qué rondas en la comunidad de Demópolis?"**
→ `buscar_comunidades { texto: "Demópolis" }` → `rondas_perdidas { comunidades_id, periodo: "esta_semana", agrupar_por: "dia", estados: ["omitida", "incompleta"] }`.
→ Lista por día como arriba y cierra con el total de rondas no realizadas.

**"¿Cómo van las rondas este mes?"**
→ `rondas_resumen { comunidades_id, periodo: "este_mes" }` → "Del 1 al 10 de diciembre: 91 % de cumplimiento (182 de 200), 12 tarde, 10 omitidas y 6 incompletas."

**"¿Qué pasó ayer en las rondas?"**
→ `rondas_ultimo_dia { comunidades_id }` y sigue "Qué destacar del último día".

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
