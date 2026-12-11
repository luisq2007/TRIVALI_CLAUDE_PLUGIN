---
name: revisar-reservas
description: Revisa las reservas de amenidades de una comunidad de Trivali con el conector de Trivali. Úsala cuando pregunten cuánto se cobró en reservas, cuántas reservas hubo, cuántas se cancelaron o rechazaron, cuántas están pendientes o qué amenidad se usa más en un período.
---

# Revisar reservas de una comunidad

Herramienta de solo lectura del conector `trivali`: `reservas_resumen`. Escribe en español neutro con tú. Para la comunidad y el período, sigue `consultar-comunidad`.

## Cómo leer el resumen

- **Confirmadas, canceladas, rechazadas y pendientes**: reservas del período, por estado.
- **`ingreso_total`**: lo que suman las reservas con costo del período.
- **`ingreso_cobrado`**: la parte de esas reservas que está **marcada como pagada en Trivali**. Si es menor que el total, la diferencia son reservas sin pago marcado.
- **Por amenidad**: reservas e ingreso de cada amenidad. Úsalo para "¿qué se usa más?".
- Las finanzas de Trivali son informativas: "cobrado" significa marcado como pagado en Trivali, no conciliado en la contabilidad de la comunidad.

Acepta `periodo` (`este_mes`, `mes_pasado`, `esta_semana`…) o `desde`/`hasta`, nunca ambos. Di siempre el rango que devuelve `periodo`.

## Datos personales

No hay detalle por residente ni por unidad (quién reservó o quién no ha pagado). Si lo piden, ofrece https://trivali.web.app/admin?section=reservations (o el `ver_en_dashboard` del resultado) y di qué comunidad seleccionar.

## Ejemplos

**"¿Cuánto se ha colectado en reservas este mes?"**
→ `reservas_resumen { comunidades_id, periodo: "este_mes" }`.
→ "Del 1 al 10 de diciembre se cobraron USD 640.00 en reservas, de USD 820.00 en reservas con costo; quedan USD 180.00 sin pago marcado. El salón social aportó USD 450.00."

**"¿Cuántas reservas se cancelaron el mes pasado?"**
→ `reservas_resumen { comunidades_id, periodo: "mes_pasado" }`.
→ "En noviembre hubo 64 reservas: 52 confirmadas, 8 canceladas, 3 rechazadas y 1 pendiente."

**"¿Quién no ha pagado su reserva?"**
→ Da el monto sin pago marcado y ofrece el enlace a Reservas para ver el detalle.

## Reglas

- Montos en la moneda de la comunidad (USD por defecto), con dos decimales.
- Solo lectura: no prometas aprobar, cancelar ni marcar pagos desde aquí.
- Nunca digas que se paga desde la app.
