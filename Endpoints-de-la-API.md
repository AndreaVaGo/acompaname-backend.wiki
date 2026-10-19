[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Endpoints de la API

# 📡 Endpoints de la API

Todos los endpoints tienen como prefijo base: <mark>/api/v1</mark>

> [!TIP]
> **Leyenda de métodos:** 🟢 <mark>GET</mark> leer · 🟠 <mark>POST</mark> crear · 🔵 <mark>PUT</mark> actualizar · 🟣 <mark>PATCH</mark> cambiar un dato · 🔴 <mark>DELETE</mark> borrar.
>
> **Leyenda de acceso:** 🔓 público · 🔒 hay que iniciar sesión · 🧑‍⚕️ solo cuidadores · 👨‍👩‍👧 solo familias.

## Autenticación

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟢 <mark>GET</mark> | <mark>/login</mark> | Inicio de sesión (Basic Auth) | 🔓 Público (requiere credenciales válidas) |
| 🟢 <mark>GET</mark> | <mark>/logout</mark> | Cierre de sesión | 🔒 Autenticado |

## Usuarios (`/usuarios`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/usuarios</mark> | Registro de un nuevo usuario | 🔓 Público |
| 🟢 <mark>GET</mark> | <mark>/usuarios</mark> | Listar todos los usuarios | 🔒 Autenticado |
| 🟢 <mark>GET</mark> | <mark>/usuarios/{id}</mark> | Obtener un usuario por id | 🔒 Autenticado (propietario) |
| 🔵 <mark>PUT</mark> | <mark>/usuarios/{id}</mark> | Actualizar un usuario | 🔒 Autenticado (propietario) |
| 🔴 <mark>DELETE</mark> | <mark>/usuarios/{id}</mark> | Eliminar un usuario | 🔒 Autenticado (propietario) |
| 🟣 <mark>PATCH</mark> | <mark>/usuarios/{id}/password</mark> | Cambiar la contraseña | 🔒 Autenticado (propietario) |
| 🟣 <mark>PATCH</mark> | <mark>/usuarios/{id}/contacto</mark> | Actualizar nombre y teléfono | 🔒 Autenticado (propietario) |

## Roles (`/roles`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟢 <mark>GET</mark> | <mark>/roles</mark> | Listar los roles | 🔓 Público |

Los roles no se crean desde la API: se crean al arrancar la aplicación (<mark>RoleInitializer</mark>).

## Perfiles de cuidador (`/cuidadores`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/cuidadores</mark> | Crear perfil de cuidador | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> |
| 🟢 <mark>GET</mark> | <mark>/cuidadores</mark> | Listar todos los perfiles | 🔓 Público |
| 🟢 <mark>GET</mark> | <mark>/cuidadores/{id}</mark> | Obtener un perfil por id | 🔓 Público |
| 🟢 <mark>GET</mark> | <mark>/cuidadores/mi-perfil</mark> | Obtener el perfil del cuidador autenticado | 🔒 Autenticado |
| 🔵 <mark>PUT</mark> | <mark>/cuidadores/{id}</mark> | Actualizar un perfil | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> (propietario) |
| 🔴 <mark>DELETE</mark> | <mark>/cuidadores/{id}</mark> | Eliminar un perfil | 🧑‍⚕️ Rol <mark>CUIDADOR</mark> (propietario) |

## Solicitudes (`/solicitudes`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/solicitudes</mark> | Crear una solicitud de servicio | 👨‍👩‍👧 Rol <mark>FAMILIA</mark> |
| 🟢 <mark>GET</mark> | <mark>/solicitudes</mark> | Listar todas las solicitudes | 🔒 Autenticado |
| 🟢 <mark>GET</mark> | <mark>/solicitudes/{id}</mark> | Obtener una solicitud por id | 🔒 Autenticado |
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

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| 🟠 <mark>POST</mark> | <mark>/pagos</mark> | Crear un pago (solo de una solicitud aceptada o completada que aún no tenga uno; <mark>409</mark> si no) | 👨‍👩‍👧 Familia de la solicitud |
| 🟢 <mark>GET</mark> | <mark>/pagos</mark> | Listar los pagos del usuario | 🔒 Autenticado (familia o cuidador de la solicitud) |
| 🟢 <mark>GET</mark> | <mark>/pagos/{id}</mark> | Obtener un pago por id | 🔒 Autenticado (familia o cuidador de la solicitud) |
| 🔵 <mark>PUT</mark> | <mark>/pagos/{id}</mark> | Actualizar el importe (solo mientras está pendiente; <mark>409</mark> si no) | 👨‍👩‍👧 Familia de la solicitud |
| 🔴 <mark>DELETE</mark> | <mark>/pagos/{id}</mark> | Eliminar un pago (solo mientras está pendiente; <mark>409</mark> si no) | 👨‍👩‍👧 Familia de la solicitud |
| 🟣 <mark>PATCH</mark> | <mark>/pagos/{id}/pagar</mark> | Marcar el pago como completado (simulado; solo una vez, <mark>409</mark> si ya no está pendiente) | 👨‍👩‍👧 Familia de la solicitud |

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

---
[🏠 Volver al índice](Home)
