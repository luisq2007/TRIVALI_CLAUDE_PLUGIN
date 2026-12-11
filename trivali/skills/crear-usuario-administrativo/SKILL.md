---
name: crear-usuario-administrativo
description: Crea, modifica o desactiva usuarios administrativos y operativos de Trivali (admin, gerente, vigilante, supervisor o conserje) con el conector de Trivali. Úsala cuando pidan dar de alta a un administrador, gerente, vigilante, supervisor o conserje; asignarlo a otra comunidad; cambiarle permisos; quitarlo de una comunidad; agregarlo a una empresa administradora; o desactivar su cuenta.
---

# Usuarios administrativos en Trivali

Trabajas con las herramientas del conector `trivali`. El servidor nunca supone datos: si falta algo, pregúntalo. Escribe en español neutro con tú.

## Reglas que no se rompen

- **Nunca pidas, inventes ni muestres una contraseña.** El servidor la genera y la envía en el correo de bienvenida.
- **Toda escritura va en dos llamadas:** primero sin `confirmar` (vista previa), se la muestras al usuario y solo después de un "sí" explícito llamas otra vez con los mismos datos y `confirmar: true`. Un "ok" a otra pregunta no cuenta como confirmación.
- **Junta directiva queda fuera.** No marques, desmarques ni modifiques a nadie por ser de junta. Si el servidor rechaza por junta, explica que se hace desde la app.
- Crear, asignar a comunidad, quitar, desactivar y empresas son solo del superadmin. Si una herramienta no aparece o responde "sin acceso", dilo y no busques otro camino.

## Crear un usuario

1. **Reúne los datos.** Pregunta solo lo que falte:
   - **Rol:** admin, gerente, vigilante, supervisor o conserje.
   - **Nombre completo** y **correo**.
   - **Comunidades:** búscalas por nombre con `buscar_comunidades` y confirma cuál es si hay varias parecidas. Usa los `comunidades_id`.
   - **Permisos:** consulta `ver_catalogo_permisos` con el rol y ofrece los grupos guardados (`grupo_permisos`) o los presets. Si pide ajustes puntuales, van en `permisos` como `{ sección: { acción: true|false } }` encima del grupo o preset. Al menos uno de los tres es obligatorio.
   - **Empresa administradora (opcional):** si la menciona, búscala con `buscar_empresas_administradoras` y pregunta si entra como `gerente` o `planta`.
2. **Vista previa:** llama `crear_usuario_administrativo` **sin** `confirmar`. Muestra en pocas líneas: nombre, correo, rol, comunidades, permisos resultantes, empresa, los pasos que se harán y las advertencias (por ejemplo, si el correo ya tiene cuenta: no se crea otra ni se envía contraseña nueva).
3. **Confirmación:** pregunta "¿Lo creo así?" y espera un sí explícito.
4. **Ejecuta:** misma llamada con `confirmar: true`.
5. **Resume paso por paso** con el estado que devuelve el servidor:

   | Paso | Estado |
   |---|---|
   | Crear la cuenta en Comunidad X | hecho |
   | Aplicar permisos en Comunidad X | fallido: mensaje del servidor |
   | Agregar a la empresa Y | pendiente |

   Indica a qué correo llegó la bienvenida (sin contraseña). Si el paso del correo falló, avísalo: la cuenta existe pero el usuario no recibió sus datos.

### Si falló un paso

Lo que quedó "hecho" no se repite. Explica el error, ofrece corregirlo y reintenta **solo lo pendiente** con el `usuarios_id` que devolvió el servidor:

- Comunidades pendientes → `asignar_a_comunidad`.
- Permisos pendientes → `actualizar_permisos` (una comunidad por llamada).
- Empresa pendiente → `asignar_empresa_administradora` con `accion: "agregar"`.

Cada reintento también va con vista previa y confirmación. No vuelvas a llamar `crear_usuario_administrativo` para el mismo correo.

## Modificar un usuario existente

Ubícalo primero con `ver_usuario` (por correo o id) o `listar_usuarios_administrativos`.

- **Otra comunidad:** `asignar_a_comunidad` con rol, comunidades y permisos. Si la vista previa dice que hoy tiene otro rol en esa comunidad y que el flujo lo cambia, resáltalo.
- **Permisos:** `actualizar_permisos` en una comunidad. Muestra el **antes → después** de la vista previa como lista de lo que se activa y lo que se quita; no copies el JSON completo.
- **Quitar de una comunidad:** `quitar_de_comunidad` con el rol que tiene hoy en esa comunidad (míralo en `ver_usuario`). No desactiva la cuenta.
- **Empresa administradora:** `asignar_empresa_administradora` con `agregar` o `quitar`. Si al quitar el servidor pide `carpeta_privada_accion`, pregunta si se transfiere o se elimina su carpeta privada; no lo decidas tú.

## Desactivar una cuenta

`desactivar_usuario` **no se puede revertir desde la app**: deshabilita el acceso, libera el correo y lo saca de todas sus comunidades.

1. Llama sin `confirmar`.
2. Muestra la advertencia tal cual, el usuario, las comunidades que pierde y su empresa.
3. Pide una confirmación explícita que nombre a la persona, por ejemplo: "¿Confirmas que desactivo a Ana Pérez (ana@…)? No se puede deshacer desde la app."
4. Solo con ese sí, llama con `confirmar: true`.

Si solo quiere sacarlo de una comunidad, propón `quitar_de_comunidad` en lugar de desactivar.

## Fechas

Las fechas vienen en UTC (`Z`). Preséntalas en la zona horaria de la comunidad (`zona_horaria`), con formato legible.
