[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Decisiones y roadmap

# 🧭 Decisiones técnicas

📄 Documento completo con el proceso y los problemas encontrados: [docs/decisiones-tecnicas.pdf](https://github.com/AndreaVaGo/acompaname-backend/blob/main/docs/decisiones-tecnicas.pdf)

Documentar el porqué de las decisiones, no solo el qué, para dejar constancia del proceso de desarrollo:

| Decisión | Motivo |
|---|---|
| ✅ **Roles en tabla <mark>roles</mark> (<mark>@ManyToMany</mark>) en lugar de un enum simple** | Un enum bastaba funcionalmente (un usuario = un rol), pero modelar los roles como entidad propia sigue el patrón estándar de Spring Security, permite añadir permisos/roles nuevos sin tocar código, y es coherente con proyectos reales. |
| ✅ **Lombok** | Reduce drásticamente el código repetitivo de getters, setters y constructores en las entidades, mejorando la legibilidad sin perder funcionalidad. |
| ✅ **<mark>UsuarioEntity</mark> no se separa en "datos de autenticación" y "datos de perfil"** | Se valoró separar en dos tablas (una solo para login, otra para el resto de datos), pero para el alcance de este proyecto se optó por mantenerlos juntos, priorizando simplicidad sobre una normalización que no aportaba valor funcional inmediato. |
| ✅ **DTOs explícitos en cada capa de entrada/salida** | Evita exponer las entidades JPA directamente (y con ellas, campos sensibles como la contraseña), y protege frente a *mass assignment* al aceptar solo los campos declarados explícitamente. |
| ✅ **Interfaz genérica <mark>InterfaceGenericService&lt;Entity, DTORequest, DTOResponse&gt;</mark>** | Las entidades comparten las mismas operaciones CRUD; centralizar su firma en una interfaz genérica evita repetir el mismo contrato en cada módulo. |
| ✅ **Excepciones personalizadas por entidad + <mark>GlobalExceptionHandler</mark> centralizado** | Permite devolver códigos HTTP y mensajes claros y específicos (<mark>400</mark>, <mark>403</mark>, <mark>404</mark>, <mark>409</mark>...) en lugar de errores genéricos, mejorando la experiencia de quien consume la API. |
| ✅ **Autorización por rol en la creación, edición y borrado** | Refleja la lógica de negocio real: cada rol solo debe poder generar y gestionar el tipo de recurso que le corresponde dentro del flujo de la plataforma. |
| ✅ **La foto de perfil se guarda como texto (Base64) en la base de datos** | Es la opción más sencilla: no hace falta guardar archivos en el servidor. El frontend reduce la imagen a 300 px antes de enviarla, para que ocupe poco. Con muchos usuarios convendría guardar los archivos aparte y dejar en la base de datos solo el enlace. |
| ✅ **Comprobar en el Service que el recurso es del usuario** | Un usuario autenticado solo puede tocar sus propios datos, aunque conozca el id de otro recurso. |
| ✅ **<mark>ddl-auto=update</mark> en lugar de <mark>create-drop</mark>** | Al trabajar contra una base de datos persistente en Docker (no en memoria), se prioriza no perder datos entre reinicios de la aplicación durante el desarrollo. Se lee de la variable <mark>JPA_DDL_AUTO</mark>, así que en producción se puede poner <mark>validate</mark> sin tocar el código. |
| ✅ **Testcontainers para los tests de integración** | Prueban con un MySQL real, el mismo que usa la aplicación, en vez de una base de datos distinta en memoria. |
| ✅ **Filtrar las valoraciones en el servidor (no en el frontend)** | Antes <mark>GET /valoraciones</mark> devolvía todas y el frontend filtraba, así que cualquiera podía ver valoraciones ajenas llamando a la API. Ahora el servicio busca solo las de la familia o el cuidador que ha iniciado sesión. Las valoraciones de un cuidador se muestran en su perfil público con un endpoint aparte y público. |
| ✅ **Tests de entidad sencillos** | Aunque las entidades casi no tienen lógica, se comprueban sus constructores (incluidos los antiguos, que aún se usan) para que un cambio al <mark>refactorizar</mark> no rompa nada sin avisar. |
| ✅ **Java 21 y no una versión más nueva** | Lombok no funciona bien con las versiones más nuevas de Java sin configuración extra y daba errores de compilación. Con Java 21 todo compila y los 1.277 tests pasan. |
| ✅ **Origen CORS en una propiedad (<mark>CORS_ORIGINS</mark>)** | Para <mark>refactorizar</mark> el código: la dirección del frontend ya no está escrita en la clase de seguridad, así que se puede cambiar al desplegar sin tocar el código. |
| ✅ **Carpetas (paquetes) con nombres en inglés** | Otro <mark>refactorizar</mark> hecho tras la entrega: el nombre de los paquetes sigue una sola convención (<mark>caregiverprofile</mark>, <mark>servicerequest</mark>, <mark>review</mark>...) sin cambiar el comportamiento. |
| ✅ **Endpoint público de cuidadores ocupados (solo ids)** | El buscador de las familias funciona sin iniciar sesión, así que la consulta de qué cuidadores están ocupados en unas fechas también es pública. Solo devuelve números de id, sin nombres ni datos personales, y reutiliza la misma regla de cruce de fechas que el control de solapamientos al aceptar una solicitud. |
| ✅ **El administrador solo observa y modera** | Puede ver estadísticas y listados, bloquear o desbloquear cuentas y eliminar valoraciones inadecuadas. No edita ni borra solicitudes, pagos ni usuarios, y no puede hacerse pasar por otra cuenta. Así tiene los permisos justos y no puede alterar los datos de negocio de las familias y los cuidadores. |
| ✅ **Bloquear con un campo <mark>activo</mark> en vez de borrar al usuario** | Borrar un usuario arrastraría sus solicitudes, pagos y valoraciones. Con <mark>activo = false</mark> la cuenta no puede entrar, pero sus datos se conservan y se puede desbloquear después. El campo tiene valor por defecto <mark>true</mark>, así que los usuarios que ya existían siguen activos al actualizar la base de datos. |
| ✅ **Una cuenta bloqueada recibe <mark>401</mark>, igual que una contraseña incorrecta** | No se revela que la cuenta existe. Como el usuario se carga de la base de datos en cada petición, el bloqueo es inmediato aunque la persona ya tenga un token. |
| ✅ **El administrador no puede bloquearse a sí mismo** | Si lo hiciera perdería el acceso al panel y no habría nadie para desbloquearlo. El servicio lo rechaza con <mark>403</mark>. |
| ✅ **El administrador se crea con variables de entorno (<mark>AdminInitializer</mark>)** | Así no hay ninguna credencial de administrador escrita en el repositorio: si no se definen <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark>, no se crea. El rol <mark>ADMIN</mark> no se puede elegir al registrarse. |
| ✅ **Probar el arranque del administrador contra una base de datos real** | Al arrancar con las variables de administrador falló un <mark>LazyInitializationException</mark> que los tests con repositorios simulados no detectaron, porque no hay sesión de base de datos de verdad. Se arregló con <mark>@Transactional</mark> y se añadió <mark>AdminInitializerIntegrationTest</mark> con Testcontainers. |
| ✅ **JWT en lugar de Basic Auth** | Con Basic Auth las credenciales viajaban en cada petición. Ahora el login devuelve un token firmado y con caducidad, y la API no guarda sesiones. El usuario se sigue cargando de la base de datos en cada petición, así que bloquear una cuenta es inmediato. |
| ✅ **Límite de intentos por IP, con proxy de confianza** | Protege el login, el registro y la recuperación de contraseña de quien pruebe contraseñas sin parar. La IP real solo se lee de <mark>X-Forwarded-For</mark> si viene de un proxy de confianza; si no, se podría falsear la cabecera para saltarse el límite. |
| ✅ **CAPTCHA (Cloudflare Turnstile) detrás de una interfaz** | Frena a los robots en el login y el registro. Al estar detrás de una interfaz, en desarrollo y en los tests se usa una versión desactivada y no hace falta tener claves. |
| ✅ **Colaboradores opcionales detrás de una interfaz** (correo, CAPTCHA, geocodificación) | Cada uno tiene una versión desactivada para desarrollo y tests, así que la aplicación arranca y se prueba sin servicios externos. |
| ✅ **Recuperación de contraseña con token de un solo uso, guardado como hash** | Si alguien leyera la base de datos, no podría usar los tokens. La respuesta es igual exista o no el email, para no revelar qué correos están registrados. |
| ✅ **Perfil de producción sin valores por defecto para los secretos** | Si falta una clave, la aplicación no arranca. Así nunca se usan por error las claves de desarrollo. |
| ✅ **El importe lo calcula el servidor** (<mark>CalculoDeImporte</mark>) | Importe = horas × tarifa × (1 + recargo × personas extra). El cliente nunca lo manda, así que no se puede manipular. |
| ✅ **Reglas en un solo sitio** | Las transiciones de estado en <mark>EstadoSolicitud</mark> y los grupos de edad en el enum <mark>GrupoEdad</mark>, para no repetir reglas por el código. |
| ✅ **Varias personas por solicitud (hasta 5)** | Una familia puede pedir cuidado para un matrimonio o para varios hijos en una sola solicitud. Si el cuidador marcó grupos de edad, debe cubrir todos los de la solicitud. |
| ✅ **Chat por solicitud** | Solo lo ven la familia y el cuidador de esa solicitud, y los avisos por correo no llevan el contenido del mensaje. |
| ✅ **Calendario de bloques ocupados** (manual, repetido e importado de <mark>.ics</mark>) | El cuidador marca los ratos en los que no está libre, y al aceptar una solicitud se comprueba que no choque con ellos. |
| ✅ **Calendario sincronizado, en un solo sentido** | La persona cuidadora pega la dirección secreta <mark>.ics</mark> de su calendario (Google, Outlook o iCloud) y el servidor la lee solo al abrir la pantalla y cada 15 minutos. Solo se leen fechas y horas, nunca los títulos, y la dirección se guarda cifrada (AES-GCM). **No es bidireccional a propósito:** esa dirección es de solo lectura, así que la app puede leer el calendario pero nunca escribir en él. Evita pedir acceso a la cuenta de la persona (OAuth), que además exigiría la verificación de la app por Google y una política de privacidad. Consecuencias: lo que se apunta en la app no aparece en el calendario externo, un bloque sincronizado que se borra en la app vuelve a aparecer en la siguiente lectura mientras la cita siga en el calendario externo, y Google puede tardar horas en publicar los cambios en su enlace. |
| ✅ **Acompáñame es intermediaria** | Conecta familias y personas cuidadoras; quien presta el servicio es la persona cuidadora, que fija su tarifa y su disponibilidad. Los Términos, el Aviso legal y la Privacidad lo dicen sin ambigüedad. El cobro real (con una tarifa de servicio) está aparcado: la app solo simula el pago. |
| ✅ **Consentimiento explícito para los datos de salud** | Para crear una solicitud hay que mandar <mark>consentimiento: true</mark>; si no, <mark>400</mark>. Se guardan la fecha y la versión del texto aceptado (<mark>ConsentimientoDeSalud.VERSION_ACTUAL</mark>), y el front ya no tiene texto libre sobre la persona cuidada. Si cambia el texto de la casilla, hay que subir esa versión. |
| ✅ **Borrado de los datos de la persona cuidada** | Al eliminar la cuenta de una familia, <mark>AnonimizadorDeCuenta</mark> llama a <mark>SolicitudEntity.vaciarDatosDelPaciente()</mark> en todas sus solicitudes: el nombre del paciente y de cada persona pasan a «Persona cuidada», y se borran la dirección, las notas y las necesidades. Se conservan tipo de cuidado, fechas, estado y edad para el historial de la persona cuidadora. **Pendiente (gestor/abogado):** plazo máximo de conservación y tarea programada que vacíe solicitudes antiguas con la cuenta aún activa. |
| ✅ **El panel de administración no ve datos de la persona cuidada** | <mark>GET /admin/solicitudes</mark> devuelve solo id, tipo de cuidado, fecha, estado y el nombre de la familia y de la persona cuidadora. <mark>AdminSolicitudDTOResponse</mark> no tiene nombre, dirección, notas ni necesidades del paciente, y un test (<mark>AdminSolicitudDTOResponseTest</mark>) falla si alguien los añade. |
| ✅ **Derechos de acceso y cierre de sesiones** | <mark>GET /usuarios/{id}/mis-datos</mark> (<mark>ExportadorDeDatos</mark>) entrega todo lo que se guarda de la persona, sin contraseñas; <mark>POST /usuarios/{id}/cerrar-sesiones</mark> invalida los tokens anteriores con <mark>sesionesValidasDesde</mark>. Si se guarda un dato personal nuevo, hay que añadirlo también al exportador (y al anonimizador). |
| ✅ **Consultas con <mark>JOIN FETCH</mark> y <mark>@Fetch(SUBSELECT)</mark>** | Las pruebas de carga con k6 mostraron consultas N+1. Al quitarlas, la búsqueda de cuidadores pasó de 2,76 s a 241 ms y el listado de solicitudes de 23,5 s a 1,15 s. |

# ⚠️ Limitaciones conocidas

> [!WARNING]
> De forma transparente, estas son las áreas identificadas como pendientes de mejora en la versión actual.

- 💳 **Pagos simulados:** no hay pasarela de pago real. El pago se crea cuando el cuidador marca la solicitud como completada y se marca como pagado con <mark>PATCH /pagos/{id}/pagar</mark>.
- 🔐 **Sin verificación en dos pasos (2FA)** todavía.
- 📃 **Los listados no están paginados:** algunos endpoints devuelven todos los registros, y las fotos viajan como Base64 dentro de ellos. Con una familia con más de 1.600 solicitudes la respuesta llegó a cientos de MB.
- 🛡️ **Un solo administrador, creado al arrancar:** no hay pantalla para crear más administradores ni para cambiar su contraseña; se hace con las variables de entorno.
- 💶 **Los pagos solo guardan la fecha de creación, no la de cobro:** el panel no puede medir cuánto tarda una familia en pagar, y «Sin cobrar» cuenta los días desde que se creó el pago.
- 🙈 **El motivo del bloqueo no se explica:** una cuenta bloqueada recibe el mismo <mark>401</mark> que una contraseña incorrecta, así que la persona no sabe que está bloqueada.

# 🗺 Roadmap / Mejoras futuras

> [!TIP]
> Funcionalidades identificadas como **Fase 2**, fuera del alcance del MVP entregado.

- 🔐 Verificación en dos pasos (2FA)
- 📃 Paginación de los listados
- 📱 App web instalable (PWA)
- 🔄 Sincronización del calendario en el otro sentido (un enlace <mark>.ics</mark> de salida con los servicios aceptados, o sincronización en los dos sentidos con las API de los proveedores)
- 💳 Pasarela de pago real (por ejemplo Stripe en modo test)
- 📹 Videollamadas y chat en tiempo real
- 🔔 Notificaciones push
- 📄 Generación de informes en PDF
- 🖼️ Guardar las fotos de perfil como archivos en un almacenamiento externo (ahora se guardan reducidas, como texto)
- ☁️ Despliegue (imagen Docker y base de datos en la nube)
- 📝 Registro de las acciones del administrador (quién bloqueó o borró qué, y cuándo)
- 📅 Guardar la fecha de cobro de cada pago para poder analizar cuánto tarda en pagarse

---
[🏠 Volver al índice](Home)