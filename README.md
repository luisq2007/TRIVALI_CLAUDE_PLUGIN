# Plugin de Trivali para Claude

Conecta Claude con Trivali para consultar cómo va una comunidad (tareas, rondas, finanzas y reservas), auditar accesos y gestionar usuarios administrativos desde una conversación.

Incluye:

- **Conector `trivali`** (`https://api2.trivali.app/mcp`): las herramientas del servidor de Trivali.
- **Skills:**
  - `consultar-comunidad`: puerta de entrada; elige la comunidad, el período ("este mes", "esta semana") y la herramienta, y aplica la regla de datos personales.
  - `revisar-tareas`: tareas trabajadas, completadas, creadas y vencidas, y carga por responsable.
  - `revisar-finanzas`: cuánto adeudan los propietarios, morosidad y antigüedad de la deuda.
  - `revisar-reservas`: reservas por estado e ingreso cobrado, por amenidad.
  - `crear-usuario-administrativo`: crea, modifica o desactiva usuarios admin, gerente, vigilante, supervisor o conserje, con vista previa y confirmación antes de cada cambio.
  - `revisar-rondas`: cumplimiento de rondas por período, qué días no se hicieron qué rondas y qué pasó el último día.
  - `auditar-accesos`: quién no usa la app hace N días y quién no tiene verificación en dos pasos.

## Quién puede usarlo

Al conectar, Claude abre la página de inicio de sesión de Trivali. Siempre necesitas **verificación en dos pasos (2FA) activa**, que se pide en cada conexión. Si tu cuenta todavía tiene la **contraseña temporal** de la invitación, cámbiala primero en la app.

| Perfil | Qué puede hacer |
|---|---|
| **Superadmin** | Todo, en todas las comunidades: consultas de tareas, rondas, finanzas y reservas, y gestión de usuarios (crear, asignar, cambiar permisos, quitar, desactivar y empresas administradoras). |
| **Equipo Trivali (trivali_admin)** | En todas las comunidades, según sus secciones: `reportes_generales` para tareas, rondas y reservas; `permisos_usuarios` para ver usuarios y cambiar permisos. **Nunca ve finanzas de comunidades.** |
| **Administrador o gerente de comunidad** | **Solo lectura** y solo en las comunidades que administra, según sus permisos y los módulos encendidos en la app: tareas, rondas, reservas y, con permiso de finanzas, la cartera. Si la comunidad separa las tareas operativas y administrativas, ve solo las de su tipo. |

Si algo no está permitido, Claude responde con el motivo ("No tienes acceso a esa comunidad", "No tienes el permiso de … en esa comunidad" o "El módulo de … no está habilitado en esa comunidad").

La conexión dura hasta 90 días; después hay que volver a iniciar sesión.

## Instalación

### claude.ai y Claude Desktop

1. Comprime el contenido de este repo en un zip, sin `.git` (por ejemplo `zip -r ../trivali.zip . -x '.git/*' '*.DS_Store'`). `.claude-plugin/plugin.json` debe quedar en la raíz del zip.
2. En claude.ai ve a **Customize > Plugins > Upload plugin** y sube el zip.
3. Abre el plugin, entra a la pestaña **Connectors** y conecta **trivali**. Inicia sesión con tu correo y contraseña de Trivali y el código de 2FA, y aprueba el acceso.

### Claude Code

```
/plugin marketplace add <ruta>/TRIVALI_CLAUDE_PLUGIN
/plugin install trivali@trivali
```

Luego ejecuta `/mcp`, elige **trivali** y completa el inicio de sesión en el navegador.

### Actualizar a una versión nueva

Cada versión nueva sube `version` en `.claude-plugin/plugin.json`.

- **Claude Code:** vuelve a agregar el marketplace (`claude plugin marketplace add <ruta>/TRIVALI_CLAUDE_PLUGIN`) y actualiza el plugin desde `/plugin`. Si la versión no cambia, Claude Code sigue usando la copia en caché.
- **claude.ai y Claude Desktop:** arma el zip de nuevo y vuelve a subirlo en **Customize > Plugins**.

Las herramientas nuevas del conector aparecen solas, porque vienen del servidor. Las skills y el README llegan solo al actualizar el plugin.

## Qué puede hacer

- Buscar comunidades y empresas administradoras.
- Ver el catálogo de permisos y los grupos de permisos de cada rol.
- Listar usuarios administrativos y ver su ficha: roles y permisos por comunidad, empresa, 2FA y **último uso de la app** (no último inicio de sesión; las conexiones de Claude no cuentan).
- Crear usuarios administrativos. La contraseña inicial la genera el servidor y llega solo en el correo de bienvenida; Claude nunca la ve.
- Asignar a otras comunidades, cambiar permisos (con el antes → después), agregar o quitar de una empresa administradora, quitar de una comunidad y desactivar cuentas.
- **Tareas:** cuántas se trabajaron, completaron (a tiempo o tarde), crearon o vencieron; tiempos de cierre; carga por responsable; cambios de estado por transición y por mes.
- **Rondas:** cumplimiento por período, qué días no se hicieron qué rondas, rondas perdidas y el detalle del último día.
- **Finanzas:** cuánto adeudan los propietarios, propiedades morosas, % de morosidad y antigüedad de la deuda, con la fecha de corte. Es informativo: la contabilidad oficial vive en el sistema contable de la comunidad.
- **Reservas:** reservas confirmadas, canceladas, rechazadas y pendientes; ingreso total y cobrado; desglose por amenidad.
- **Períodos en lenguaje natural:** hoy, ayer, esta semana, la semana pasada, este mes, el mes pasado, los últimos 7 o 30 días, o fechas exactas. Se calculan en la zona horaria de la comunidad, y Claude siempre dice el rango que usó.

Toda escritura muestra primero una **vista previa** y solo se ejecuta cuando confirmas. Desactivar una cuenta no se puede revertir desde la app. El conector no actúa sobre miembros de junta directiva. Cada llamada queda registrada en la auditoría de Trivali.

## Ejemplos de preguntas

- "¿Cuántas tareas se han trabajado este mes en PH Quatrium?"
- "¿Qué días de esta semana no se hicieron qué rondas en la comunidad de Demópolis?"
- "¿Cuánto es lo adeudado por los propietarios?"
- "¿Cuánto se ha cobrado en reservas este mes?"
- "¿Cómo van las rondas de la semana pasada?"
- "¿Cuántas tareas se crearon en noviembre y cuántas se terminaron?"

## Datos personales

El conector **no entrega datos personales**: quién debe cuánto, quién entró y cuándo, datos de residentes o propietarios, cédulas, placas, teléfonos, correos ni saldos por unidad. Claude responde con el dato agregado y te da el enlace a la sección del dashboard donde está el detalle, por ejemplo `https://trivali.web.app/admin?section=reports`. El enlace no elige la comunidad ni la pestaña: Claude te dice cuál seleccionar y qué abrir (por ejemplo, Reportes → Morosos).

## Cómo desconectar

- Pídele a Claude que **cierre la conexión con Trivali** (herramienta `revocar_mi_conexion`).
- O en la app de Trivali: **Sesiones de la cuenta > Conexiones con Claude > Revocar** (disponible desde la versión de la app que incluye esa sección).

Después de revocar, Claude pierde el acceso de inmediato y hay que iniciar sesión otra vez para volver a usarlo.

## Privacidad y términos

- [Política de privacidad](https://trivali.app/privacy)
- [Términos de servicio](https://trivali.app/terms)
