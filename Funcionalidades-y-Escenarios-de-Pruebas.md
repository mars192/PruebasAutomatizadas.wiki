# Funcionalidades
| Indicador | Nombre | Descripción | Escenarios de prueba |
|-----------|-----------|-----------|-----------|
| F01 | InternalTags | Permite gestionar los tags internos dentro del sistema, los cuales son usados posteriormente para categorizar las publicaciones.  | F01_E1, F01_E2, F01_E3, F01_E4, F01_E5, F01_E6, F01_E7, F01_E8 |
| F02 | SignUp | Permite gestionar las suscripciones a los sitios publicados | F02_E1, F02_E2 |
| F03 | Views | Permite gestionar y organizar las vista para personalizar los filtros en las publicaciones | F03_E1, F03_E2 |

# Escenarios de prueba
| Indicador | Nombre | Funcionalidad | Descripción |
|-----------|-----------|-----------|-----------|
| F01_E1 | Crear tag interno con datos completos | F01_InternalTags | Creación de tags internos con datos completos. Para esto se ejecutan los pasos:<br><br>1. Acceder a la pestaña de _Internal Tags_<br>2. Ingresar la información<br>3. Guardar y validar tag guardado correctamente |
| F01_E2 | Crear tag interno con datos completos y descripción larga | F01_InternalTags | Creación de tags internos con datos correctos y descripción larga, en donde arroja un error debido a que la descripción cuenta con más de 500 caracteres. Para esto se ejecutan los pasos:<br><br>1. Acceder a la pestaña de _Internal Tags_<br>2. Ingresar la información<br>3. Guardar y validar error debido a que la descripción tiene más de 500 caracteres |
| F01_E3 | Crear tag interno con datos incompletos | F01_InternalTags | Creación de tags internos con datos incompletos, en donde arroja un error debido a que, para crear un tag, es necesario ingresar el nombre. Para esto se ejecutan los pasos:<br><br>1. Acceder a la pestaña de _Internal Tags_<br>2. Ingresar la información de slug y descripción<br>3. Guardar y validar error debido a que el nombre es un campo obligatorio |
| F01_E4 | Consultar tag creado | F01_InternalTags | Consulta de tags internos creados previamente. Para esto se ejecutan los pasos:<br><br>1. Acceder a la pestaña de _Internal Tags_<br>2. Verificar que la pestaña cuenta con los tags creados previamente |
| F01_E5 |  | F01_InternalTags |  |
| F01_E6 |  | F01_InternalTags |  |
| F01_E7 |  | F01_InternalTags |  |
| F01_E8 |  | F01_InternalTags |  |
| F02_E1 |  | F02_SignUp |  |
| F02_E2 |  | F02_SignUp |  |
| F02_E3 |  | F02_SignUp |  |
| F03_E1 |  | F03_Views |  |
| F03_E2 |  | F03_Views |  |
| F03_E3 |  | F03_Views |  |