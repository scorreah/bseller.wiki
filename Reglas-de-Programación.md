Las reglas de programación, basadas en clean code, que se seguirán en el proyecto, se presentan a continuación y se separan por secciones.

# General
* Los nombres de variables, funciones, metodos y comentarios deben estar en inglés
* Cada metodo o parametro debe especificar que tipo de dato es o retorna

# Migraciones y Modelos
## Migraciones
* El nombre de las tablas debe estar en plural (con s al final)
* La notación para nombrar columnas de las tablas es **snake_case**
* Todas las migraciones deben contar con un timestamp, para las columnas created_at y updated_at

## Modelos
* El nombre del modelo se presenta en singular con notación **PascalCase**
* Los getters, setters y metodos deben estar en notación **camelCase**
* El _hasFactory_ y su importación solo deben usarse en caso de que existan y se usen factories para ese modelo
* Se debe documentar la estructura de la tabla al inicio de la clase, con el nombre del atributo, el tipo y la descripción
* Se debe tener un atributo protegido fillable, en caso de ser requerido
* Cada modelo debe tener un metodo de validación
* Todos los atributos deben tener su respectivo getter y setter
* Debe añadirse los getters para las columnas created_at y updated_at en cada modelo

# Rutas
* Las rutas relacionadas deben agruparse con un comentario que sirva de titulo para ese conjunto de rutas
* Los grupos de rutas deben ser separados por un salto de linea
* Cada ruta debe llamar solamente a un controlador y debe tener un nombre asignado
* El nombre de la ruta debe ir en singular y se compone por: `tituloruta.funcionalidad`
* En caso de tener una ruta con parametros, la estructura del parametro debe ser revisada con regex, con la palabra clave 'where'

# Controladores
* En caso de enviar información a la vista, el controlador debe empaquetar todo en un diccionario llamado _viewData_
* Si la vista recibe input del usuario, debe validarse primero antes de operar con él
* Las redirecciones deben contener el nombre de la ruta a direccionar
* Un controlador no debe llamar nunca a otro controlador, solo a una ruta o vista
* Usar getters y setters para realizar operaciones con los modelos
* En caso de enviar información a una vista que necesite de un objeto y sus relaciones, usar eager loading

# Vistas
* Es obligatorio usar la herencia en las vistas
* Los templates o vistas deben estar organizados por carpetas, con el titulo que las relacione
* No usar codigo php en las vistas, solo codigo blade
* No usar codigo css en las vistas, referirse a public/css
* Usar getters y setters para trabajar con modelos
* Usar lang en las vistas
