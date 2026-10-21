[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Instalación y configuración

# 🚀 Instalación y puesta en marcha

## Requisitos previos

- Java 21
- Maven (o usar el wrapper <mark>./mvnw</mark> incluido)
- Docker y Docker Compose
- Git

> [!IMPORTANT]
> Docker tiene que estar en marcha antes de arrancar la aplicación y de ejecutar los tests: los necesitan la base de datos y los tests de integración.

## Pasos

1. **Clona el repositorio**
```bash
   git clone https://github.com/AndreaVaGo/acompaname-backend.git
   cd acompaname-backend
```

2. **Levanta la base de datos con Docker Compose**
```bash
   docker compose up -d
```
   Esto crea un contenedor MySQL (<mark>acompaname-mysql</mark>) con la base de datos <mark>acompaname_db</mark>, disponible en el puerto <mark>3306</mark>.

3. **Arranca la aplicación**
```bash
   ./mvnw spring-boot:run
```
   La API quedará disponible en <mark>http://localhost:8080/api/v1</mark>

   Al arrancar, la aplicación crea sola los roles <mark>FAMILIA</mark>, <mark>CUIDADOR</mark> y <mark>ADMIN</mark> si no existen (clase <mark>RoleInitializer</mark>). Así el registro funciona desde la primera vez, con una base de datos nueva, sin insertar nada a mano.

   Si quieres que se cree también el **usuario administrador**, define antes las variables <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark> (ver [Crear el administrador](#-crear-el-administrador)).

4. **Ejecuta los tests** (opcional, pero recomendado; los de integración necesitan la base de datos del paso 2 arrancada con <mark>docker compose up -d</mark>)
```bash
   ./mvnw test
```

# 🔐 Configuración

La conexión a la base de datos se lee de variables de entorno. Si no existen, se usan los valores de desarrollo local, así que el proyecto arranca sin configurar nada.

| Variable | Valor por defecto | Para qué sirve |
|---|---|---|
| <mark>DB_HOST</mark> | <mark>localhost</mark> | Servidor de la base de datos |
| <mark>DB_PORT</mark> | <mark>3306</mark> | Puerto |
| <mark>DB_NAME</mark> | <mark>acompaname_db</mark> | Nombre de la base de datos |
| <mark>DB_USER</mark> | <mark>acompaname_user</mark> | Usuario |
| <mark>DB_PASSWORD</mark> | <mark>acompaname_pass</mark> | Contraseña del usuario |
| <mark>DB_ROOT_PASSWORD</mark> | <mark>root</mark> | Contraseña root (solo la usa Docker Compose) |
| <mark>CORS_ORIGINS</mark> | <mark>http://localhost:5173</mark> | Dirección del frontend que puede llamar a la API |
| <mark>JPA_DDL_AUTO</mark> | <mark>update</mark> | Cómo Hibernate gestiona las tablas (en producción se pondría <mark>validate</mark>) |
| <mark>SHOW_SQL</mark> | <mark>false</mark> | Si Hibernate escribe en la consola el SQL que ejecuta |
| <mark>ADMIN_EMAIL</mark> | _(vacío)_ | Email del administrador que se crea al arrancar. Si está vacío, **no se crea ningún administrador** |
| <mark>ADMIN_PASSWORD</mark> | _(vacío)_ | Contraseña del administrador (se guarda con hash BCrypt) |

Otros ajustes:

| Ajuste | Valor |
|---|---|
| Contenedor | <mark>acompaname-mysql</mark> (mysql:8.0) |
| Volumen | <mark>acompaname_data</mark> |
| Prefijo de la API (<mark>api-endpoint</mark>) | <mark>api/v1</mark> |
| Origen CORS permitido (<mark>cors.allowed-origins</mark>) | <mark>http://localhost:5173</mark> por defecto; se cambia con la variable de entorno <mark>CORS_ORIGINS</mark> |

> [!TIP]
> Para usar otros valores de la base de datos, copia <mark>.env.example</mark> como <mark>.env</mark> en la raíz y cámbialos. Docker Compose lo lee solo. El archivo <mark>.env</mark> está en el <mark>.gitignore</mark>, así que no se sube a GitHub.

```bash
cp .env.example .env
```

> [!NOTE]
> El archivo <mark>.env</mark> lo lee **Docker Compose**, no Spring Boot. Por eso <mark>ADMIN_EMAIL</mark> y <mark>ADMIN_PASSWORD</mark> se definen como variables de entorno en la terminal desde la que se arranca la aplicación.

> [!WARNING]
> Los valores por defecto son **solo para desarrollo local**. En un despliegue real hay que definir otras contraseñas en el entorno.

# 🛡 Crear el administrador

El usuario administrador se crea al arrancar la aplicación (clase <mark>AdminInitializer</mark>) a partir de dos variables de entorno. Si no se definen, no se crea ninguno, así que el repositorio no contiene ninguna credencial de administrador.

```bash
# Git Bash / Linux / macOS
export ADMIN_EMAIL=admin@acompaname.com
export ADMIN_PASSWORD=elige-una-contraseña
./mvnw spring-boot:run
```

```powershell
# PowerShell
$env:ADMIN_EMAIL="admin@acompaname.com"
$env:ADMIN_PASSWORD="elige-una-contraseña"
./mvnw spring-boot:run
```

Si el administrador ya existe, no se vuelve a crear. Después se entra con ese email y esa contraseña desde la pantalla de login del frontend, que lleva directamente al panel (<mark>/admin</mark>).

---
[🏠 Volver al índice](Home)