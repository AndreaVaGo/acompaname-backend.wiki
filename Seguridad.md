[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Seguridad

# 🔒 Seguridad

El backend implementa autenticación y autorización mediante **Spring Security**:

- 🔑 **Autenticación:** HTTP Basic Auth sobre las credenciales del usuario (email + contraseña).
- 🔐 **Almacenamiento de contraseñas:** cifradas con <mark>BCryptPasswordEncoder</mark>; nunca se guardan ni se devuelven en texto plano.
- 👥 **Gestión de usuarios:** <mark>JpaUserDetailsService</mark> propio, que consulta la tabla <mark>usuarios</mark> real (sin usuarios hardcodeados en memoria).
- 🎭 **Roles:** cada usuario tiene uno o varios roles (<mark>FAMILIA</mark>, <mark>CUIDADOR</mark>) almacenados en una tabla <mark>roles</mark> con relación <mark>@ManyToMany</mark>.
- 🚦 **Autorización por endpoint:** <mark>POST</mark>, <mark>PUT</mark> y <mark>DELETE</mark> de <mark>/cuidadores</mark> solo para <mark>CUIDADOR</mark>; <mark>POST</mark>, <mark>PUT</mark> y <mark>DELETE</mark> de <mark>/solicitudes</mark> solo para <mark>FAMILIA</mark>.
- 🛡️ **Protección de los datos de otros usuarios:** los servicios comprueban que el recurso pertenece al usuario que ha iniciado sesión y lanzan <mark>XExceptionAccesoDenegado</mark> (Usuario, PerfilCuidador, Solicitud, Valoración y Pago). Así nadie puede leer ni modificar datos ajenos probando ids.
- 💳 **Reglas del pago:** solo la familia de la solicitud puede crear, cambiar, borrar y pagar su pago, y solo mientras está pendiente; una solicitud tiene un único pago y solo se crea si está aceptada o completada. El cuidador puede ver el pago, pero no tocarlo.
- 🌐 **CORS:** solo se permite el origen que marca la propiedad <mark>cors.allowed-origins</mark> (por defecto <mark>http://localhost:5173</mark>, y se cambia con la variable de entorno <mark>CORS_ORIGINS</mark> sin tocar el código), con los métodos <mark>GET</mark>, <mark>POST</mark>, <mark>PUT</mark>, <mark>DELETE</mark> y <mark>PATCH</mark>.
- 🔓 **Rutas públicas:** registro de usuario (<mark>POST /usuarios</mark>), listado de roles (<mark>GET /roles</mark>, lo necesita el formulario de registro), login (<mark>GET /login</mark>) y consulta de cuidadores (<mark>GET /cuidadores</mark> y <mark>GET /cuidadores/{id}</mark>) y las valoraciones públicas de un cuidador (<mark>GET /valoraciones/cuidador/{id}</mark>), para que se puedan ver sin iniciar sesión; también <mark>GET /solicitudes/cuidadores-ocupados</mark>, que el buscador necesita para filtrar por fechas y solo devuelve ids de cuidadores, sin ningún dato personal. El resto de rutas requieren autenticación.
- 🙈 **Valoraciones privadas:** el listado <mark>GET /valoraciones</mark> filtra en el servidor y solo devuelve las valoraciones del usuario que ha iniciado sesión; ver una por id solo se permite a la familia o al cuidador de esa solicitud (si no, <mark>403</mark>).
- 🏠 **Dirección protegida:** la dirección de una solicitud solo se envía al cuidador cuando ha aceptado la solicitud (estado <mark>ACEPTADA</mark> o <mark>COMPLETADA</mark>); mientras está pendiente o rechazada le llega vacía. La familia la ve siempre. Se decide en el servidor, no en el frontend.
- 🚨 **Manejo de errores:** respuestas normalizadas y sin exposición de detalles internos (<mark>GlobalExceptionHandler</mark>). Los fallos del cliente (un parámetro con formato incorrecto, un parámetro que falta o un JSON mal formado) devuelven <mark>400</mark>, no <mark>500</mark>.

> [!NOTE]
> **Próxima mejora:** migración de Basic Auth a autenticación mediante **JWT** (token de clave simétrica).

---
[🏠 Volver al índice](Home)
