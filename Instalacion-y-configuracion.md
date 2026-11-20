[🏠 Inicio](https://github.com/AndreaVaGo/acompaname-backend/tree/main/Home) · Instalación y configuración

# 🚀 Instalación y puesta en marcha

## Requisitos previos

- Java 21
- Maven (o usar el wrapper <mark>./mvnw</mark> incluido)
- Docker y Docker Compose
- Git

> [!IMPORTANT]
> Docker tiene que estar en marcha antes de arrancar la aplicación y de ejecutar los tests: los necesita la base de datos, y los tests de integración arrancan su propio MySQL con Testcontainers.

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

   **Datos de ejemplo para desarrollo (opcional).** Con el perfil <mark>dev</mark> la aplicación crea una familia, dos cuidadores con su perfil, solicitudes en varios estados y algunos pagos. No se duplican al reiniciar y nunca se ejecuta en producción ni en los tests.
```bash
   SPRING_PROFILES_ACTIVE=dev ./mvnw spring-boot:run
```
   Usuarios de prueba, todos con la contraseña <mark>Password123!</mark>: <mark>familia@test.com</mark> (familia), <mark>cuidador@test.com</mark> y <mark>cuidadora@test.com</mark> (cuidadores).

4. **Ejecuta los tests** (opcional, pero recomendado; tardan porque algunos arrancan MySQL con Docker)
```bash
   ./mvnw test
```

# 🔐 Configuración

Todo se lee de variables de entorno. Si falta alguna, se usa un valor de desarrollo local, así que el proyecto arranca sin configurar nada. Para cambiar los valores de la base de datos, copia <mark>.env.example</mark> como <mark>.env</mark> en la raíz (Docker Compose lo lee solo; el archivo está en el <mark>.gitignore</mark>, así que no se sube a GitHub).

```bash
cp .env.example .env
```

> [!NOTE]
> El archivo <mark>.env</mark> lo lee **Docker Compose**, no Spring Boot. Las variables de la aplicación (<mark>ADMIN_EMAIL</mark>, <mark>JWT_SECRET</mark>, <mark>CAPTCHA_*</mark>…) se definen en la terminal desde la que se arranca, o en la plataforma donde se despliegue.

| Variable | Valor por defecto | Para qué sirve |
|---|---|---|
| <mark>DB_HOST</mark>, <mark>DB_PORT</mark>, <mark>DB_NAME</mark> | <mark>localhost</mark>, <mark>3306</mark>, <mark>acompaname_db</mark> | Dónde está la base de datos |
| <mark>DB_USER</mark>, <mark>DB_PASSWORD</mark> | <mark>acompaname_user</mark>, <mark>acompaname_pass</mark> | Usuario y contraseña de la base de datos |
| <mark>DB_ROOT_PASSWORD</mark> | <mark>root</mark> | Contraseña root de MySQL (solo la usa Docker Compose) |
| <mark>JPA_DDL_AUTO</mark> | <mark>update</mark> | Cómo Hibernate gestiona las tablas (<mark>validate</mark> en producción) |
| <mark>SHOW_SQL</mark> | <mark>false</mark> | Si Hibernate escribe en consola el SQL que ejecuta |
| <mark>CORS_ORIGINS</mark> | <mark>http://localhost:5173</mark> | Dirección del frontend que puede llamar a la API (varias, separadas por comas) |
| <mark>JWT_SECRET</mark> | clave de desarrollo | Clave que firma los tokens del login (mínimo 32 caracteres) |
| <mark>JWT_EXPIRATION_MINUTES</mark> | <mark>120</mark> | Cuánto dura un token |
| <mark>ADMIN_EMAIL</mark>, <mark>ADMIN_PASSWORD</mark> | _(vacío)_ | Administrador que se crea al arrancar. Si está vacío, **no se crea ninguno** |
| <mark>RATE_LIMIT_MAX_REQUESTS</mark>, <mark>RATE_LIMIT_WINDOW_SECONDS</mark> | <mark>5</mark>, <mark>60</mark> | Límite de intentos por IP en el login y el registro |
| <mark>CAPTCHA_ENABLED</mark> | <mark>false</mark> (<mark>true</mark> en producción) | Exigir un token de Turnstile en el login y el registro |
| <mark>CAPTCHA_SECRET</mark> | _(vacío)_ | Clave secreta de Turnstile (obligatoria si el CAPTCHA está activado) |
| <mark>FOTO_MAX_BYTES</mark> | <mark>300000</mark> | Tamaño máximo de una foto de perfil (JPG, PNG o WebP) |
| <mark>MAIL_ENABLED</mark> | <mark>false</mark> (<mark>true</mark> en producción) | Con <mark>false</mark> los correos se escriben en el log en vez de enviarse |
| <mark>MAIL_FROM</mark>, <mark>MAIL_HOST</mark>, <mark>MAIL_PORT</mark>, <mark>MAIL_USER</mark>, <mark>MAIL_PASSWORD</mark> | valores locales | Ajustes del servidor SMTP |
| <mark>FRONTEND_URL</mark> | <mark>http://localhost:5173</mark> | Para construir el enlace del correo de recuperar contraseña |
| <mark>PASSWORD_RESET_MINUTES</mark> | <mark>60</mark> | Cuánto dura ese enlace |
| <mark>PAGOS_RECARGO_PERSONA_EXTRA</mark> | <mark>0.25</mark> | Recargo por cada persona extra (25 %) |
| <mark>GEOCODING_ENABLED</mark> | <mark>true</mark> | Con <mark>false</mark> no se llama a Nominatim (la búsqueda por cercanía no encuentra nada) |
| <mark>FORWARD_HEADERS_STRATEGY</mark> | <mark>none</mark> (<mark>native</mark> en producción) | Leer la IP real del cliente detrás de un proxy |

Otros ajustes:

| Ajuste | Valor |
|---|---|
| Contenedor | <mark>acompaname-mysql</mark> (mysql:8.0) |
| Volumen | <mark>acompaname_data</mark> |
| Prefijo de la API (<mark>api-endpoint</mark>) | <mark>api/v1</mark> |

> [!WARNING]
> Los valores por defecto son **solo para desarrollo local**. En un despliegue real hay que definir secretos nuevos y distintos (ver [Perfil de producción](Seguridad)).

## 🤖 CAPTCHA (Cloudflare Turnstile)

El CAPTCHA protege el login y el registro. Viene **desactivado** por defecto (desarrollo, tests y pruebas de carga). Con <mark>CAPTCHA_ENABLED=true</mark>, el backend rechaza con <mark>400</mark> esas dos peticiones si no llevan un <mark>captchaToken</mark> válido. Comprueba el token con Cloudflare, cada token sirve una sola vez y, si no se puede contactar con Cloudflare, la petición se rechaza.

Para probarlo sin cuenta de Cloudflare se pueden usar sus claves de prueba: clave del sitio (frontend) <mark>1x00000000000000000000AA</mark> y, como secreto, <mark>1x0000000000000000000000000000000AA</mark> (siempre pasa) o <mark>2x0000000000000000000000000000000AA</mark> (siempre falla). La clave secreta real nunca va en el código.

## 🏭 Perfil de producción

Se activa con <mark>SPRING_PROFILES_ACTIVE=prod</mark>. No tiene valores por defecto para los secretos: si falta <mark>DB_USER</mark>, <mark>DB_PASSWORD</mark>, <mark>JWT_SECRET</mark>, <mark>CAPTCHA_SECRET</mark>, <mark>MAIL_*</mark> o <mark>FRONTEND_URL</mark>, la aplicación no arranca. Pone <mark>ddl-auto=validate</mark> (la **primera** vez, con la base de datos vacía, hay que arrancar una vez con <mark>JPA_DDL_AUTO=update</mark> y quitarlo después), oculta mensajes de error, trazas y SQL, y activa el CAPTCHA y el correo real.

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