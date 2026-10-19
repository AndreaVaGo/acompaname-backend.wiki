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
├── auth             Login / logout
├── generics         InterfaceGenericService (contrato CRUD común)
├── globals          GlobalExceptionHandler
├── payment          Pagos
├── caregiverprofile Perfiles de cuidador
├── role             Roles
├── security         SecurityConfiguration, JpaUserDetailsService
├── servicerequest   Solicitudes de servicio
├── user             Usuarios
└── review           Valoraciones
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

**Patrones y principios aplicados:**

- 📦 **DTO (Data Transfer Object):** las entidades JPA nunca se exponen directamente en la API. Cada recurso tiene su <mark>DTORequest</mark> (datos de entrada, con validación) y <mark>DTOResponse</mark> (datos de salida, sin campos sensibles como la contraseña).
- 🔄 **Mapper:** clases estáticas dedicadas a convertir entre <mark>Entity</mark> ↔ <mark>DTO</mark>, manteniendo el resto del código libre de esa lógica de transformación.
- 🧬 **Interfaces genéricas:** <mark>InterfaceGenericService&lt;Entity, DTORequest, DTOResponse&gt;</mark> centraliza la firma de los métodos CRUD comunes a las entidades, evitando duplicación de código.
- 💉 **Inyección de dependencias por constructor:** en todos los <mark>Service</mark> y <mark>Controller</mark>, así las dependencias no se pueden cambiar por error y es más fácil probarlas en los tests (en vez de usar <mark>@Autowired</mark> en el atributo).
- 🚨 **Excepciones personalizadas:** cada entidad cuenta con su propia jerarquía de excepciones (<mark>XException</mark> → <mark>XExceptionNotFound</mark>, <mark>XExceptionAccesoDenegado</mark>), capturadas de forma centralizada por un <mark>GlobalExceptionHandler</mark> (<mark>@RestControllerAdvice</mark>) que devuelve respuestas claras y con el código HTTP correcto.
- 🔒 **Encapsulación:** todos los campos de las entidades son privados, con acceso exclusivo a través de getters/setters.

---
[🏠 Volver al índice](Home)
