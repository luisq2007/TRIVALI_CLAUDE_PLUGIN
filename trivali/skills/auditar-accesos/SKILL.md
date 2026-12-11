---
name: auditar-accesos
description: Audita los accesos de los usuarios administrativos y operativos de Trivali con el conector de Trivali. Úsala cuando pidan ver quién no usa la app hace N días, quién no tiene verificación en dos pasos (2FA), o una revisión de cuentas inactivas por comunidad, rol o empresa administradora.
---

# Auditar accesos

Herramientas del conector `trivali`: `listar_usuarios_administrativos`, `ver_usuario`, `buscar_comunidades` y `buscar_empresas_administradoras`. Escribe en español neutro con tú.

## Reúne el alcance

- **Días sin uso (N):** si no lo dijeron, propón 30 y confírmalo.
- **Filtro opcional:** comunidad (`buscar_comunidades`), rol (admin, gerente, vigilante, supervisor o conserje) o empresa administradora (`buscar_empresas_administradoras`).

## Consulta

1. Llama `listar_usuarios_administrativos` con los filtros. Recorre las páginas mientras `hay_mas` sea true.
2. **Sin uso en N días:** `ultimo_uso_app` vacío o anterior a hoy menos N días.
   - Es el **último uso de la app**, no el último inicio de sesión. Las conexiones de Claude no cuentan.
   - La hora puede ser solo del primer uso de ese día; compara por día.
   - Vacío significa que no hay registro de uso; dilo así ("sin registro"), no "nunca entró".
3. **Sin 2FA:** `twofa_activo` en false.

## Presenta

Una tabla por hallazgo, ordenada de mayor a menor inactividad:

| Nombre | Correo | Rol y comunidades | Empresa | Último uso de la app | 2FA |
|---|---|---|---|---|---|

- Fechas en la zona horaria de la comunidad, por ejemplo "12 nov 2026 (24 días)".
- Cierra con totales: revisados, sin uso en N días, sin 2FA, y los que cumplen ambas.

## Sugiere, no ejecutes

Propón acciones según el caso, sin ejecutarlas:

- Sin 2FA → pedirle que la active en la app (Seguridad de la cuenta).
- Sin uso y ya no trabaja ahí → `quitar_de_comunidad` o `desactivar_usuario`.
- Permisos de más para lo que hace → `actualizar_permisos`.

Solo si el usuario lo pide, sigue el flujo de la skill `crear-usuario-administrativo`: vista previa primero y `confirmar: true` únicamente tras su sí explícito, una persona a la vez. Nunca desactives en lote. No actúes sobre miembros de junta.
