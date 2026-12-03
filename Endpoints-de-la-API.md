[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Endpoints de la API

# 📡 Endpoints de la API

Todos los endpoints tienen como prefijo base: <mark>/api/v1</mark>

> [!TIP]
> **Leyenda de métodos:** 🟢 <mark>GET</mark> leer · 🟠 <mark>POST</mark> crear · 🔵 <mark>PUT</mark> actualizar · 🟣 <mark>PATCH</mark> cambiar un dato · 🔴 <mark>DELETE</mark> borrar.
>
> **Leyenda de acceso:** 🔓 público · 🔒 hay que iniciar sesión · 🧑‍⚕️ solo cuidadores · 👨‍👩‍👧 solo familias · 🛡️ solo administrador.

## Autenticación

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/login</mark> | Inicio de sesión. Recibe <mark>email</mark>, <mark>password</mark> y <mark>captchaToken</mark> y devuelve un **token JWT**. Una cuenta bloqueada recibe <mark>401</mark>, igual que con una contraseña incorrecta. Limitado por IP (<mark>429</mark> si se abusa) | 🔓 Público |
| 🟠 <mark>POST</mark> | <mark>/olvide-password</mark> | Pide el correo para restablecer la contraseña. Responde lo mismo exista o no el email | 🔓 Público |
| 🟠 <mark>POST</mark> | <mark>/restablecer-password</mark> | Cambia la contraseña con el token recibido por correo (de un solo uso y con caducidad) | 🔓 Público |

El token se envía en cada petición en la cabecera <mark>Authorization: Bearer &lt;token&gt;</mark>. No hay <mark>/logout</mark> en el servidor: como la API no guarda sesiones, cerrar sesión en un dispositivo es borrar el token en el frontend. Para cerrar las sesiones abiertas en **todos** los dispositivos existe <mark>POST /usuarios/{id}/cerrar-sesiones</mark>: el servidor anota desde cuándo valen los tokens y rechaza los emitidos antes.

## Usuarios (`/usuarios`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/usuarios</mark> | Registro de un nuevo usuario (con CAPTCHA y límite por IP) | 🔓 Público |
| 🟢 <mark>GET</mark> | <mark>/usuarios</mark> | Devuelve solo los datos del propio usuario (nadie ve a los demás) | 🔒 Autenticado |
| 🟢 <mark>GET</mark> | <mark>/usuarios/{id}</mark> | Obtener un usuario por id | 🔒 Autenticado (propietario) |
| 🔴 <mark>DELETE</mark> | <mark>/usuarios/{id}</mark> | Eliminar un usuario | 🔒 Autenticado (propietario) |
| 🟣 <mark>PATCH</mark> | <mark>/usuarios/{id}/password</mark> | Cambiar la contraseña | 🔒 Autenticado (propietario) |
| 🟣 <mark>PATCH</mark> | <mark>/usuarios/{id}/contacto</mark> | Actualizar nombre y teléfono | 🔒 Autenticado (propietario) |
| 🟠 <mark>POST</mark> | <mark>/usuarios/{id}/cerrar-sesiones</mark> | Cierra las sesiones abiertas en todos los dispositivos (los tokens anteriores dejan de valer). Responde <mark>204</mark> | 🔒 Autenticado (propietario) |
| 🟢 <mark>GET</mark> | <mark>/usuarios/{id}/mis-datos</mark> | Descarga todos los datos de la persona en un JSON (derecho de acceso, RGPD). No incluye la contraseña ni los tokens; la cuidadora no recibe los datos del paciente de la familia | 🔒 Autenticado (propietario) |

## Roles (`/roles`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟢 <mark>GET</mark> | <mark>/roles</mark> | Listar los roles | 🔓 Público |

Los roles no se crean desde la API: se crean al arrancar la aplicación (<mark>RoleInitializer</mark>). El rol <mark>ADMIN</mark> también existe, pero no se puede elegir al registrarse: el administrador se crea al arrancar con <mark>AdminInitializer</mark> (ver [Instalación y configuración](Instalacion-y-configuracion)).

## Perfiles de cuidador (`/cuidadores`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/cuidadores</mark> | Crear perfil de cuidador | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🟢 <mark>GET</mark> | <mark>/cuidadores</mark> | Listar todos los perfiles | 🔓 Público |
| 🟢 <mark>GET</mark> | <mark>/cuidadores/{id}</mark> | Obtener un perfil por id | 🔓 Público |
| 🟢 <mark>GET</mark> | <mark>/cuidadores/cerca?lugar=</mark> | Distancia desde un lugar (ciudad o dirección) a cada cuidador, para ordenar por cercanía. Devuelve <mark>lugarEncontrado</mark> y la lista de distancias | 🔓 Público |
| 🟢 <mark>GET</mark> | <mark>/cuidadores/mi-perfil</mark> | Obtener el perfil del cuidador autenticado | 🔒 Autenticado |
| 🔵 <mark>PUT</mark> | <mark>/cuidadores/{id}</mark> | Actualizar un perfil | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> (propietario) |
| 🔴 <mark>DELETE</mark> | <mark>/cuidadores/{id}</mark> | Eliminar un perfil | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> (propietario) |

## Solicitudes (`/solicitudes`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/solicitudes</mark> | Crear una solicitud de servicio, con de 1 a 5 personas a cuidar (nombre, edad y grupo de edad). Exige <mark>consentimiento: true</mark> (casilla de consentimiento explícito de la familia; si falta responde <mark>400</mark>). El importe lo calcula el servidor | 👨‍👩‍👧 Rol <mark>FAMILIA</mark> |
| 🟢 <mark>GET</mark> | <mark>/solicitudes</mark> | Solo devuelve las solicitudes del propio usuario (igual que <mark>mis-solicitudes</mark>) | 🔒 Autenticado |
| 🟢 <mark>GET</mark> | <mark>/solicitudes/{id}</mark> | Obtener una solicitud por id | 🔒 Autenticado (familia o cuidador de la solicitud) |
| 🟢 <mark>GET</mark> | <mark>/solicitudes/mis-solicitudes</mark> | Solicitudes del usuario autenticado | 🔒 Autenticado |
| 🟢 <mark>GET</mark> | <mark>/solicitudes/cuidadores-ocupados?inicio=&fin=</mark> | Ids de los cuidadores con un servicio aceptado entre dos fechas (<mark>fin</mark> es opcional: sin ella se cuenta un solo día). La usa el buscador para ocultarlos | 🔓 Público (solo devuelve ids) |
| 🔵 <mark>PUT</mark> | <mark>/solicitudes/{id}</mark> | Actualizar una solicitud | 👨‍👩‍👧 Rol <mark>FAMILIA</mark> (propietario) |
| 🔴 <mark>DELETE</mark> | <mark>/solicitudes/{id}</mark> | Eliminar una solicitud | 👨‍👩‍👧 Rol <mark>FAMILIA</mark> (propietario) |
| 🟣 <mark>PATCH</mark> | <mark>/solicitudes/{id}/estado</mark> | Cambiar el estado (<mark>PENDIENTE</mark>, <mark>ACEPTADA</mark>, <mark>RECHAZADA</mark>, <mark>COMPLETADA</mark>). Aceptar falla con <mark>409</mark> si el cuidador ya tiene otro servicio aceptado en esas fechas | 🔒 Autenticado |

## Valoraciones (`/valoraciones`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/valoraciones</mark> | Crear una valoración | 🔒 Autenticado |
| 🟢 <mark>GET</mark> | <mark>/valoraciones</mark> | Listar solo las valoraciones del usuario (las que ha escrito la familia o las que ha recibido el cuidador) | 🔒 Autenticado |
| 🟢 <mark>GET</mark> | <mark>/valoraciones/{id}</mark> | Obtener una valoración por id | 🔒 Autenticado (familia o cuidador de esa solicitud) |
| 🟢 <mark>GET</mark> | <mark>/valoraciones/cuidador/{cuidadorId}</mark> | Valoraciones públicas de un cuidador | 🔓 Público |
| 🔵 <mark>PUT</mark> | <mark>/valoraciones/{id}</mark> | Actualizar una valoración | 🔒 Autenticado (propietario) |
| 🔴 <mark>DELETE</mark> | <mark>/valoraciones/{id}</mark> | Eliminar una valoración | 🔒 Autenticado (propietario) |

## Pagos (`/pagos`)

El pago **no se crea desde la API**: se crea solo cuando el cuidador marca la solicitud como completada, con el importe que calcula el servidor (horas × tarifa × recargo por personas extra). Una solicitud tiene un único pago.

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟢 <mark>GET</mark> | <mark>/pagos</mark> | Listar los pagos del usuario | 🔒 Autenticado (familia o cuidador de la solicitud) |
| 🟢 <mark>GET</mark> | <mark>/pagos/{id}</mark> | Obtener un pago por id | 🔒 Autenticado (familia o cuidador de la solicitud) |
| 🟣 <mark>PATCH</mark> | <mark>/pagos/{id}/pagar</mark> | Marcar el pago como completado (simulado; solo una vez, <mark>409</mark> si ya no está pendiente) | 👨‍👩‍👧 Familia de la solicitud |

## Chat de la solicitud

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟢 <mark>GET</mark> | <mark>/solicitudes/{solicitudId}/mensajes?desde=</mark> | Mensajes de la solicitud (con <mark>desde</mark> solo los nuevos). Los marca como leídos | 🔒 Familia o cuidador de la solicitud |
| 🟠 <mark>POST</mark> | <mark>/solicitudes/{solicitudId}/mensajes</mark> | Enviar un mensaje (hasta 1.000 caracteres) | 🔒 Familia o cuidador de la solicitud |
| 🟢 <mark>GET</mark> | <mark>/mensajes/no-leidos</mark> | Cuántos mensajes sin leer tiene el usuario | 🔒 Autenticado |

## Calendario del cuidador (`/bloques-ocupados`)

Son los ratos en los que el cuidador no está libre. Al aceptar una solicitud se comprueba que no choque con ellos.

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟢 <mark>GET</mark> | <mark>/bloques-ocupados</mark> | Listar los bloques del cuidador | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🟠 <mark>POST</mark> | <mark>/bloques-ocupados</mark> | Añadir un bloque (<mark>fecha</mark>, <mark>horaInicio</mark>, <mark>horaFin</mark> y <mark>motivo</mark> opcional) | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🟠 <mark>POST</mark> | <mark>/bloques-ocupados/repetir</mark> | Repetir un mismo horario entre dos fechas (<mark>desde</mark> y <mark>hasta</mark>) | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🟠 <mark>POST</mark> | <mark>/bloques-ocupados/importar</mark> | Importar los bloques de un calendario en formato <mark>.ics</mark> (hasta 500.000 caracteres) | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🟢 <mark>GET</mark> | <mark>/bloques-ocupados/suscripcion</mark> | Estado del calendario vinculado (si hay uno, última lectura y último error). Nunca devuelve la dirección | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🔵 <mark>PUT</mark> | <mark>/bloques-ocupados/suscripcion</mark> | Vincular un calendario externo (<mark>url</mark>) y leerlo. Solo Google, Outlook o iCloud. Es de un solo sentido: solo se lee | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🟠 <mark>POST</mark> | <mark>/bloques-ocupados/suscripcion/sincronizar</mark> | Volver a leer el calendario vinculado ahora | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🔴 <mark>DELETE</mark> | <mark>/bloques-ocupados/suscripcion</mark> | Desvincular y quitar los bloques que venían de él | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🔴 <mark>DELETE</mark> | <mark>/bloques-ocupados/{id}</mark> | Borrar un bloque propio | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> (propietario) |

## Sugerencias

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/sugerencias</mark> | Enviar una sugerencia (hasta 1.000 caracteres). Limitado por IP | 🔒 Rol <mark>FAMILIA</mark> o <mark>CUIDADOR</mark> |

## Administración (`/admin`)

El administrador **observa y modera**: consulta estadísticas y listados de toda la plataforma, bloquea o desbloquea cuentas y elimina valoraciones inadecuadas. No edita ni borra solicitudes, pagos ni usuarios. Todas las rutas cuelgan de <mark>/api/v1/admin</mark> y cualquier usuario que no sea administrador recibe <mark>403</mark>.

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟢 <mark>GET</mark> | <mark>/admin/estadisticas</mark> | Totales de familias, cuidadores y solicitudes por estado y por tipo, ingresos cobrados y pendientes, valoración media y tiempo medio hasta aceptar una solicitud | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/avisos</mark> | Cosas que requieren atención (por ejemplo, solicitudes pendientes) | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/cuidadores/mejor-valorados</mark> | Cuidadores con mejor nota media | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/valoraciones/ultimas</mark> | Últimas valoraciones de la plataforma | 🛡️ Rol <mark>ADMIN</mark> |
| 🔴 <mark>DELETE</mark> | <mark>/admin/valoraciones/{id}</mark> | Eliminar una valoración inadecuada (<mark>204</mark>) | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/usuarios</mark> | Listar los usuarios con su rol y si están activos | 🛡️ Rol <mark>ADMIN</mark> |
| 🟣 <mark>PATCH</mark> | <mark>/admin/usuarios/{id}/activo</mark> | Bloquear (<mark>activo: false</mark>) o desbloquear (<mark>activo: true</mark>) una cuenta. El administrador no puede bloquearse a sí mismo | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/solicitudes?estado=</mark> | Listar las solicitudes, con filtro opcional por estado | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/pagos/resumen</mark> | Análisis de pagos: cobrado y pendiente, número de pagos por estado, importe medio, porcentaje cobrado, pagos sin cobrar más de 7 días, importes por tipo de cuidado y por mes (últimos seis) y cuidadores que más han cobrado | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/sugerencias</mark> | Listar las sugerencias que han enviado las familias y los cuidadores | 🛡️ Rol <mark>ADMIN</mark> |
| 🟢 <mark>GET</mark> | <mark>/admin/pagos?estado=</mark> | Listar los pagos con familia, cuidador, tipo de cuidado, importe, fecha y días desde su creación, con filtro opcional por estado | 🛡️ Rol <mark>ADMIN</mark> |

## Ejemplo de petición — Registro de usuario

```http
POST /api/v1/usuarios
Content-Type: application/json

{
  "nombre": "Ana",
  "email": "ana@ejemplo.com",
  "telefono": "600123456",
  "password": "contraseñaSegura123",
  "rolesIds": [1]
}
```

**Respuesta (<mark>201 Created</mark>):**
```json
{
  "id": 1,
  "nombre": "Ana",
  "email": "ana@ejemplo.com",
  "telefono": "600123456",
  "roles": ["FAMILIA"]
}
```

## Ejemplo de petición — Inicio de sesión

```http
POST /api/v1/login
Content-Type: application/json

{
  "email": "ana@ejemplo.com",
  "password": "contraseñaSegura123",
  "captchaToken": "<token de Cloudflare Turnstile>"
}
```

**Respuesta (<mark>200 OK</mark>):**
```json
{
  "id": 1,
  "message": "Logged",
  "username": "ana@ejemplo.com",
  "roles": "FAMILIA",
  "token": "eyJhbGciOi..."
}
```

## Ejemplo de petición — Bloquear a un usuario (administrador)

```http
PATCH /api/v1/admin/usuarios/5/activo
Authorization: Bearer <token del administrador>
Content-Type: application/json

{
  "activo": false
}
```

Respuesta: <mark>200 OK</mark> con el usuario actualizado. Desde ese momento, cualquier petición de esa cuenta recibe <mark>401</mark>, aunque su token no haya caducado.

---
[🏠 Volver al índice](Home)