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
| ✅ **Java 21 y no una versión más nueva** | Lombok no funciona bien con las versiones más nuevas de Java sin configuración extra y daba errores de compilación. Con Java 21 todo compila y los 470 tests pasan. |
| ✅ **Origen CORS en una propiedad (<mark>CORS_ORIGINS</mark>)** | Para <mark>refactorizar</mark> el código: la dirección del frontend ya no está escrita en la clase de seguridad, así que se puede cambiar al desplegar sin tocar el código. |
| ✅ **Carpetas (paquetes) con nombres en inglés** | Otro <mark>refactorizar</mark> hecho tras la entrega: el nombre de los paquetes sigue una sola convención (<mark>caregiverprofile</mark>, <mark>servicerequest</mark>, <mark>review</mark>...) sin cambiar el comportamiento. |
| ✅ **Endpoint público de cuidadores ocupados (solo ids)** | El buscador de las familias funciona sin iniciar sesión, así que la consulta de qué cuidadores están ocupados en unas fechas también es pública. Solo devuelve números de id, sin nombres ni datos personales, y reutiliza la misma regla de cruce de fechas que el control de solapamientos al aceptar una solicitud. |
| ✅ **El administrador solo observa y modera** | Puede ver estadísticas y listados, bloquear o desbloquear cuentas y eliminar valoraciones inadecuadas. No edita ni borra solicitudes, pagos ni usuarios, y no puede hacerse pasar por otra cuenta. Así tiene los permisos justos y no puede alterar los datos de negocio de las familias y los cuidadores. |
| ✅ **Bloquear con un campo <mark>activo</mark> en vez de borrar al usuario** | Borrar un usuario arrastraría sus solicitudes, pagos y valoraciones. Con <mark>activo = false</mark> la cuenta no puede entrar, pero sus datos se conservan y se puede desbloquear después. El campo tiene valor por defecto <mark>true</mark>, así que los usuarios que ya existían siguen activos al actualizar la base de datos. |
| ✅ **Una cuenta bloqueada recibe <mark>401</mark>, igual que una contraseña incorrecta** | No se revela que la cuenta existe. Como Basic Auth comprueba el usuario en cada petición, el bloqueo es inmediato sin necesidad de cerrar sesiones. |
| ✅ **El administrador no puede bloquearse a sí mismo** | Si lo hiciera perdería el acceso al panel y no habría nadie para desbloquearlo. El servicio lo rechaza con <mark>403</mark>. |
| ✅ **El administrador se crea con variables de entorno (<mark>AdminInitializer</mark>)** | Así no hay ninguna credencial de administrador escrita en el repositorio: si no se definen <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark>, no se crea. El rol <mark>ADMIN</mark> no se puede elegir al registrarse. |
| ✅ **Probar el arranque del administrador contra una base de datos real** | Al arrancar con las variables de administrador falló un <mark>LazyInitializationException</mark> que los tests con repositorios simulados no detectaron, porque no hay sesión de base de datos de verdad. Se arregló con <mark>@Transactional</mark> y se añadió <mark>AdminInitializerIntegrationTest</mark> con Testcontainers. |

# ⚠️ Limitaciones conocidas

> [!WARNING]
> De forma transparente, estas son las áreas identificadas como pendientes de mejora en la versión actual.

- 🔑 **Autenticación mediante Basic Auth**, no JWT. La migración a JWT está prevista como siguiente paso.
- 🗝️ **Credenciales por defecto de desarrollo:** se pueden cambiar con variables de entorno, pero los valores por defecto siguen en <mark>application.properties</mark> y <mark>docker-compose.yml</mark>.
- 💳 **Pagos simulados:** no hay pasarela de pago real. El pago se crea cuando el cuidador marca la solicitud como completada y se marca como pagado con <mark>PATCH /pagos/{id}/pagar</mark>.
- 🪪 **Basic Auth envía las credenciales en cada petición:** es sencillo pero menos seguro que un token; por eso JWT es la siguiente mejora.
- 🚧 **Sin límite de intentos de login** (falta proteger la aplicación de quien pruebe contraseñas una y otra vez).
- 🐢 **Algunas consultas cargan todos los registros y filtran en Java** (<mark>findAll()</mark>), por ejemplo la de los cuidadores ocupados. Con pocos datos no se nota; con muchos habría que pasarlas a consultas del repositorio.
- 🕘 **Las reservas son por días completos, no por horas.** Si un cuidador tiene un servicio aceptado de 9 a 12, la aplicación lo considera ocupado todo ese día. La mejora sería añadir hora de inicio y de fin a la solicitud y que el solapamiento se compruebe también por horas.
- 🛡️ **Un solo administrador, creado al arrancar:** no hay pantalla para crear más administradores ni para cambiar su contraseña; se hace con las variables de entorno.
- 💶 **Los pagos solo guardan la fecha de creación, no la de cobro:** el panel no puede medir cuánto tarda una familia en pagar, y «Sin cobrar» cuenta los días desde que se creó el pago.
- 🙈 **El motivo del bloqueo no se explica:** una cuenta bloqueada recibe el mismo <mark>401</mark> que una contraseña incorrecta, así que la persona no sabe que está bloqueada.

# 🗺 Roadmap / Mejoras futuras

> [!TIP]
> Funcionalidades identificadas como **Fase 2**, fuera del alcance del MVP entregado.

- 🔑 Autenticación mediante JWT
- 💳 Pasarela de pago real (por ejemplo Stripe en modo test)
- 📍 Geolocalización de cuidadores en tiempo real
- 💬 Videollamadas y chat en tiempo real
- 🔔 Notificaciones push
- 📄 Generación de informes en PDF
- 🔍 Filtros de búsqueda avanzados (especialidad, tarifa, disponibilidad)
- 🖼️ Guardar las fotos de perfil como archivos en un almacenamiento externo (ahora se guardan reducidas, como texto)
- ☁️ Despliegue (imagen Docker y base de datos en la nube)
- 📝 Registro de las acciones del administrador (quién bloqueó o borró qué, y cuándo)
- 📅 Guardar la fecha de cobro de cada pago para poder analizar cuánto tarda en pagarse

---
[🏠 Volver al índice](Home)