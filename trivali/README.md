# Plugin de Trivali para Claude

Conecta Claude con Trivali para gestionar usuarios administrativos, auditar accesos y revisar el cumplimiento de rondas desde una conversación.

Incluye:

- **Conector `trivali`** (`https://api2.trivali.app/mcp`): las herramientas del servidor de Trivali.
- **Skills:**
  - `crear-usuario-administrativo`: crea, modifica o desactiva usuarios admin, gerente, vigilante, supervisor o conserje, con vista previa y confirmación antes de cada cambio.
  - `revisar-rondas`: cumplimiento de rondas por rango, rondas perdidas y qué pasó el último día.
  - `auditar-accesos`: quién no usa la app hace N días y quién no tiene verificación en dos pasos.

## Quién puede usarlo

Al conectar, Claude abre la página de inicio de sesión de Trivali. Necesitas:

- Una cuenta de Trivali con perfil **superadmin** o **trivali_admin**. El trivali_admin solo ve lo que permiten sus secciones (`permisos_usuarios` para usuarios y permisos, `reportes_generales` para rondas y tareas). Crear, asignar a comunidades, quitar, desactivar y empresas administradoras son solo del superadmin.
- O ser **administrador o gerente de una comunidad**. En ese caso el acceso es **solo de lectura**: buscar tus comunidades, revisar rondas y el resumen de tareas, únicamente de las comunidades que administras y según los permisos que tienes ahí (rondas y tareas). Si una comunidad tiene separadas las tareas operativas y administrativas, ves solo las de tu tipo.
- **Verificación en dos pasos (2FA) activa.** Se pide en cada conexión. Si no la tienes, actívala primero en la app.

La conexión dura hasta 90 días; después hay que volver a iniciar sesión.

## Instalación

### claude.ai y Claude Desktop

1. Comprime el contenido de esta carpeta (`trivali/`) en un zip. `.claude-plugin/plugin.json` debe quedar en la raíz del zip o dentro de una sola carpeta de primer nivel. Ya hay uno listo en `CLAUDE_PLUGIN/dist/trivali.zip`.
2. En claude.ai ve a **Customize > Plugins > Upload plugin** y sube el zip.
3. Abre el plugin, entra a la pestaña **Connectors** y conecta **trivali**. Inicia sesión con tu correo y contraseña de Trivali y el código de 2FA, y aprueba el acceso.

### Claude Code

```
/plugin marketplace add <ruta>/CLAUDE_PLUGIN
/plugin install trivali@trivali
```

Luego ejecuta `/mcp`, elige **trivali** y completa el inicio de sesión en el navegador.

## Qué puede hacer

- Buscar comunidades y empresas administradoras.
- Ver el catálogo de permisos y los grupos de permisos de cada rol.
- Listar usuarios administrativos y ver su ficha: roles y permisos por comunidad, empresa, 2FA y **último uso de la app** (no último inicio de sesión; las conexiones de Claude no cuentan).
- Crear usuarios administrativos. La contraseña inicial la genera el servidor y llega solo en el correo de bienvenida; Claude nunca la ve.
- Asignar a otras comunidades, cambiar permisos (con el antes → después), agregar o quitar de una empresa administradora, quitar de una comunidad y desactivar cuentas.
- Consultar el cumplimiento de rondas de una comunidad.
- Contar las tareas de una comunidad: cuántas se crearon y cuántas cambiaron de estado en un rango de días (o en todo el historial), por estado, tipo, origen, transición y mes.

Toda escritura muestra primero una **vista previa** y solo se ejecuta cuando confirmas. Desactivar una cuenta no se puede revertir desde la app. El conector no actúa sobre miembros de junta directiva. Cada llamada queda registrada en la auditoría de Trivali.

## Cómo desconectar

- Pídele a Claude que **cierre la conexión con Trivali** (herramienta `revocar_mi_conexion`).
- O en la app de Trivali: **Sesiones de la cuenta > Conexiones con Claude > Revocar** (disponible desde la versión de la app que incluye esa sección).

Después de revocar, Claude pierde el acceso de inmediato y hay que iniciar sesión otra vez para volver a usarlo.

## Privacidad y términos

- [Política de privacidad](https://trivali.app/privacy)
- [Términos de servicio](https://trivali.app/terms)
