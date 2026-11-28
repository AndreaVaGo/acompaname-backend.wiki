[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Arquitectura y patrones

# 🏗 Arquitectura y patrones de diseño

El backend sigue una **arquitectura en capas** (MVC) clásica de Spring Boot, aplicando principios SOLID y buenas prácticas de diseño orientado a objetos:

```
Cliente (HTTP)
      │
      ▼
 Controller   ──►  recibe la petición, valida el DTO de entrada, delega en el Service
      │
      ▼
   Service    ──►  contiene la lógica de negocio; interfaz + implementación
      │
      ▼
  Repository  ──►  acceso a datos (Spring Data JPA)
      │
      ▼
   Entity     ──►  representación de las tablas en base de datos
```

Un paquete por funcionalidad:

```
dev.andrea.acompaname_backend
├── admin            Panel de administración (estadísticas, moderación, análisis de pagos)
├── auth             Login (devuelve el token JWT)
├── captcha          Verificación del CAPTCHA (Cloudflare Turnstile)
├── caregiverprofile Perfiles de cuidador y validación de la foto
├── chat             Mensajes de cada solicitud
├── devdata          Datos de ejemplo (solo con el perfil dev)
├── generics         InterfaceGenericService (contrato CRUD común)
├── geolocation      Búsqueda por cercanía (geocodificación y distancias)
├── globals          GlobalExceptionHandler y enums compartidos (GrupoEdad...)
├── mail             Envío de correos (SMTP o solo al log)
├── passwordreset    Recuperar contraseña con token de un solo uso
├── payment          Pagos y cálculo del importe
├── review           Valoraciones
├── role             Roles
├── schedule         Bloques ocupados del cuidador (manual, repetir, importar .ics, sincronizar un calendario externo en un solo sentido)
├── security         SecurityConfiguration, JWT, límite de intentos, JpaUserDetailsService
├── servicerequest   Solicitudes de servicio, estados y personas a cuidar
├── suggestion       Sugerencias de los usuarios
└── user             Usuarios (y AdminInitializer, que crea el administrador)
```

Ejemplo del módulo de solicitudes, que sigue el mismo esquema que el resto:

```mermaid
classDiagram
    class SolicitudController {
        +index() List~SolicitudDTOResponse~
        +getById(id) SolicitudDTOResponse
        +getMisSolicitudes() List~SolicitudDTOResponse~
        +getCuidadoresOcupados(inicio, fin) List~Long~
        +store(dto) ResponseEntity
        +update(id, dto) ResponseEntity
        +cambiarEstado(id, dto) ResponseEntity
        +delete(id) ResponseEntity
    }
    class SolicitudService {
        <<interface>>
        +cambiarEstado(id, estado) SolicitudDTOResponse
        +getMisSolicitudes() List~SolicitudDTOResponse~
        +getCuidadoresOcupados(inicio, fin) List~Long~
    }
    class InterfaceGenericService {
        <<interface>>
        +getEntities()
        +getById(id)
        +storeEntity(dto)
        +update(id, dto)
        +deleteById(id)
    }
    class SolicitudServiceImpl {
        -SolicitudRepository repository
        -UsuarioRepository usuarioRepository
        -PerfilCuidadorRepository perfilCuidadorRepository
        -PagoRepository pagoRepository
        -verificarPropietario(solicitud)
        -verificarCuidador(solicitud)
        -verificarSolapamiento(solicitud)
    }
    class SolicitudMapper {
        +toEntity(dto, familia, cuidador) SolicitudEntity
        +toDTO(entity) SolicitudDTOResponse
    }
    class SolicitudRepository {
        <<interface>>
    }
    class PagoRepository {
        <<interface>>
    }
    class JpaRepository {
        <<interface>>
    }
    class SolicitudEntity
    class SolicitudDTORequest
    class SolicitudDTOResponse
    class CambiarEstadoDTO
    class SolicitudExceptionNotFound
    class SolicitudExceptionAccesoDenegado

    SolicitudController --> SolicitudService
    SolicitudController ..> SolicitudDTORequest
    SolicitudController ..> CambiarEstadoDTO
    SolicitudService --|> InterfaceGenericService
    SolicitudServiceImpl ..|> SolicitudService
    SolicitudServiceImpl --> SolicitudRepository
    SolicitudServiceImpl --> PagoRepository
    SolicitudServiceImpl --> SolicitudMapper
    SolicitudServiceImpl ..> SolicitudExceptionNotFound
    SolicitudServiceImpl ..> SolicitudExceptionAccesoDenegado
    SolicitudMapper ..> SolicitudDTOResponse
    SolicitudRepository --|> JpaRepository
    SolicitudRepository --> SolicitudEntity
```

## 🛡 Módulo de administración

El paquete <mark>admin</mark> sigue el mismo esquema de capas, con una diferencia: **no es un CRUD de una entidad**, sino una vista de consulta y moderación sobre varias. Por eso su servicio no hereda de <mark>InterfaceGenericService</mark> y no tiene entidad propia: lee de los repositorios de los demás módulos.

```mermaid
classDiagram
    class AdminController {
        +estadisticas() EstadisticasDTOResponse
        +avisos() AvisosDTOResponse
        +mejoresCuidadores() List~CuidadorValoradoDTOResponse~
        +ultimasValoraciones() List~AdminValoracionDTOResponse~
        +borrarValoracion(id)
        +usuarios() List~AdminUsuarioDTOResponse~
        +cambiarActivo(id, dto) AdminUsuarioDTOResponse
        +solicitudes(estado) List~AdminSolicitudDTOResponse~
    }
    class AdminService {
        <<interface>>
    }
    class AdminServiceImpl {
        -UsuarioRepository usuarioRepository
        -PerfilCuidadorRepository perfilCuidadorRepository
        -SolicitudRepository solicitudRepository
        -PagoRepository pagoRepository
        -ValoracionRepository valoracionRepository
    }
    class AdminActivoDTORequest
    class EstadisticasDTOResponse
    class AdminUsuarioDTOResponse
    class AdminSolicitudDTOResponse
    class AdminValoracionDTOResponse
    class AdminInitializer {
        +run()
    }
    class UsuarioRepository {
        <<interface>>
    }
    class RoleRepository {
        <<interface>>
    }

    AdminController --> AdminService
    AdminController ..> AdminActivoDTORequest
    AdminServiceImpl ..|> AdminService
    AdminServiceImpl ..> EstadisticasDTOResponse
    AdminServiceImpl ..> AdminUsuarioDTOResponse
    AdminServiceImpl ..> AdminSolicitudDTOResponse
    AdminServiceImpl ..> AdminValoracionDTOResponse
    AdminInitializer --> UsuarioRepository
    AdminInitializer --> RoleRepository
```

- 📊 **Solo DTOs de salida:** el servicio convierte los datos a DTOs propios (<mark>AdminUsuarioDTOResponse</mark>, etc.) y nunca devuelve entidades; la contraseña no sale en ninguno.
- 💶 **Pagos en su propio controlador y servicio:** <mark>AdminPagosController</mark> y <mark>AdminPagosServiceImpl</mark> (en el mismo paquete <mark>admin</mark>) para no engordar <mark>AdminServiceImpl</mark>. El servicio pide a <mark>PagoRepository</mark> dos consultas ordenadas y calcula los totales, los porcentajes, los últimos seis meses y el ranking de cuidadores. Devuelve <mark>AdminPagosResumenDTOResponse</mark> (resumen) y <mark>AdminPagoDTOResponse</mark> (detalle), y no escribe nada.
- ✍️ **Dos únicas escrituras:** cambiar el campo <mark>activo</mark> de un usuario y borrar una valoración. Ambas llevan <mark>@Transactional</mark>. Todo lo demás son consultas.
- 🚀 **<mark>AdminInitializer</mark>:** un <mark>CommandLineRunner</mark> que se ejecuta al arrancar (después de <mark>RoleInitializer</mark>) y crea el administrador solo si existen las variables <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark>.

**Patrones y principios aplicados:**

- 📦 **DTO (Data Transfer Object):** las entidades JPA nunca se exponen directamente en la API. Cada recurso tiene su <mark>DTORequest</mark> (datos de entrada, con validación) y <mark>DTOResponse</mark> (datos de salida, sin campos sensibles como la contraseña).
- 🔄 **Mapper:** clases estáticas dedicadas a convertir entre <mark>Entity</mark> ↔ <mark>DTO</mark>, manteniendo el resto del código libre de esa lógica de transformación.
- 🧬 **Interfaces genéricas:** <mark>InterfaceGenericService&lt;Entity, DTORequest, DTOResponse&gt;</mark> centraliza la firma de los métodos CRUD comunes a las entidades, evitando duplicación de código.
- 💉 **Inyección de dependencias por constructor:** en todos los <mark>Service</mark> y <mark>Controller</mark>, así las dependencias no se pueden cambiar por error y es más fácil probarlas en los tests (en vez de usar <mark>@Autowired</mark> en el atributo).
- 🚨 **Excepciones personalizadas:** cada entidad cuenta con su propia jerarquía de excepciones (<mark>XException</mark> → <mark>XExceptionNotFound</mark>, <mark>XExceptionAccesoDenegado</mark>), capturadas de forma centralizada por un <mark>GlobalExceptionHandler</mark> (<mark>@RestControllerAdvice</mark>) que devuelve respuestas claras y con el código HTTP correcto.
- 🔌 **Colaboradores opcionales detrás de una interfaz:** el correo, el CAPTCHA y la geocodificación tienen una interfaz y dos implementaciones (la real y una desactivada o que solo escribe en el log). En desarrollo y en los tests no hacen falta claves ni servicios externos, y si el servicio externo falla, la aplicación no se cae.
- 📏 **Cada regla en un solo sitio:** las transiciones de estado de una solicitud están en <mark>EstadoSolicitud</mark>, los grupos de edad en <mark>GrupoEdad</mark> y el importe en <mark>CalculoDeImporte</mark>, para no repetir reglas por el código.
- 🔑 **Seguridad sin sesión (JWT):** <mark>JwtConfiguration</mark> define cómo se firman y se comprueban los tokens, y <mark>JwtService</mark> los crea al hacer login. Spring Security valida el token de cada petición (<mark>oauth2ResourceServer</mark>) y <mark>JwtUsuarioConverter</mark> lo convierte en el usuario cargándolo de la base de datos, así que una cuenta bloqueada deja de funcionar al instante.
- 🔒 **Encapsulación:** todos los campos de las entidades son privados, con acceso exclusivo a través de getters/setters.

---
[🏠 Volver al índice](Home)
