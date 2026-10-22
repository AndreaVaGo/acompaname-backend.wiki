[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Modelo de datos

# 🗄 Modelo de datos

El sistema gira en torno a **seis entidades principales**:

| Entidad | Descripción |
|---|---|
| 👤 <mark>UsuarioEntity</mark> | Usuario del sistema (familia, cuidador o administrador). Relación <mark>@ManyToMany</mark> con <mark>RoleEntity</mark>. Tiene el campo <mark>activo</mark>: si es <mark>false</mark>, la cuenta está bloqueada y no puede iniciar sesión. |
| 🎭 <mark>RoleEntity</mark> | Rol del usuario (<mark>FAMILIA</mark> / <mark>CUIDADOR</mark> / <mark>ADMIN</mark>). |
| 🧑‍⚕️ <mark>PerfilCuidadorEntity</mark> | Perfil profesional de un cuidador, con su foto guardada como texto. Relación <mark>@OneToOne</mark> con <mark>UsuarioEntity</mark>. |
| 📋 <mark>SolicitudEntity</mark> | Solicitud de servicio de una familia a un cuidador. Relaciones <mark>@ManyToOne</mark> con <mark>UsuarioEntity</mark> (familia) y <mark>PerfilCuidadorEntity</mark> (cuidador). |
| ⭐ <mark>ValoracionEntity</mark> | Valoración de una solicitud completada. Relación <mark>@OneToOne</mark> con <mark>SolicitudEntity</mark>. |
| 💳 <mark>PagoEntity</mark> | Pago de una solicitud (<mark>PENDIENTE</mark>, <mark>COMPLETADO</mark>, <mark>CANCELADO</mark>). Relación <mark>@OneToOne</mark> con <mark>SolicitudEntity</mark>. |

> [!NOTE]
> El panel de administración **no añade tablas nuevas**. Solo hay dos cambios en el modelo: el campo <mark>activo</mark> de <mark>UsuarioEntity</mark> (por defecto <mark>true</mark>, así los usuarios que ya existían quedan activos al actualizar la base de datos) y el rol <mark>ADMIN</mark> en la tabla <mark>roles</mark>. Las estadísticas se calculan con consultas sobre las tablas que ya existían.

## Diagrama Entidad-Relación

```mermaid
erDiagram
    SOLICITUD ||--o| PAGO : solicitud
    USUARIO ||--o| PERFILCUIDADOR : usuario
    USUARIO ||--o{ SOLICITUD : familia
    PERFILCUIDADOR ||--o{ SOLICITUD : cuidador
    USUARIO }o--o{ ROLE : roles
    SOLICITUD ||--o| VALORACION : solicitud

    PAGO {
        Long id PK
        BigDecimal importe
        String estado
        LocalDate fecha
        Long solicitud_id FK
    }
    PERFILCUIDADOR {
        Long id PK
        String especialidad
        Integer anosExperiencia
        BigDecimal tarifaHora
        String bio
        boolean tieneVehiculo
        boolean disponibleAhora
        Long usuario_id FK
        String foto
        String tipoCuidado
        String servicios
        String sexo
        String ciudad
    }
    ROLE {
        Long id PK
        String name
    }
    SOLICITUD {
        Long id PK
        String tipoCuidado
        String nombrePaciente
        String notas
        Integer edadPaciente
        LocalDate fechaCuidado
        LocalDate fechaFin
        String estado
        Long familia_id FK
        Long cuidador_id FK
        String necesidades
        String direccion
        LocalDateTime fechaCreacion
        LocalDateTime fechaAceptacion
    }
    USUARIO {
        Long id PK
        String nombre
        String email
        String telefono
        String password
        boolean activo
    }
    VALORACION {
        Long id PK
        String comentario
        Integer puntuacion
        LocalDate fecha
        Long solicitud_id FK
    }
```

## Diagrama de clases

```mermaid
classDiagram
    class PagoEntity {
        -Long id
        -BigDecimal importe
        -EstadoPago estado
        -LocalDate fecha
        -SolicitudEntity solicitud
    }
    class PerfilCuidadorEntity {
        -Long id
        -String especialidad
        -Integer anosExperiencia
        -BigDecimal tarifaHora
        -String bio
        -boolean tieneVehiculo
        -boolean disponibleAhora
        -UsuarioEntity usuario
        -String foto
        -String tipoCuidado
        -String servicios
        -String sexo
        -String ciudad
    }
    class RoleEntity {
        -Long id
        -String name
        -Set~UsuarioEntity~ users
    }
    class SolicitudEntity {
        -Long id
        -String tipoCuidado
        -String nombrePaciente
        -String notas
        -Integer edadPaciente
        -LocalDate fechaCuidado
        -LocalDate fechaFin
        -EstadoSolicitud estado
        -UsuarioEntity familia
        -PerfilCuidadorEntity cuidador
        -String necesidades
        -String direccion
        -LocalDateTime fechaCreacion
        -LocalDateTime fechaAceptacion
    }
    class UsuarioEntity {
        -Long id
        -String nombre
        -String email
        -String telefono
        -String password
        -boolean activo
        -Set~RoleEntity~ roles
    }
    class ValoracionEntity {
        -Long id
        -String comentario
        -Integer puntuacion
        -LocalDate fecha
        -SolicitudEntity solicitud
    }
    class EstadoPago {
        <<enumeration>>
        PENDIENTE
        COMPLETADO
        CANCELADO
    }
    class EstadoSolicitud {
        <<enumeration>>
        PENDIENTE
        ACEPTADA
        RECHAZADA
        COMPLETADA
    }

    PagoEntity --> EstadoPago
    SolicitudEntity "1" -- "0..1" PagoEntity : solicitud
    UsuarioEntity "1" -- "0..1" PerfilCuidadorEntity : usuario
    SolicitudEntity --> EstadoSolicitud
    UsuarioEntity "1" -- "0..*" SolicitudEntity : familia
    PerfilCuidadorEntity "1" -- "0..*" SolicitudEntity : cuidador
    UsuarioEntity "0..*" -- "0..*" RoleEntity : roles
    SolicitudEntity "1" -- "0..1" ValoracionEntity : solicitud
```

> [!TIP]
> Estos dos diagramas se generan a partir de las entidades con un script: <mark>node docs/tools/generar-diagramas.js</mark>. Así se pueden rehacer cuando cambie el modelo, sin dibujarlos a mano.

---
[🏠 Volver al índice](Home)