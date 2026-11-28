# API de consulta y registro de zonas

## Datos de identificación

- **Estudiante:** Javier Alexander Cruz Galdamez
- **Carné:** CG101919


Este repositorio contiene una API REST desarrollada con Laravel para consultar información de zonas y asociarlas con un país. También incluye operaciones básicas para registrar usuarios e iniciar y cerrar sesiones mediante tokens.

> **Nota sobre el origen:** esta documentación describe el funcionamiento del proyecto recibido. La estructura y el código de la aplicación se mantienen sin cambios; si se redistribuye o publica, conserva los avisos de autoría y la licencia que correspondan al código y sus dependencias.

## ¿Qué permite hacer?

- Consultar el listado de zonas disponibles.
- Buscar una zona por su identificador.
- Obtener las zonas asociadas a un país.
- Registrar una zona indicando el país y su nombre.
- Crear una cuenta e iniciar sesión.
- Consultar el perfil autenticado y cerrar la sesión actual.

## Tecnologías

- PHP 8.2 o superior.
- Laravel 12.
- MySQL.
- Laravel Sanctum para autenticación basada en tokens.
- L5-Swagger para la documentación interactiva de la API.

## Requisitos previos

Antes de comenzar, instala PHP con las extensiones requeridas por Laravel, Composer, Node.js y npm, y un servidor MySQL. También es útil contar con Git para administrar el proyecto.

## Instalación en un entorno local

1. Clona el repositorio y entra en la carpeta del proyecto.

   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd <CARPETA_DEL_PROYECTO>
   ```

2. Instala las dependencias de PHP y JavaScript.

   ```bash
   composer install
   npm install
   ```

3. Crea el archivo de configuración local y genera la clave de Laravel.

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Edita `.env` y configura la conexión a MySQL. Por ejemplo:

   ```dotenv
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=nombre_de_tu_base
   DB_USERNAME=tu_usuario
   DB_PASSWORD=tu_contraseña
   ```

5. Ejecuta las migraciones incluidas en el proyecto.

   ```bash
   php artisan migrate
   ```

   **Importante:** el modelo `Zona` utiliza la tabla MySQL `zona` y la clave `id_zona`. En el código recibido no se encontró una migración que cree esa tabla. Antes de probar los endpoints de zonas, asegúrate de que la tabla exista en la base de datos y tenga, al menos, los campos `id_zona`, `id_pais` y `nombre_zona`, con los tipos y restricciones adecuados para tu entorno.

6. Inicia el servidor de desarrollo.

   ```bash
   php artisan serve
   ```

   La dirección local habitual es `http://127.0.0.1:8000`.

## Rutas de la API

Todas las rutas siguientes están definidas en `routes/api.php`. En una instalación local, la base de la API suele ser `http://127.0.0.1:8000/api`.

### Zonas

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| GET | `/zonas` | Devuelve el listado de zonas. | Público |
| GET | `/zona/{idzona}` | Busca una zona por su identificador. | Público |
| GET | `/zonaspais/{idpais}` | Lista las zonas asociadas a un país. | Público |
| POST | `/nuevazona` | Registra una zona nueva. | Público en la configuración actual |

Para registrar una zona, envía un cuerpo JSON con los campos que valida el controlador:

```json
{
  "idpais": 1,
  "nombrezona": "Zona de ejemplo"
}
```

`idpais` debe ser un entero mayor que cero y `nombrezona` es obligatorio, con un máximo de 50 caracteres.

### Usuarios y autenticación

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| POST | `/register` | Crea una cuenta y devuelve un token. | Público |
| POST | `/login` | Verifica las credenciales y devuelve un token. | Público |
| GET | `/profile` | Devuelve los datos del usuario autenticado. | Requiere token |
| POST | `/logout` | Revoca el token usado en la solicitud. | Requiere token |
| GET | `/user` | Devuelve el usuario asociado a la solicitud autenticada. | Requiere token |

Ejemplo de registro:

```json
{
  "name": "Nombre de usuario",
  "email": "usuario@ejemplo.com",
  "password": "clave123"
}
```

El registro valida que el nombre sea obligatorio, que el correo tenga formato válido y no esté registrado, y que la contraseña tenga al menos seis caracteres. El inicio de sesión recibe `email` y `password`.

Para consumir las rutas protegidas, incluye el token recibido al registrarte o iniciar sesión en el encabezado HTTP:

```http
Authorization: Bearer TU_TOKEN
Accept: application/json
```

## Formato de respuesta de zonas

Los métodos de consulta y creación de zonas construyen respuestas JSON con los siguientes campos generales:

| Campo | Significado |
|---|---|
| `success` | Indica si la operación se completó según el controlador. |
| `status` | Código de estado utilizado por la respuesta. |
| `msg` | Mensaje descriptivo del resultado. |
| `data` | Datos devueltos por la operación. |
| `errors` | Información asociada al resultado o al error. |
| `total` | Cantidad de elementos devueltos. |

Los códigos HTTP pueden variar según la operación y el resultado. Si se envían datos inválidos, Laravel puede responder con errores de validación.

## Documentación interactiva

El proyecto incorpora L5-Swagger. Una vez instaladas las dependencias y configurado el entorno, puedes generar la especificación con:

```bash
php artisan l5-swagger:generate
```

En la configuración habitual del paquete, la interfaz se encuentra en:

```text
http://127.0.0.1:8000/api/documentation
```

Si la ruta no está disponible, revisa `config/l5-swagger.php` y la configuración publicada del paquete.

## Pruebas

Para ejecutar las pruebas automatizadas incluidas en el proyecto:

```bash
php artisan test
```

## Consideraciones

- Las rutas de consulta y creación de zonas no están protegidas por middleware de autenticación en la configuración actual. Evalúa si el registro de zonas debe requerir un token antes de desplegar la API.
- No publiques el archivo `.env`, contraseñas, claves ni tokens. Utiliza `.env.example` como plantilla sin credenciales reales.
- Verifica la estructura de la tabla `zona` en tu base de datos antes de ejecutar consultas.
- La documentación refleja las rutas y validaciones observadas en el código; cualquier cambio futuro en los controladores debe actualizar también este archivo.

## Licencias y atribución

Laravel y los paquetes utilizados mantienen sus propias licencias. Antes de publicar o redistribuir este proyecto, revisa los avisos de licencia y autoría presentes en el repositorio de origen y conserva los que sean aplicables. La documentación de este README no cambia la autoría del código fuente.
=======
# cruz_galdamez_28-10-26
>>>>>>> 3389d2a970c619131873f33152ed3854f54e0426
