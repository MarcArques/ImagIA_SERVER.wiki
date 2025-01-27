# Diagrama de la Base de Datos

La base de datos del proyecto **imagia3** consta de dos tablas principales: `usuaris` y `peticions`. A continuación se describe la estructura de cada tabla y las relaciones entre ellas.

## Tabla `usuaris`

| Campo    | Tipo     | Descripción                           |
|----------|----------|---------------------------------------|
| id       | INTEGER  | Clave primaria, autoincremental       |
| telefon  | STRING   | Número de teléfono del usuario (único)|
| nickname | STRING   | Apodo del usuario (único)             |
| email    | STRING   | Email del usuario (único)             |

## Tabla `peticions`

| Campo    | Tipo     | Descripción                           |
|----------|----------|---------------------------------------|
| id       | INTEGER  | Clave primaria, autoincremental       |
| prompt   | STRING   | Descripción del prompt                |
| imatges  | STRING   | Imágenes generadas                    |
| model    | STRING   | Modelo utilizado                      |

---

