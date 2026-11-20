[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Diagramas técnicos

# 📊 Diagramas técnicos

## Casos de uso

**<ins>Visitante</ins>**

```mermaid
flowchart LR
    V([Visitante])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Registrarse como Familia o Cuidador])
        U2([Iniciar sesión])
        U3([Ver cuidadores disponibles])
        U4([Filtrar cuidadores])
        U5([Ver perfil de un cuidador])
        U6([Ver reseñas del cuidador])
        U7([Consultar aviso legal y privacidad])
    end
    V --- U1
    V --- U2
    V --- U3
    V --- U5
    V --- U7
    U3 -.->|include| U4
    U5 -.->|include| U6
```

**<ins>Familia</ins>**

```mermaid
flowchart LR
    F([Familia])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Iniciar sesión])
        U2([Cerrar sesión])
        U3([Ver cuidadores disponibles])
        U4([Filtrar cuidadores, también por fechas libres])
        U5([Ver perfil de un cuidador])
        U6([Ver reseñas del cuidador])
        U7([Solicitar servicio])
        U8([Ver mis solicitudes])
        U9([Pagar solicitud aceptada])
        U10([Ver historial])
        U11([Valorar al cuidador])
        U12([Editar mis datos de contacto])
        U13([Cambiar contraseña])
        U14([Ver el aviso de solicitudes aceptadas sin pagar])
    end
    F --- U1
    F --- U2
    F --- U3
    F --- U5
    F --- U7
    F --- U8
    F --- U10
    F --- U12
    F --- U13
    F --- U14
    U3 -.->|include| U4
    U5 -.->|include| U6
    U7 -.->|include| U5
    U9 -.->|extend| U8
    U11 -.->|extend| U10
```

**<ins>Cuidador</ins>**

```mermaid
flowchart LR
    C([Cuidador])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Iniciar sesión])
        U2([Cerrar sesión])
        U3([Editar mi perfil profesional])
        U4([Ver mi perfil público y mis reseñas])
        U5([Ver solicitudes recibidas])
        U6([Aceptar o rechazar solicitud])
        U7([Ver historial])
        U8([Editar mis datos de contacto])
        U9([Cambiar contraseña])
        U10([Marcar servicio como completado])
        U11([Ver el aviso de solicitudes pendientes])
    end
    C --- U1
    C --- U2
    C --- U3
    C --- U5
    C --- U7
    C --- U8
    C --- U9
    C --- U11
    U3 -.->|include| U4
    U6 -.->|extend| U5
    U10 -.->|extend| U5
```

**<ins>Administrador</ins>**

```mermaid
flowchart LR
    A([Administrador])
    subgraph SIS[Acompáñame]
        direction TB
        U1([Iniciar sesión])
        U2([Cerrar sesión])
        U3([Ver el resumen de actividad])
        U4([Ver los avisos])
        U5([Ver los cuidadores mejor valorados])
        U6([Ver las últimas valoraciones])
        U7([Eliminar una valoración inadecuada])
        U8([Ver los usuarios])
        U9([Bloquear o desbloquear una cuenta])
        U10([Ver las solicitudes y filtrarlas por estado])
    end
    A --- U1
    A --- U2
    A --- U3
    A --- U4
    A --- U5
    A --- U6
    A --- U8
    A --- U10
    U7 -.->|extend| U6
    U9 -.->|extend| U8
```

## Secuencia: registro y login

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant F as Frontend Vue
    participant C as UsuarioController / AuthController
    participant S as UsuarioServiceImpl
    participant D as MySQL (Docker)

    U->>F: Rellena el formulario de registro
    F->>C: GET /api/v1/roles
    C-->>F: Lista de roles (FAMILIA, CUIDADOR)
    F->>C: POST /api/v1/usuarios {nombre, email, telefono, password, roles}
    C->>S: storeEntity(dto)
    S->>S: Cifra la contraseña (BCrypt)
    S->>D: INSERT usuarios y roles_usuarios
    opt El rol es CUIDADOR
        S->>D: INSERT perfilcuidadores (perfil vacío)
    end
    S-->>C: UsuarioDTOResponse
    C-->>F: 201 Created
    U->>F: Inicia sesión
    F->>C: POST /api/v1/login {email, password, captchaToken}
    alt La cuenta está bloqueada (activo = false) o la contraseña es incorrecta
        C-->>F: 401 Unauthorized
    else Credenciales válidas y cuenta activa
        C-->>F: 200 OK {id, username, roles, token JWT}
        F->>F: Pinia guarda la sesión y el token en sessionStorage
    end
```

## Secuencia: solicitar un servicio

```mermaid
sequenceDiagram
    autonumber
    actor Fam as Familia
    actor Cui as Cuidador
    participant F as Frontend Vue
    participant A as API REST (Spring Security)
    participant S as SolicitudServiceImpl
    participant D as MySQL

    Fam->>F: Abre el perfil de un cuidador y pulsa "Solicitar servicio"
    F->>A: GET /api/v1/cuidadores/{id}
    A-->>F: Datos del perfil
    Fam->>F: Rellena fechas, dirección y necesidades, y lo envía
    F->>A: POST /api/v1/solicitudes (Bearer token, rol FAMILIA)
    A->>S: storeEntity(dto)
    S->>D: INSERT solicitudes (estado PENDIENTE)
    A-->>F: 201 Created

    Cui->>F: Abre "Solicitudes recibidas"
    F->>A: GET /api/v1/solicitudes/mis-solicitudes
    A->>S: getMisSolicitudes()
    S-->>F: Solo las suyas (la dirección va vacía mientras no acepte)

    Cui->>F: Pulsa Aceptar
    F->>A: PATCH /api/v1/solicitudes/{id}/estado {ACEPTADA}
    A->>S: cambiarEstado(id, ACEPTADA)
    S->>S: verificarCuidador() y verificarSolapamiento()
    alt Las fechas se cruzan con otro servicio ya aceptado
        S-->>F: 409 Conflict
    else Sin solapamiento
        S->>D: UPDATE estado = ACEPTADA
        S-->>F: 200 OK (la dirección ya se muestra; todavía no hay pago)
    end

    Cui->>F: Tras el servicio, lo marca como completado
    F->>A: PATCH /api/v1/solicitudes/{id}/estado {COMPLETADA}
    A->>S: cambiarEstado(id, COMPLETADA)
    S->>D: UPDATE estado = COMPLETADA
    S->>D: INSERT pagos (PENDIENTE, tarifa del cuidador)

    Fam->>F: Ve la solicitud COMPLETADA y pulsa "Pagar"
    F->>A: PATCH /api/v1/pagos/{id}/pagar
    A->>D: UPDATE pagos COMPLETADO (solo la familia y solo si está PENDIENTE)

    Fam->>F: Ya completado, deja una valoración
    F->>A: POST /api/v1/valoraciones {puntuacion, comentario}
    A->>D: INSERT valoraciones
```

## Secuencia: el administrador abre el panel y bloquea una cuenta

```mermaid
sequenceDiagram
    autonumber
    actor Adm as Administrador
    actor Usu as Usuario bloqueado
    participant F as Frontend Vue
    participant A as API REST (Spring Security)
    participant S as AdminServiceImpl
    participant D as MySQL

    Adm->>F: Inicia sesión con su email y contraseña
    F->>A: POST /api/v1/login {email, password, captchaToken}
    A-->>F: 200 OK {id, email, rol: ADMIN}
    F->>F: El guard del router lo lleva a /admin

    F->>A: GET /api/v1/admin/estadisticas
    A->>A: ¿Tiene la autoridad ADMIN?
    A->>S: estadisticas()
    S->>D: Cuenta usuarios y solicitudes, suma pagos y calcula la media
    S-->>F: EstadisticasDTOResponse
    F->>A: GET /admin/avisos, /admin/cuidadores/mejor-valorados, /admin/valoraciones/ultimas, /admin/usuarios, /admin/solicitudes, /admin/pagos/resumen y /admin/pagos
    A-->>F: Listas del panel

    Adm->>F: Pulsa Bloquear en un usuario
    F->>A: PATCH /api/v1/admin/usuarios/{id}/activo {activo: false}
    A->>S: cambiarActivo(id, false)
    alt Es su propia cuenta
        S-->>F: 403 Forbidden
    else Es otra cuenta
        S->>D: UPDATE usuarios SET activo = false
        S-->>F: 200 OK (usuario actualizado)
    end
    F->>A: GET /api/v1/admin/usuarios
    A-->>F: Lista actualizada (el usuario aparece Bloqueado)

    Usu->>F: Intenta seguir usando la aplicación
    F->>A: Cualquier petición con su token
    A->>D: Busca al usuario y comprueba activo
    A-->>F: 401 Unauthorized (como una contraseña incorrecta)
```

## Secuencia: el administrador elimina una valoración

```mermaid
sequenceDiagram
    autonumber
    actor Adm as Administrador
    participant F as Frontend Vue
    participant A as API REST (Spring Security)
    participant S as AdminServiceImpl
    participant D as MySQL

    Adm->>F: Pulsa Eliminar en una de las últimas valoraciones
    F->>A: DELETE /api/v1/admin/valoraciones/{id}
    A->>A: ¿Tiene la autoridad ADMIN?
    A->>S: borrarValoracion(id)
    alt La valoración no existe
        S-->>F: 404 Not Found
    else Existe
        S->>D: DELETE valoraciones WHERE id = {id}
        S-->>F: 204 No Content
    end
    F->>A: GET /admin/valoraciones/ultimas, /admin/cuidadores/mejor-valorados y /admin/estadisticas
    A-->>F: Lista, notas y media recalculadas
    F->>F: Muestra "Valoración eliminada."
```

## Modelo Chen

```mermaid
---
config:
  layout: dagre
---
flowchart TB
    e_PerfilCuidador["PERFILCUIDADOR"]
    a_PerfilCuidador_id(["id"]) --- e_PerfilCuidador
    a_PerfilCuidador_especialidad(["especialidad"]) --- e_PerfilCuidador
    a_PerfilCuidador_anosExperiencia(["anosExperiencia"]) --- e_PerfilCuidador
    a_PerfilCuidador_tarifaHora(["tarifaHora"]) --- e_PerfilCuidador
    a_PerfilCuidador_bio(["bio"]) --- e_PerfilCuidador
    a_PerfilCuidador_tieneVehiculo(["tieneVehiculo"]) --- e_PerfilCuidador
    a_PerfilCuidador_disponibleAhora(["disponibleAhora"]) --- e_PerfilCuidador
    a_PerfilCuidador_foto(["foto"]) --- e_PerfilCuidador
    a_PerfilCuidador_tipoCuidado(["tipoCuidado"]) --- e_PerfilCuidador
    a_PerfilCuidador_servicios(["servicios"]) --- e_PerfilCuidador
    a_PerfilCuidador_sexo(["sexo"]) --- e_PerfilCuidador
    a_PerfilCuidador_ciudad(["ciudad"]) --- e_PerfilCuidador
    a_PerfilCuidador_gruposEdad(["gruposEdad"]) --- e_PerfilCuidador
    a_PerfilCuidador_titulaciones(["titulaciones"]) --- e_PerfilCuidador
    a_PerfilCuidador_otrasTitulaciones(["otrasTitulaciones"]) --- e_PerfilCuidador
    a_PerfilCuidador_recargoPersonaExtra(["recargoPersonaExtra"]) --- e_PerfilCuidador
    e_Mensaje["MENSAJE"]
    a_Mensaje_id(["id"]) --- e_Mensaje
    a_Mensaje_texto(["texto"]) --- e_Mensaje
    a_Mensaje_fecha(["fecha"]) --- e_Mensaje
    a_Mensaje_leido(["leido"]) --- e_Mensaje
    e_PasswordResetToken["PASSWORDRESETTOKEN"]
    a_PasswordResetToken_id(["id"]) --- e_PasswordResetToken
    a_PasswordResetToken_tokenHash(["tokenHash"]) --- e_PasswordResetToken
    a_PasswordResetToken_expiraEn(["expiraEn"]) --- e_PasswordResetToken
    e_Pago["PAGO"]
    a_Pago_id(["id"]) --- e_Pago
    a_Pago_importe(["importe"]) --- e_Pago
    a_Pago_estado(["estado"]) --- e_Pago
    a_Pago_fecha(["fecha"]) --- e_Pago
    e_Valoracion["VALORACION"]
    a_Valoracion_id(["id"]) --- e_Valoracion
    a_Valoracion_comentario(["comentario"]) --- e_Valoracion
    a_Valoracion_puntuacion(["puntuacion"]) --- e_Valoracion
    a_Valoracion_fecha(["fecha"]) --- e_Valoracion
    e_Role["ROLE"]
    a_Role_id(["id"]) --- e_Role
    a_Role_name(["name"]) --- e_Role
    e_BloqueOcupado["BLOQUEOCUPADO"]
    a_BloqueOcupado_id(["id"]) --- e_BloqueOcupado
    a_BloqueOcupado_fecha(["fecha"]) --- e_BloqueOcupado
    a_BloqueOcupado_horaInicio(["horaInicio"]) --- e_BloqueOcupado
    a_BloqueOcupado_horaFin(["horaFin"]) --- e_BloqueOcupado
    a_BloqueOcupado_motivo(["motivo"]) --- e_BloqueOcupado
    e_Solicitud["SOLICITUD"]
    a_Solicitud_id(["id"]) --- e_Solicitud
    a_Solicitud_tipoCuidado(["tipoCuidado"]) --- e_Solicitud
    a_Solicitud_nombrePaciente(["nombrePaciente"]) --- e_Solicitud
    a_Solicitud_notas(["notas"]) --- e_Solicitud
    a_Solicitud_edadPaciente(["edadPaciente"]) --- e_Solicitud
    a_Solicitud_fechaCuidado(["fechaCuidado"]) --- e_Solicitud
    a_Solicitud_fechaFin(["fechaFin"]) --- e_Solicitud
    a_Solicitud_estado(["estado"]) --- e_Solicitud
    a_Solicitud_necesidades(["necesidades"]) --- e_Solicitud
    a_Solicitud_direccion(["direccion"]) --- e_Solicitud
    a_Solicitud_fechaCreacion(["fechaCreacion"]) --- e_Solicitud
    a_Solicitud_fechaAceptacion(["fechaAceptacion"]) --- e_Solicitud
    a_Solicitud_grupoEdad(["grupoEdad"]) --- e_Solicitud
    a_Solicitud_horaInicio(["horaInicio"]) --- e_Solicitud
    a_Solicitud_horaFin(["horaFin"]) --- e_Solicitud
    a_Solicitud_personas(["personas"]) --- e_Solicitud
    e_Sugerencia["SUGERENCIA"]
    a_Sugerencia_id(["id"]) --- e_Sugerencia
    a_Sugerencia_texto(["texto"]) --- e_Sugerencia
    a_Sugerencia_fecha(["fecha"]) --- e_Sugerencia
    e_Usuario["USUARIO"]
    a_Usuario_id(["id"]) --- e_Usuario
    a_Usuario_nombre(["nombre"]) --- e_Usuario
    a_Usuario_email(["email"]) --- e_Usuario
    a_Usuario_telefono(["telefono"]) --- e_Usuario
    a_Usuario_password(["password"]) --- e_Usuario
    a_Usuario_activo(["activo"]) --- e_Usuario

    r_PerfilCuidador_usuario{"ofrece"}
    e_Usuario ---|"1"| r_PerfilCuidador_usuario
    r_PerfilCuidador_usuario ---|"0..1"| e_PerfilCuidador
    r_Mensaje_solicitud{"solicitud"}
    e_Solicitud ---|"1"| r_Mensaje_solicitud
    r_Mensaje_solicitud ---|"N"| e_Mensaje
    r_Mensaje_emisor{"emisor"}
    e_Usuario ---|"1"| r_Mensaje_emisor
    r_Mensaje_emisor ---|"N"| e_Mensaje
    r_PasswordResetToken_usuario{"usuario"}
    e_Usuario ---|"1"| r_PasswordResetToken_usuario
    r_PasswordResetToken_usuario ---|"N"| e_PasswordResetToken
    r_Pago_solicitud{"se paga con"}
    e_Solicitud ---|"1"| r_Pago_solicitud
    r_Pago_solicitud ---|"0..1"| e_Pago
    r_Valoracion_solicitud{"genera"}
    e_Solicitud ---|"1"| r_Valoracion_solicitud
    r_Valoracion_solicitud ---|"0..1"| e_Valoracion
    r_BloqueOcupado_cuidador{"cuidador"}
    e_PerfilCuidador ---|"1"| r_BloqueOcupado_cuidador
    r_BloqueOcupado_cuidador ---|"N"| e_BloqueOcupado
    r_Solicitud_familia{"crea"}
    e_Usuario ---|"1"| r_Solicitud_familia
    r_Solicitud_familia ---|"N"| e_Solicitud
    r_Solicitud_cuidador{"recibe"}
    e_PerfilCuidador ---|"1"| r_Solicitud_cuidador
    r_Solicitud_cuidador ---|"N"| e_Solicitud
    r_Sugerencia_usuario{"usuario"}
    e_Usuario ---|"1"| r_Sugerencia_usuario
    r_Sugerencia_usuario ---|"N"| e_Sugerencia
    r_Usuario_roles{"tiene"}
    e_Role ---|"M"| r_Usuario_roles
    r_Usuario_roles ---|"N"| e_Usuario
```

---
[🏠 Volver al índice](Home)