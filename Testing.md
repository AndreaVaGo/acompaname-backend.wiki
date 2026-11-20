[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Testing

# 🧪 Testing

El proyecto cuenta con **1.192 tests** (ejecución completa del 20-11-2026, 0 fallos) que cubren la lógica de negocio, la capa de exposición HTTP, la seguridad, el panel de administración y la integración con base de datos real:

| Tipo | Qué comprueba |
|---|---|
| 🧩 Servicios (unitarios, con Mockito) | La lógica de negocio de cada módulo, incluidos los errores, la privacidad de las valoraciones y la de la dirección |
| 🌐 Controladores (MockMvc) | Códigos de estado y JSON de cada endpoint |
| 🧱 Entidades (unitarios) | Constructores, getters y setters de las seis entidades |
| 🐳 Integración (Testcontainers + seguridad) | Repositorios y consultas contra MySQL real y reglas de acceso con peticiones reales |
| 🛡️ Excepciones y seguridad (unitarios) | Códigos de error y datos del usuario que inicia sesión |
| 👑 Panel de administración | Estadísticas, avisos, moderación, bloqueo de cuentas y creación del administrador |
| 🚦 Límite de intentos y CAPTCHA | El límite por IP (con y sin proxy de confianza), el CAPTCHA activado y desactivado |
| 🔑 JWT y perfil de producción | Creación y lectura del token, cabeceras de seguridad y que producción no enseña errores internos |
| 🚀 Arranque de la aplicación | Que el contexto de Spring carga |

- 🧩 **Tests unitarios de Service** (<mark>Mockito</mark>): cada <mark>ServiceImpl</mark> está testeado de forma aislada, mockeando sus repositorios. Hay una clase para los casos normales y otra para los errores (<mark>...ErroresTest</mark>).
- 🌐 **Tests de Controller** (<mark>MockMvc</mark> + <mark>@WebMvcTest</mark>): verifican que cada endpoint responde con el código de estado y el cuerpo JSON esperados.
- 🧱 **Tests de entidad:** <mark>RoleEntityTest</mark>, <mark>UsuarioEntityTest</mark>, <mark>PerfilCuidadorEntityTest</mark>, <mark>SolicitudEntityTest</mark>, <mark>PagoEntityTest</mark> y <mark>ValoracionEntityTest</mark>. Son tests sencillos, sin Spring ni base de datos, que comprueban que cada constructor, getter y setter guarda y devuelve los datos bien (incluidos los constructores antiguos del perfil de cuidador y de la solicitud).
- 🐳 **Tests de integración** (<mark>Testcontainers</mark>): <mark>UsuarioRepositoryIntegrationTest</mark>, <mark>PerfilCuidadorRepositoryIntegrationTest</mark>, <mark>ValoracionRepositoryIntegrationTest</mark>, <mark>SecurityIntegrationTest</mark>, <mark>SecurityValoracionesPublicasTest</mark>, <mark>SecurityCuidadoresOcupadosTest</mark> y <mark>SecurityCorsTest</mark> (comprueba que el frontend permitido pasa la comprobación previa de CORS y que otro origen se rechaza con 403) se ejecutan contra un MySQL real que Testcontainers arranca en un contenedor de Docker solo mientras dura el test. El de perfiles guarda una foto de 100.000 caracteres para comprobar que la base de datos la guarda entera, y el de seguridad comprueba las reglas de acceso con peticiones reales.
- 🛡️ **Tests de excepciones y seguridad:** <mark>GlobalExceptionHandlerTest</mark> comprueba que cada error devuelve su código (<mark>400</mark>, <mark>403</mark>, <mark>404</mark>, <mark>409</mark> o <mark>500</mark>) y su mensaje, <mark>ExceptionsConCausaTest</mark> prueba los constructores de todas las excepciones y <mark>SecurityUserTest</mark> comprueba cómo se leen los datos y los roles del usuario que inicia sesión.

```bash
./mvnw test
```

![Resultado de los tests del backend](https://github.com/AndreaVaGo/acompaname-backend/blob/main/docs/screenshots/tests-backend.png?raw=true)

## 👑 Tests del panel de administración

El panel tiene tests en todas las capas:

- 🧩 **Servicio (Mockito):** <mark>AdminServiceImplTest</mark> (estadísticas), <mark>AdminServiceImplAvisosTest</mark>, <mark>AdminServiceImplUsuariosTest</mark> (bloquear y desbloquear, incluido que el administrador no puede bloquearse a sí mismo) y <mark>AdminServiceImplValoracionesTest</mark> (borrar valoraciones).
- 🌐 **Controlador (MockMvc):** <mark>AdminControllerTest</mark> comprueba el código de estado y el JSON de los ocho endpoints.
- 💶 **Pagos:** <mark>AdminPagosServiceImplTest</mark> (Mockito: totales, porcentajes, meses sin pagos a cero y ranking de cuidadores), <mark>AdminPagosControllerTest</mark> (los dos endpoints y el filtro por estado) y <mark>AdminPagosIntegrationTest</mark> (las consultas contra MySQL real). <mark>SecurityAdminTest</mark> comprueba además que los dos endpoints de pagos solo los ve el administrador.
- 🐳 **Consultas contra MySQL real (Testcontainers):** <mark>AdminConsultasIntegrationTest</mark>, <mark>AdminAvisosIntegrationTest</mark>, <mark>AdminSolicitudesIntegrationTest</mark> y <mark>AdminValoracionesIntegrationTest</mark>. Con una base de datos de verdad se comprueba que las consultas de recuento, ingresos y medias devuelven los números correctos.
- 🔒 **Seguridad:** <mark>SecurityAdminTest</mark> comprueba con peticiones reales que <mark>/admin/**</mark> responde <mark>401</mark> sin iniciar sesión, <mark>403</mark> a una familia o a un cuidador y <mark>200</mark> al administrador, y que una cuenta bloqueada no puede entrar.
- 🚀 **Creación del administrador:** <mark>AdminInitializerTest</mark> (con repositorios simulados) y <mark>AdminInitializerIntegrationTest</mark> (con MySQL real).

> [!IMPORTANT]
> **Lección aprendida:** al arrancar la aplicación con las variables de administrador, <mark>AdminInitializer</mark> fallaba con un <mark>LazyInitializationException</mark>, y los tests con repositorios simulados **no lo detectaron** porque no hay sesión de base de datos de verdad. Se arregló con <mark>@Transactional</mark> y se añadió <mark>AdminInitializerIntegrationTest</mark>, que prueba la creación del administrador contra MySQL real y habría fallado antes del arreglo. Por eso, para lo que depende de la base de datos, no basta con los mocks.

## Cobertura

La cobertura se mide con **JaCoCo**. Al ejecutar <mark>./mvnw test</mark> se genera el informe en <mark>target/site/jacoco/index.html</mark>. El resultado actual (medido el 20-11-2026) es de un **97 % de instrucciones** y un **95 % de ramas**, por encima del 70 % mínimo que se pedía.

![Cobertura de los tests del backend](https://github.com/AndreaVaGo/acompaname-backend/blob/main/docs/screenshots/cobertura-backend.png?raw=true)

## 🆕 Tests de las funciones añadidas después de la primera entrega

- 🔑 **JWT:** <mark>JwtServiceTest</mark>, <mark>JwtUsuarioConverterTest</mark>, <mark>JwtConfigurationTest</mark> y <mark>SecurityJwtIntegrationTest</mark> (con peticiones reales: token válido, caducado, manipulado y de una cuenta bloqueada).
- 🚦 **Límite de intentos:** <mark>LimitadorDePeticionesTest</mark> y cuatro tests de integración (<mark>SecurityLimiteIntegrationTest</mark>, <mark>SecurityLimiteCabeceraFalsaIntegrationTest</mark>, <mark>SecurityLimiteIpRealProxyIntegrationTest</mark> y <mark>SecurityLimiteProxyNoConfiableIntegrationTest</mark>) que comprueban que la cabecera <mark>X-Forwarded-For</mark> solo se acepta si viene de un proxy de confianza.
- 🤖 **CAPTCHA:** <mark>VerificadorTurnstileTest</mark>, <mark>VerificadorCaptchaDesactivadoTest</mark> y <mark>CaptchaActivadoIntegrationTest</mark>.
- 🏭 **Producción y cabeceras:** <mark>ConfiguracionProduccionTest</mark>, <mark>ErroresProduccionIntegrationTest</mark>, <mark>SecurityCabecerasTest</mark> y <mark>PasswordNoSeMuestraTest</mark> (la contraseña nunca sale en una respuesta).
- 🔁 **Recuperación de contraseña:** servicio, controlador, repositorio, <mark>CodificadorDeTokensTest</mark> (el token se guarda como *hash*) y dos tests de integración, uno de ellos para el límite de peticiones.
- 💬 **Chat:** servicio, controlador, mapper, repositorio contra MySQL real y los avisos por correo (<mark>AvisosDeChatTest</mark>).
- 🗓️ **Bloques ocupados del calendario:** servicio, controlador, mapper, repositorio, seguridad, y los tres modos de alta (manual, repetir e importar un archivo <mark>.ics</mark> con <mark>LectorDeCalendarioTest</mark>).
- 👨‍👩‍👧 **Varias personas por solicitud:** <mark>PersonasDeSolicitudTest</mark>, los grupos de edad (<mark>SolicitudServiceImplGrupoEdadTest</mark>, <mark>SolicitudServiceImplGruposAtendidosTest</mark>), el cálculo por horas y recargo (<mark>SolicitudServiceImplHorasTest</mark>) y su integración con MySQL.
- 📍 **Búsqueda por cercanía:** <mark>DistanciaTest</mark>, <mark>GeocodificadorNominatimTest</mark>, <mark>CercaniaServiceImplTest</mark> y <mark>CercaniaControllerTest</mark>.
- 💡 **Sugerencias:** servicio, controlador (también el del administrador), mapper, repositorio y seguridad.
- 📧 **Correo:** envío por SMTP, envío solo al log (desarrollo) y la configuración según el perfil.

## ⚙️ Cómo se ejecutan

Ejecutar todo es lento porque algunos tests arrancan MySQL con Docker. Mientras se desarrolla se puede lanzar un grupo o un solo test:

```bash
./mvnw test -Dtest='Solicitud*Test'
./mvnw test -Dtest=SolicitudServiceImplHorasTest
```

Los tests de integración comparten **dos contenedores MySQL** (uno para los repositorios y otro para la aplicación completa, en <mark>src/test/java/.../support</mark>), así que Docker solo arranca dos bases de datos por ejecución.

## 📈 Pruebas de carga

La carpeta <mark>load-tests/</mark> tiene scripts de **k6** (búsqueda pública de cuidadores, login y crear, listar y borrar solicitudes). Se ejecutan **solo en local**, nunca contra una web publicada. Resultados en un portátil de desarrollo, con hasta 100 usuarios virtuales y 0 % de errores:

| Escenario | Antes | Después | Arreglo |
|---|---|---|---|
| Búsqueda de cuidadores (p95) | 2,76 s | 241 ms | Se cambiaron las consultas N+1 por <mark>JOIN FETCH</mark> y consultas agrupadas |
| Crear, listar y borrar solicitudes (p95) | 23,5 s | 1,15 s | Se quitó el N+1; las personas de cada solicitud se cargan con <mark>@Fetch(SUBSELECT)</mark> |
| Login | — | unos 30 por segundo | No es un fallo: BCrypt es lento a propósito |

> [!NOTE]
> Para la prueba hay que subir <mark>RATE_LIMIT_MAX_REQUESTS</mark>, porque el límite del login (5 por minuto por IP) cortaría la carga a propósito. Después se vuelve a dejar como estaba.

Además de los casos normales, hay tests pensados para los **casos límite y de seguridad**:

- 🔎 **404:** pedir, editar o borrar algo que no existe (pagos, solicitudes, usuarios, perfiles y valoraciones).
- 🚫 **403:** que un usuario no pueda ver, editar ni borrar las solicitudes, el perfil, los datos o las valoraciones de otra persona (el listado de valoraciones solo devuelve las del propio usuario), ni que un cuidador pueda crear, cambiar, borrar o pagar el pago de su solicitud. Se comprueba también que en esos casos no se guarda ni se borra nada. Y que solo el administrador entra en <mark>/admin/**</mark>.
- ⚔️ **409:** registrar dos veces el mismo email, aceptar una solicitud que se cruza con otra ya aceptada del mismo cuidador, crear un segundo pago de la misma solicitud, crear el pago de una solicitud que todavía no está completada o tocar un pago que ya no está pendiente.
- ⚠️ **400:** enviar un pago sin importe o sin solicitud, una fecha de fin anterior a la de inicio, un parámetro de la URL con formato incorrecto o un JSON mal formado.
- 🔒 **401:** llamar sin iniciar sesión a rutas privadas (pagos, solicitudes, <mark>mi-perfil</mark>, administración) o iniciar sesión con una cuenta bloqueada. El listado y el perfil público de los cuidadores, y la consulta de cuidadores ocupados, sí se pueden ver sin cuenta.
- 💳 **Pago automático:** al completar una solicitud se crea el pago pendiente con la tarifa del cuidador (una sola vez, aunque se complete dos veces); al aceptarla o rechazarla no se crea ninguno. Se prueba con Mockito y también con el servicio real contra MySQL (<mark>SolicitudServiceImplPagoIntegrationTest</mark>).
- 📅 **Cuidadores ocupados:** solo cuentan las solicitudes aceptadas del mismo cuidador cuyas fechas se cruzan con las pedidas; sin fecha de fin se cuenta un solo día.

> [!TIP]
> Al escribir estos tests encontré varios fallos reales y los arreglé: un pago que no existía devolvía error 500 en vez de 404, cualquier usuario podía editar o borrar la valoración de otra persona, y las solicitudes no generaban su pago. Además, los errores no controlados ahora se escriben en el log para poder saber qué ha pasado.

---
[🏠 Volver al índice](Home)