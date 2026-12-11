---
name: consultar-comunidad
description: Puerta de entrada para consultar datos de una comunidad de Trivali con el conector de Trivali. Úsala ante cualquier pregunta de administración sobre una comunidad (tareas, rondas, finanzas, morosidad, reservas, cobros, "cómo va la comunidad", "este mes", "esta semana", "ayer") para elegir la comunidad, el período y la herramienta correcta, y para saber qué hacer cuando piden datos personales.
---

# Consultar una comunidad

Escribe en español neutro con tú. Esta skill decide **qué comunidad**, **qué período** y **qué herramienta** usar. Para leer cada resultado, sigue la skill del tema: `revisar-tareas`, `revisar-rondas`, `revisar-finanzas` o `revisar-reservas`.

## 1. Identificar la comunidad

- Si no dijeron la comunidad, **pregúntala**. No la supongas.
- Busca su id con `buscar_comunidades` (`texto` = parte del nombre). Si hay varias coincidencias, muéstralas y pregunta cuál.
- Un administrador o gerente de comunidad solo ve las comunidades que administra. Si la que piden no aparece, dile que no la administra.

## 2. Elegir el período

Las herramientas de rango aceptan `periodo` **o** `desde`/`hasta` (AAAA-MM-DD), **nunca ambos**. El servidor resuelve el período en la zona horaria de la comunidad, y la semana va de lunes a domingo.

| Lo que dicen | `periodo` |
|---|---|
| "hoy" | `hoy` |
| "ayer" | `ayer` |
| "esta semana" | `esta_semana` |
| "la semana pasada" | `semana_pasada` |
| "este mes", "en lo que va del mes" | `este_mes` |
| "el mes pasado" | `mes_pasado` |
| "los últimos 7 días", "en la última semana" | `ultimos_7_dias` |
| "los últimos 30 días" | `ultimos_30_dias` |
| "en noviembre", "del 1 al 15" | `desde` / `hasta` |

La respuesta trae `periodo: { desde, hasta }` ya resuelto. **Di siempre el rango que usaste**, por ejemplo: "Del lunes 7 al domingo 13 de diciembre…".

## 3. Elegir la herramienta

| Pregunta | Herramienta |
|---|---|
| ¿Cuántas tareas se trabajaron o completaron?, ¿quién tiene más vencidas? | `tareas_desempeno` |
| ¿Cuántas tareas se crearon?, ¿cuántas cambiaron de estado? | `tareas_resumen` |
| ¿Cómo van las rondas?, % de cumplimiento | `rondas_resumen` |
| ¿Qué días no se hicieron qué rondas? | `rondas_perdidas` con `agrupar_por: "dia"` |
| ¿Qué pasó en las rondas de ayer u hoy? | `rondas_ultimo_dia` |
| ¿Cuánto adeudan los propietarios?, morosidad | `finanzas_cartera` |
| ¿Cuánto se cobró en reservas?, ¿cuántas reservas hubo? | `reservas_resumen` |

Si la pregunta abarca varios temas ("¿cómo va la comunidad este mes?"), llama a las herramientas que apliquen y arma un resumen corto por tema.

## 4. Datos personales: regla dura

El conector **no entrega datos personales**: quién debe cuánto, quién entró y cuándo, datos de residentes o propietarios, cédulas, placas, teléfonos, correos ni saldos por unidad.

Si te los piden:

1. Responde con el dato agregado que sí tienes (totales, conteos, tramos).
2. Ofrece el enlace del dashboard. Usa `ver_en_dashboard` si viene en el resultado; si no, arma `https://trivali.web.app/admin?section=<clave>`.
3. Explica qué hacer al abrirlo: el enlace **no elige comunidad ni pestaña**. Di qué comunidad seleccionar y qué pestaña abrir (por ejemplo: "Selecciona PH Quatrium y abre Reportes → Morosos").
4. **No intentes conseguir el dato por otro camino** (otras herramientas, deducciones o cruces).

Claves útiles: `finances` (finanzas, morosos), `reservations` (reservas), `residents` (residentes), `properties` (propiedades), `access_control` (control de acceso), `tasks` (tareas), `smart_rounds` (rondas), `reports` (reportes).

## 5. Mensajes de acceso

Si una herramienta responde algo de esto, díselo tal cual, en una línea, y no busques otra vía:

- "No tienes acceso a esa comunidad.": no la administra.
- "No tienes el permiso de … en esa comunidad.": le falta ese permiso en la app; lo otorga quien administra los permisos.
- "El módulo de … no está habilitado en esa comunidad.": el módulo está apagado.
- "No tienes permiso para usar esta herramienta.": su perfil no incluye esa herramienta. Por ejemplo, finanzas no está disponible para el equipo Trivali.

## 6. Presentación

- Fechas y horas en la zona horaria de la comunidad (`zona_horaria` del resultado). El servidor manda UTC (`Z`); convierte y usa 12 horas con a. m./p. m.
- Montos en la moneda de la comunidad (USD por defecto), con separador de miles y dos decimales.
- Empieza por la respuesta directa, luego el detalle y al final las aclaraciones (fuente, fecha de corte, qué no incluye).

## Ejemplos

**"¿Cuántas tareas se han trabajado este mes en Demópolis?"**
→ `buscar_comunidades { texto: "Demópolis" }` → `tareas_desempeno { comunidades_id, periodo: "este_mes" }`.
→ "Del 1 al 10 de diciembre se trabajaron 42 tareas en Demópolis: 30 terminadas (26 a tiempo, 4 tarde) y 12 en curso. Hay 5 vencidas."

**"¿Quién debe más en PH Quatrium?"**
→ `finanzas_cartera { comunidades_id: 2 }`.
→ "Los propietarios de PH Quatrium adeudan USD 18,450.00 en mora (23 propiedades morosas, 19 %). El detalle por unidad no está disponible aquí: ábrelo en https://trivali.web.app/admin?section=reports, selecciona PH Quatrium y entra a Reportes → Morosos."

**"¿Cómo van las rondas?"** (sin comunidad)
→ "¿De qué comunidad?" Luego `rondas_resumen { comunidades_id, periodo: "ultimos_7_dias" }` y di el rango.
