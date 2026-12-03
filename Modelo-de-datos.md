[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Modelo de datos

# 🗄 Modelo de datos

El sistema gira en torno a **diez entidades**. Las seis primeras son el núcleo del negocio y las otras cuatro se añadieron después:

| Entidad | Descripción |
|---|---|
| 👤 <mark>UsuarioEntity</mark> | Usuario del sistema (familia, cuidador o administrador). Relación <mark>@ManyToMany</mark> con <mark>RoleEntity</mark>. Tiene el campo <mark>activo</mark>: si es <mark>false</mark>, la cuenta está bloqueada y no puede iniciar sesión. |
| 🎭 <mark>RoleEntity</mark> | Rol del usuario (<mark>FAMILIA</mark> / <mark>CUIDADOR</mark> / <mark>ADMIN</mark>). |
| 🧑‍⚕️ <mark>PerfilCuidadorEntity</mark> | Perfil profesional de un cuidador, con su foto guardada como texto. Relación <mark>@OneToOne</mark> con <mark>UsuarioEntity</mark>. |
| 📋 <mark>SolicitudEntity</mark> | Solicitud de servicio de una familia a un cuidador. Relaciones <mark>@ManyToOne</mark> con <mark>UsuarioEntity</mark> (familia) y <mark>PerfilCuidadorEntity</mark> (cuidador). Guarda también cuándo dio la familia su consentimiento (<mark>fechaConsentimiento</mark>) y la versión del texto que aceptó (<mark>versionConsentimiento</mark>); las solicitudes anteriores a la casilla tienen estos campos vacíos. |
| ⭐ <mark>ValoracionEntity</mark> | Valoración de una solicitud completada. Relación <mark>@OneToOne</mark> con <mark>SolicitudEntity</mark>. |
| 💳 <mark>PagoEntity</mark> | Pago de una solicitud (<mark>PENDIENTE</mark>, <mark>COMPLETADO</mark>, <mark>CANCELADO</mark>). Relación <mark>@OneToOne</mark> con <mark>SolicitudEntity</mark>. |
| 💬 <mark>MensajeEntity</mark> | Mensaje del chat de una solicitud. Relación <mark>@ManyToOne</mark> con <mark>SolicitudEntity</mark> y con <mark>UsuarioEntity</mark> (quien lo envía). Guarda el texto (hasta 1.000 caracteres), la fecha y si se ha leído. |
| 🗓️ <mark>BloqueOcupadoEntity</mark> | Rato en el que un cuidador no está libre (fecha, hora de inicio, hora de fin y motivo). Relación <mark>@ManyToOne</mark> con <mark>PerfilCuidadorEntity</mark>. |
| 💡 <mark>SugerenciaEntity</mark> | Sugerencia que envía un usuario (texto de hasta 1.000 caracteres y fecha). Relación <mark>@ManyToOne</mark> con <mark>UsuarioEntity</mark>. |
| 🔁 <mark>PasswordResetTokenEntity</mark> | Token para recuperar la contraseña. Guarda solo el *hash* del token (nunca el token), su fecha de caducidad y el usuario al que pertenece. |

> [!NOTE]
> **Varias personas por solicitud:** las personas a cuidar no son una entidad aparte. Son una colección incrustada (<mark>PersonaCuidada</mark>: nombre, edad y grupo de edad) que se guarda en la tabla <mark>solicitud_personas</mark>, de 1 a 5 por solicitud. Los campos <mark>nombrePaciente</mark>, <mark>edadPaciente</mark> y <mark>grupoEdad</mark> de la solicitud se conservan para las solicitudes antiguas, de una sola persona. La solicitud guarda además la hora de inicio y de fin del servicio, de donde sale el importe.

> [!NOTE]
> El panel de administración **no añade tablas propias**. Solo hay dos cambios en el modelo: el campo <mark>activo</mark> de <mark>UsuarioEntity</mark> (por defecto <mark>true</mark>, así los usuarios que ya existían quedan activos al actualizar la base de datos) y el rol <mark>ADMIN</mark> en la tabla <mark>roles</mark>. Las estadísticas se calculan con consultas sobre las tablas que ya existían.

## Diagrama Entidad-Relación

```mermaid
erDiagram
    USUARIO ||--o| PERFILCUIDADOR : usuario
    SOLICITUD ||--o{ MENSAJE : solicitud
    USUARIO ||--o{ MENSAJE : emisor
    USUARIO ||--o{ PASSWORDRESETTOKEN : usuario
    SOLICITUD ||--o| PAGO : solicitud
    SOLICITUD ||--o| VALORACION : solicitud
    PERFILCUIDADOR ||--o{ BLOQUEOCUPADO : cuidador
    USUARIO ||--o{ SOLICITUD : familia
    PERFILCUIDADOR ||--o{ SOLICITUD : cuidador
    USUARIO ||--o{ SUGERENCIA : usuario
    USUARIO }o--o{ ROLE : roles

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
        String gruposEdad
        String titulaciones
        String otrasTitulaciones
        Integer recargoPersonaExtra
    }
    MENSAJE {
        Long id PK
        Long solicitud_id FK
        Long emisor_id FK
        String texto
        LocalDateTime fecha
        boolean leido
    }
    PASSWORDRESETTOKEN {
        Long id PK
        String tokenHash
        Long usuario_id FK
        LocalDateTime expiraEn
    }
    PAGO {
        Long id PK
        BigDecimal importe
        String estado
        LocalDate fecha
        Long solicitud_id FK
    }
    VALORACION {
        Long id PK
        String comentario
        Integer puntuacion
        LocalDate fecha
        Long solicitud_id FK
    }
    ROLE {
        Long id PK
        String name
    }
    BLOQUEOCUPADO {
        Long id PK
        Long cuidador_id FK
        LocalDate fecha
        LocalTime horaInicio
        LocalTime horaFin
        String motivo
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
        GrupoEdad grupoEdad
        LocalTime horaInicio
        LocalTime horaFin
        List<PersonaCuidada> personas
    }
    SUGERENCIA {
        Long id PK
        String texto
        LocalDateTime fecha
        Long usuario_id FK
    }
    USUARIO {
        Long id PK
        String nombre
        String email
        String telefono
        String password
        boolean activo
    }
```

## Diagrama de clases

```mermaid
classDiagram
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
        -String gruposEdad
        -String titulaciones
        -String otrasTitulaciones
        -Integer recargoPersonaExtra
    }
    class MensajeEntity {
        -Long id
        -SolicitudEntity solicitud
        -UsuarioEntity emisor
        -String texto
        -LocalDateTime fecha
        -boolean leido
    }
    class PasswordResetTokenEntity {
        -Long id
        -String tokenHash
        -UsuarioEntity usuario
        -LocalDateTime expiraEn
    }
    class PagoEntity {
        -Long id
        -BigDecimal importe
        -EstadoPago estado
        -LocalDate fecha
        -SolicitudEntity solicitud
    }
    class ValoracionEntity {
        -Long id
        -String comentario
        -Integer puntuacion
        -LocalDate fecha
        -SolicitudEntity solicitud
    }
    class RoleEntity {
        -Long id
        -String name
        -Set~UsuarioEntity~ users
    }
    class BloqueOcupadoEntity {
        -Long id
        -PerfilCuidadorEntity cuidador
        -LocalDate fecha
        -LocalTime horaInicio
        -LocalTime horaFin
        -String motivo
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
        -GrupoEdad grupoEdad
        -LocalTime horaInicio
        -LocalTime horaFin
        -List~PersonaCuidada~ personas
    }
    class SugerenciaEntity {
        -Long id
        -String texto
        -LocalDateTime fecha
        -UsuarioEntity usuario
    }
    class UsuarioEntity {
        -Long id
        -String nombre
        -String email
        -String telefono
        -String password
        -Set~RoleEntity~ roles
        -boolean activo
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
        public boolean puedePasarA(EstadoSolicitud nuevoEstado) {
        return switch (this) {
            case PENDIENTE -> nuevoEstado == ACEPTADA || nuevoEstado == RECHAZADA
        case ACEPTADA -> nuevoEstado == COMPLETADA
        case RECHAZADA
        COMPLETADA -> false
    }

    UsuarioEntity "1" -- "0..1" PerfilCuidadorEntity : usuario
    SolicitudEntity "1" -- "0..*" MensajeEntity : solicitud
    UsuarioEntity "1" -- "0..*" MensajeEntity : emisor
    UsuarioEntity "1" -- "0..*" PasswordResetTokenEntity : usuario
    PagoEntity --> EstadoPago
    SolicitudEntity "1" -- "0..1" PagoEntity : solicitud
    SolicitudEntity "1" -- "0..1" ValoracionEntity : solicitud
    PerfilCuidadorEntity "1" -- "0..*" BloqueOcupadoEntity : cuidador
    SolicitudEntity --> EstadoSolicitud
    UsuarioEntity "1" -- "0..*" SolicitudEntity : familia
    PerfilCuidadorEntity "1" -- "0..*" SolicitudEntity : cuidador
    UsuarioEntity "1" -- "0..*" SugerenciaEntity : usuario
    UsuarioEntity "0..*" -- "0..*" RoleEntity : roles
```

> [!TIP]
> Estos dos diagramas se generan a partir de las entidades con un script: <mark>node docs/tools/generar-diagramas.js</mark>. Así se pueden rehacer cuando cambie el modelo, sin dibujarlos a mano.

---
[🏠 Volver al índice](Home)