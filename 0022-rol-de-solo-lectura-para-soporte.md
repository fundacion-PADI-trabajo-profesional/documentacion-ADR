---
title: "ADR-0022: Rol de sólo lectura para diagnóstico de soporte en producción"
nav_order: 22
---

# ADR-0022: Rol de sólo lectura para diagnóstico de soporte en producción

## Contexto

Las consultas de soporte más frecuentes son del tipo "una docente no puede entrar". Para
contestarlas hay que mirar dos cosas en producción: el perfil en `usuarios` y el estado de la cuenta
en Supabase Auth (si existe, si se activó, último ingreso, si los `id` coinciden; ver ADR-0019).

Hasta diciembre de 2026 la única forma de mirarlo desde una máquina de desarrollo era la
`service_role key` o la cadena de conexión del usuario `postgres`. Las dos leen, escriben y borran
toda la base salteando RLS, incluidos los datos de los estudiantes (menores: nombre, DNI, CUD,
tratamientos). Usarlas para una consulta de diagnóstico expone mucho más de lo que la pregunta
necesita, y cualquier error (un script mal apuntado, un asistente de IA que se equivoca) cae sobre
producción.

## Decisión

Se crea en producción un acceso a la medida de esa pregunta
(`backend/scripts/sql/2026-12-01-rol-soporte-solo-lectura.sql`):

- Un rol de Postgres `soporte_ro` que puede conectarse y **no tiene permisos sobre ninguna tabla**
  de `public` ni de `auth`. No es miembro de ningún rol, no saltea RLS y no puede crear objetos.
- Un esquema privado `soporte` (no expuesto por la Data API; `anon` y `authenticated` no tienen
  `USAGE`) con tres funciones `SECURITY DEFINER`, que son lo único que el rol puede consultar:
  - `soporte.cuentas(buscar)`: perfil + estado de la cuenta de Auth (fechas de invitación,
    confirmación, recuperación, último ingreso y bloqueo). Un `full outer join` deja ver perfiles
    sin cuenta y cuentas sin perfil.
  - `soporte.asignaciones_docente(usuario_id)`: escuelas y aulas del docente, activas e históricas.
  - `soporte.zona_encargado(usuario_id)`: zona de un encargado.
- **Fuera de alcance, a propósito:** `estudiantes`, `personas` (comparte tabla con los alumnos),
  evaluaciones, hashes de contraseña y tokens.
- La credencial vive fuera de todo repositorio (`~/.config/padi/soporte-prod.env`, permisos 600). El
  script del repo no contiene la contraseña: se fija aparte con `alter role`.
- El acceso es de diagnóstico: cualquier corrección (reenviar invitación, eliminar un perfil) se
  sigue haciendo desde el panel de Equipo PADI.

El límite de seguridad es la ausencia de permisos, no la configuración de la sesión: el rol lleva
`default_transaction_read_only = on` y `statement_timeout = 15s` como frenos adicionales, pero podría
cambiarlos en su propia sesión.

## Alternativas Consideradas

- **Service key o usuario `postgres` de producción en la máquina de desarrollo**: acceso total de
  lectura y escritura. Descartada por el radio de daño.
- **Rol con `SELECT` directo sobre las tablas**: las tablas tienen RLS, así que haría falta
  `BYPASSRLS` o políticas nuevas por tabla, y `auth.users` no admite políticas propias (es de
  Supabase). Además expone columnas que no hacen falta. Descartada.
- **Vistas en lugar de funciones**: Postgres no deja alterar una columna de la que depende una
  vista, así que una vista sobre `auth.users` puede hacer fallar una migración futura de Supabase
  Auth, y una sobre las tablas propias puede trabar `prisma db push`. Las funciones `plpgsql` no
  registran dependencia. Descartada.
- **Seguir consultando a mano el dashboard de Supabase**: no requiere nada nuevo y sigue siendo
  posible, pero depende de quien tenga acceso al dashboard y no deja el diagnóstico repetible.

## Consecuencias

- Una consulta de soporte se contesta sin credenciales de administración y sin tocar datos de
  estudiantes. Lo que se lee son nombres y correos de docentes, directivos y encargados.
- **Riesgo aceptado:** el rol puede ejecutar las 13 funciones auxiliares de RLS de `public`
  (`mi_rol`, `aulas_de_escuela`, `persona_ids_alumnos_docente`, etc.), porque Postgres da `EXECUTE`
  a todos los roles por defecto. Se verificó (1/12/2026) que sólo devuelven identificadores (`uuid`,
  `text`) o `boolean`, nunca datos de personas. Cerrarlo exigiría revocar `EXECUTE` a `PUBLIC` en las
  funciones de las que depende todo el RLS, con riesgo de dejar la aplicación sin datos; no se hace.
  **Si se agrega una función `SECURITY DEFINER` en `public` que devuelva datos, hay que revocarle
  `EXECUTE` a `PUBLIC` explícitamente.**
- Las funciones nombran columnas de `auth.users` y de las tablas propias. Si una columna se
  renombra, la función falla al llamarla (no al migrar): hay que actualizarla en el mismo cambio.
- El script trae un bloque de verificación (qué puede leer, modificar y ejecutar el rol) que hay que
  volver a correr si se toca el esquema `soporte` o los permisos.
- Vuelta atrás completa: `drop schema soporte cascade; drop owned by soporte_ro; drop role soporte_ro;`.
  Para cortar el acceso sin borrar nada: `alter role soporte_ro nologin;`.
