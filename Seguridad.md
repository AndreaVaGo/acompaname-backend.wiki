[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Seguridad

# 🔒 Seguridad

El backend implementa autenticación y autorización con **Spring Security** y tokens **JWT**:

- 🔑 **Autenticación con JWT:** <mark>POST /login</mark> devuelve un token firmado con <mark>JWT_SECRET</mark> y con caducidad (<mark>JWT_EXPIRATION_MINUTES</mark>). La API no guarda sesiones (*stateless*): cada petición lleva su token en <mark>Authorization: Bearer &lt;token&gt;</mark>, y el usuario se vuelve a cargar de la base de datos en cada una, así que bloquear una cuenta tiene efecto inmediato.
- 🔐 **Contraseñas:** cifradas con <mark>BCryptPasswordEncoder</mark>; nunca se guardan ni se devuelven en texto plano. Al registrarse y al cambiarla se exige una contraseña segura (<mark>PasswordSegura</mark>).
- 👥 **Gestión de usuarios:** <mark>JpaUserDetailsService</mark> propio, que consulta la tabla <mark>usuarios</mark> real (sin usuarios hardcodeados en memoria).
- 🎭 **Roles:** cada usuario tiene uno o varios roles (<mark>FAMILIA</mark>, <mark>CUIDADOR</mark> y <mark>ADMIN</mark>) almacenados en una tabla <mark>roles</mark> con relación <mark>@ManyToMany</mark>.
- 🚦 **Autorización por endpoint:** <mark>POST</mark>, <mark>PUT</mark> y <mark>DELETE</mark> de <mark>/cuidadores</mark> solo para <mark>CUIDADOR</mark>; <mark>POST</mark>, <mark>PUT</mark> y <mark>DELETE</mark> de <mark>/solicitudes</mark> solo para <mark>FAMILIA</mark>; <mark>/bloques-ocupados</mark> solo para <mark>CUIDADOR</mark>; todo lo que cuelga de <mark>/admin/**</mark> solo para <mark>ADMIN</mark>.
- 🛡️ **Protección de los datos de otros usuarios:** los servicios comprueban que el recurso pertenece al usuario que ha iniciado sesión y lanzan <mark>XExceptionAccesoDenegado</mark> (Usuario, PerfilCuidador, Solicitud, Valoración, Pago, Mensaje y BloqueOcupado). Así nadie puede leer ni modificar datos ajenos probando ids. Los DTO de entrada no permiten rellenar campos sensibles (rol, estado, importe, propietario).
- 💳 **Reglas del pago:** el importe lo calcula siempre el servidor, nunca lo manda el cliente. Solo la familia de la solicitud puede pagar su pago, y solo mientras está pendiente; una solicitud tiene un único pago y se crea cuando el cuidador la completa. El cuidador puede ver el pago, pero no tocarlo.
- 💬 **Chat:** solo pueden leer y escribir los mensajes de una solicitud su familia y su cuidador.

## 🚦 Protección contra abusos

- ⏱️ **Límite de intentos:** el login, el registro y la recuperación de contraseña están limitados por IP (<mark>LimitadorDePeticiones</mark>, 5 por minuto por defecto, configurable con <mark>RATE_LIMIT_MAX_REQUESTS</mark>). Al pasarse, la API responde <mark>429</mark>. Los intentos de login fallidos dejan un aviso en el log sin guardar el email ni la contraseña.
- 🌍 **IP real detrás de un proxy:** la cabecera <mark>X-Forwarded-For</mark> solo se tiene en cuenta si viene de un proxy de confianza (<mark>FORWARD_HEADERS_STRATEGY=native</mark>). Si no, alguien podría inventarse la cabecera para saltarse el límite. Hay tests con cabecera falsa, con proxy de confianza y con proxy no fiable.
- 🤖 **CAPTCHA:** **Cloudflare Turnstile** en el login y el registro. Se puede desactivar en desarrollo y en los tests (<mark>VerificadorCaptchaDesactivado</mark>); en producción está activado.
- 🔁 **Recuperación de contraseña:** el token se envía por email, es de un solo uso y caduca. En la base de datos solo se guarda su *hash*, no el token. La respuesta es la misma exista o no el email, para no revelar qué correos están registrados.
- 🖼️ **Fotos:** se validan por tamaño (hasta 300 KB) y por el tipo real de imagen (JPG, PNG o WebP), no por el nombre del archivo.

## 🧱 Cabeceras, CORS y producción

- 🌐 **CORS:** solo se permite el origen que marca la propiedad <mark>cors.allowed-origins</mark> (por defecto <mark>http://localhost:5173</mark>, y se cambia con la variable de entorno <mark>CORS_ORIGINS</mark> sin tocar el código), con los métodos <mark>GET</mark>, <mark>POST</mark>, <mark>PUT</mark>, <mark>DELETE</mark> y <mark>PATCH</mark>.
- 🧱 **Cabeceras de seguridad:** <mark>Content-Security-Policy: default-src 'none'</mark>, <mark>Referrer-Policy: no-referrer</mark>, <mark>X-Content-Type-Options</mark>, <mark>X-Frame-Options</mark> y HSTS cuando se usa HTTPS.
- 🏭 **Perfil de producción** (<mark>SPRING_PROFILES_ACTIVE=prod</mark>): no tiene valores por defecto para los secretos. Si falta <mark>DB_USER</mark>, <mark>DB_PASSWORD</mark>, <mark>JWT_SECRET</mark>, <mark>CAPTCHA_SECRET</mark>, <mark>MAIL_*</mark> o <mark>FRONTEND_URL</mark>, la aplicación no arranca, así que nunca se usan las claves de desarrollo por error. Además oculta los mensajes de error, las trazas y el SQL, y activa el CAPTCHA y el correo real.

## 🔓 Rutas públicas

Registro (<mark>POST /usuarios</mark>), login (<mark>POST /login</mark>), recuperación de contraseña (<mark>POST /olvide-password</mark> y <mark>POST /restablecer-password</mark>), listado de roles (<mark>GET /roles</mark>, lo necesita el formulario de registro), consulta de cuidadores (<mark>GET /cuidadores</mark>, <mark>GET /cuidadores/{id}</mark> y <mark>GET /cuidadores/cerca</mark>) y las valoraciones públicas de un cuidador (<mark>GET /valoraciones/cuidador/{id}</mark>), para que se puedan ver sin iniciar sesión. También <mark>GET /solicitudes/cuidadores-ocupados</mark>, que el buscador necesita para filtrar por fechas y solo devuelve ids de cuidadores, sin ningún dato personal. El resto de rutas requieren autenticación.

## 🙈 Privacidad de los datos

- 🙈 **Valoraciones privadas:** el listado <mark>GET /valoraciones</mark> filtra en el servidor y solo devuelve las valoraciones del usuario que ha iniciado sesión; ver una por id solo se permite a la familia o al cuidador de esa solicitud (si no, <mark>403</mark>).
- 🏠 **Dirección protegida:** la dirección de una solicitud solo se envía al cuidador cuando ha aceptado la solicitud (estado <mark>ACEPTADA</mark> o <mark>COMPLETADA</mark>); mientras está pendiente o rechazada le llega vacía. La familia la ve siempre. Se decide en el servidor, no en el frontend.
- 📧 **Emails sin datos sensibles:** los avisos por correo nunca llevan los nombres de las personas a cuidar ni direcciones. Si un correo falla, solo se anota en el log: el cambio de estado o el pago nunca fallan por eso.
- 🚨 **Manejo de errores:** respuestas normalizadas y sin exposición de detalles internos (<mark>GlobalExceptionHandler</mark>). Los fallos del cliente (un parámetro con formato incorrecto, un parámetro que falta o un JSON mal formado) devuelven <mark>400</mark>, no <mark>500</mark>.

## 🛡️ Seguridad del panel de administración

El administrador **observa y modera**, pero tiene los permisos justos:

- 👑 **Rol aparte:** las rutas <mark>/api/v1/admin/**</mark> exigen la autoridad <mark>ADMIN</mark>. Cualquier otro usuario autenticado recibe <mark>403</mark>, y sin iniciar sesión se recibe <mark>401</mark>.
- 🚫 **No se puede elegir al registrarse:** el rol <mark>ADMIN</mark> no se ofrece en el formulario de registro. El administrador lo crea la clase <mark>AdminInitializer</mark> al arrancar, a partir de las variables de entorno <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark>.
- 🔑 **Sin credenciales en el repositorio:** esas variables están vacías por defecto; si no se definen, no se crea ningún administrador. La contraseña se guarda con hash BCrypt como la de cualquier usuario.
- ⛔ **Cuentas bloqueadas:** un usuario con <mark>activo = false</mark> no puede iniciar sesión (recibe <mark>401</mark>, igual que con una contraseña incorrecta, para no revelar que la cuenta existe). Como el usuario se carga de la base de datos en cada petición, el bloqueo tiene efecto inmediato, incluso si la persona ya tenía un token.
- 🙅 **El administrador no puede bloquearse a sí mismo:** el servidor lo rechaza con <mark>403</mark>, para no quedarse sin acceso al panel.
- 👀 **Solo observa y modera:** puede bloquear o desbloquear cuentas y eliminar valoraciones inadecuadas. No puede editar ni borrar solicitudes, pagos ni usuarios, y no existe ninguna función para hacerse pasar por otra cuenta.
- 🖥️ **Protección también en el frontend:** el guard del router lleva al administrador a <mark>/admin</mark> y no deja entrar a nadie más. Es solo comodidad: la seguridad real la aplica el servidor.

> [!NOTE]
> **Próxima mejora:** verificación en dos pasos (2FA), que de momento no existe.

---
[🏠 Volver al índice](Home)