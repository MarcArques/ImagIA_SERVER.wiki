# Diagrama de la Base de Datos

La base de datos del proyecto **imagia3** consta de dos tablas principales: `usuaris` y `peticions`. A continuación se describe la estructura de cada tabla y las relaciones entre ellas.

## Tabla `usuaris`

| Campo    | Tipo     | Descripción                           |
|----------|----------|---------------------------------------|
| id       | INTEGER  | Clave primaria, autoincremental       |
| telefon  | STRING   | Número de teléfono del usuario (único)|
| nickname | STRING   | Apodo del usuario (único)             |
| email    | STRING   | Email del usuario (único)             |
| rol      | STRING   | Rol del usuario (por defecto 'user', pero puede ser 'admin') |
| password | STRING   | Contraseña del usuario                |

### Descripción de la tabla `usuaris`:
- **id**: Es la clave primaria y se autoincrementa.
- **telefon**: Número de teléfono del usuario, que debe ser único.
- **nickname**: Apodo del usuario, también único.
- **email**: Dirección de correo electrónico del usuario, única.
- **rol**: Define el rol del usuario. El valor por defecto es `user`, pero puede ser `admin` para usuarios con privilegios administrativos.
- **password**: Contraseña del usuario.

## Tabla `peticions`

| Campo    | Tipo     | Descripción                           |
|----------|----------|---------------------------------------|
| id       | INTEGER  | Clave primaria, autoincremental       |
| prompt   | STRING   | Descripción del prompt                |
| imatges  | STRING   | Nombre del archivo de la imagen generada |
| model    | STRING   | Modelo utilizado                      |
| usuariId | INTEGER  | Clave foránea que referencia al usuario que realizó la petición |

### Descripción de la tabla `peticions`:
- **id**: Clave primaria y autoincremental.
- **prompt**: Descripción del prompt que se utilizará para generar la imagen.
- **imatges**: Nombre de la imagen generada como resultado de la petición.
- **model**: Modelo utilizado para generar la imagen.
- **usuariId**: Clave foránea que hace referencia al campo `id` de la tabla `usuaris`, indicando qué usuario ha realizado la petición.

## Relación entre `usuaris` y `peticions`

La relación entre las tablas `usuaris` y `peticions` es **uno a muchos**, lo que significa que un usuario puede realizar múltiples peticiones, pero cada petición está asociada a un único usuario. Esta relación se establece a través de la clave foránea `usuariId` en la tabla `peticions`.
