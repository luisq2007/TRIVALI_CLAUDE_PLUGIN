---
name: revisar-finanzas
description: Revisa la cartera y la morosidad de una comunidad de Trivali con el conector de Trivali. Úsala cuando pregunten cuánto adeudan los propietarios, cuánta morosidad hay, cuántas propiedades están morosas, la antigüedad de la deuda o la fecha de corte de los saldos.
---

# Revisar finanzas de una comunidad

Herramienta de solo lectura del conector `trivali`: `finanzas_cartera`. Escribe en español neutro con tú. Para la comunidad, sigue `consultar-comunidad`.

## Quién puede verla

Solo el **superadmin** y los **administradores o gerentes con permiso de finanzas** en esa comunidad. El equipo Trivali (trivali_admin) no tiene acceso a finanzas de comunidades. Si la herramienta responde que no hay permiso, díselo tal cual.

## Cómo leer la cartera

- **`total_en_mora`**: lo que los propietarios deben **vencido** (al menos 1 día). Es la misma cifra de la pestaña Morosos de Reportes y es la respuesta a "¿cuánto adeudan?": dila como "adeudan USD X en mora". **Positivo = el propietario debe**; los saldos a favor no restan deuda de otros.
- **`por_vencer`**: lo que esas mismas propiedades deben y todavía no vence. Menciónalo aparte si es mayor que 0. No existe un total de saldos de todas las propiedades: no lo inventes.
- **`sin_antiguedad_determinada`** (si aparece): deuda a la que no se le pudo calcular la antigüedad.
- **Propiedades morosas** y **% de morosidad**: unidades con deuda vencida (al menos 1 día) sobre el total de unidades.
- **Tramos de antigüedad**: 1–30, 31–60, 61–90, 91–120 y más de 120 días.
- **Fecha de corte**: los saldos son una foto a esa fecha, no a hoy. Dila siempre.
- **`finance_mode`**:
  - `comunicacion`: los saldos vienen de la última carga del ledger externo (Peachtree). La antigüedad es **estimada** (se aplica cada abono a la deuda más vieja). Dilo.
  - `interno`: los saldos salen del motor de finanzas de Trivali.
- Las finanzas de Trivali son **informativas**: la contabilidad oficial vive en el sistema contable de la comunidad. No presentes estos números como un estado contable auditado.

## Datos personales

El conector **no entrega el detalle por unidad ni por propietario** (quién debe cuánto). Si lo piden, da el agregado y ofrece el enlace:

- El enlace es el que trae el campo `ver_en_dashboard` del resultado; no lo armes por tu cuenta.
- Indica: selecciona la comunidad y abre la pestaña **Morosos** de **Reportes** (aparece con el permiso de finanzas). El enlace no elige comunidad ni pestaña.

No intentes deducirlo por otro camino.

## Ejemplos

**"¿Cuánto es lo adeudado por los propietarios?"**
→ `finanzas_cartera { comunidades_id }`.
→ "Al corte del 30 de noviembre, los propietarios de PH Quatrium adeudan USD 18,450.00 en mora (vencido): 23 propiedades morosas de 120 (19 %). Por antigüedad: USD 7,200.00 a 1–30 días, USD 4,100.00 a 31–60, USD 2,950.00 a 61–90, USD 1,700.00 a 91–120 y USD 2,500.00 a más de 120. Los saldos vienen de la carga de Peachtree; la antigüedad es estimada."

**"¿Quiénes son los morosos?"**
→ Da el total y la cantidad de propiedades, y luego: "El listado por unidad no está disponible aquí. Ábrelo con el enlace del dashboard (el de `ver_en_dashboard`), selecciona la comunidad y entra a Reportes → Morosos."

**"¿La deuda está al día?"**
→ Mira la fecha de corte: si es vieja, dilo ("los saldos son del 30 de septiembre; conviene cargar el ledger más reciente").

## Reglas

- Montos en la moneda de la comunidad (USD por defecto), con dos decimales.
- Solo lectura: no prometas registrar pagos, ajustar saldos ni notificar desde aquí.
- Nunca digas que los residentes pagan desde la app: en Trivali, los residentes reportan sus pagos y reciben recibos.
