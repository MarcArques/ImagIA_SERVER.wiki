# Diagrama de la Base de Datos

La base de datos del proyecto **imagia3** consta de tres tablas principales: `usuaris`, `peticions`, y `logs`. A continuación se describe la estructura de cada tabla y las relaciones entre ellas.

## Tabla `usuaris`

| Campo                    | Tipo     | Descripción                                                                 |
|--------------------------|----------|-----------------------------------------------------------------------------|
| id                       | INTEGER  | Clave primaria, autoincremental                                             |
| nickname                  | STRING   | Apodo del usuario (obligatorio)                                             |
| telefon                   | STRING   | Número de teléfono del usuario (obligatorio y único)                        |
| email                     | STRING   | Dirección de correo electrónico del usuario (obligatoria y única)           |
| rol                       | STRING   | Rol del usuario (por defecto `user`, puede ser `admin`)                     |
| password                  | STRING   | Contraseña del usuario (opcional)                                           |
| apiToken                  | STRING   | Token API asignado al usuario (opcional)                                    |
| pla                       | STRING   | Plan del usuario (por defecto `free`, puede variar según los servicios)      |
| quotaTotal                | INTEGER  | Cuota total asignada al usuario (por defecto 20)                            |
| quotaDisponible           | INTEGER  | Cuota disponible restante (por defecto 20)                                  |
| ultimaActualizacionQuota  | DATE     | Fecha de la última actualización de la cuota (por defecto, fecha actual)    |

### Descripción de la tabla `usuaris`
- **id**: Clave primaria autoincremental.
- **nickname**: Apodo del usuario, requerido.
- **telefon**: Número de teléfono del usuario, obligatorio y único.
- **email**: Correo electrónico del usuario, obligatorio y único.
- **rol**: Define el rol del usuario. Por defecto es `user`, pero puede ser `admin` si tiene privilegios administrativos.
- **password**: Contraseña del usuario, opcional.
- **apiToken**: Token API del usuario, opcional, utilizado para autenticación o acceso a servicios.
- **pla**: Plan del usuario, con valor por defecto `free`. Indica el tipo de servicios a los que tiene acceso el usuario.
- **quotaTotal**: Cantidad total de la cuota asignada al usuario. Por defecto, el valor es 20.
- **quotaDisponible**: Cuota disponible restante para el usuario. Por defecto, el valor es 20.
- **ultimaActualizacionQuota**: Fecha de la última vez que se actualizó la cuota del usuario. Se establece automáticamente a la fecha actual.

## Tabla `peticions`

| Campo    | Tipo     | Descripción                                                         |
|----------|----------|---------------------------------------------------------------------|
| id       | INTEGER  | Clave primaria, autoincremental                                     |
| prompt   | TEXT     | Descripción del prompt                                              |
| model    | STRING   | Modelo utilizado                                                    |
| usuariID | INTEGER  | Clave foránea que referencia al usuario que realizó la petición      |
| createdAt| DATE     | Fecha de creación de la petición (por defecto, fecha actual)         |

### Descripción de la tabla `peticions`
- **id**: Clave primaria autoincremental.
- **prompt**: Descripción detallada del prompt asociado a la petición.
- **model**: Modelo que se utilizó para procesar la petición.
- **usuariID**: Clave foránea que referencia al campo `id` de la tabla `usuaris`, indicando el usuario que realizó la petición.
- **createdAt**: Fecha y hora en la que se creó la petición. Por defecto, se establece a la fecha actual.

## Tabla `logs`

| Campo    | Tipo     | Descripción                                                         |
|----------|----------|---------------------------------------------------------------------|
| id       | INTEGER  | Clave primaria, autoincremental                                     |
| tag      | STRING   | Etiqueta que clasifica el tipo de mensaje registrado                |
| mensaje  | TEXT     | Detalle del mensaje de registro                                     |
| timestamp| DATE     | Fecha y hora en la que se registró el mensaje (por defecto, fecha actual) |

### Descripción de la tabla `logs`
- **id**: Clave primaria autoincremental.
- **tag**: Etiqueta que clasifica el tipo de mensaje o evento registrado.
- **mensaje**: Descripción o detalle del mensaje registrado.
- **timestamp**: Fecha y hora en la que se registró el evento. Por defecto, se establece a la fecha actual.

## Relación entre `usuaris` y `peticions`

La relación entre las tablas `usuaris` y `peticions` es **uno a muchos**, lo que significa que un usuario puede realizar múltiples peticiones, pero cada petición está asociada a un único usuario. Esta relación se establece a través de la clave foránea `usuariID` en la tabla `peticions`.

