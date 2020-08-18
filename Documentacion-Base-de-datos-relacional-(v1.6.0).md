## Control de Versiones
Si vas a hacer una modificación al diagrama ER, llena el formato de control de versiones y modifica los templates correspondientes del diccionario de datos y descripción de tablas que se encuentran abajo, agrega una captura de pantalla del diagrama modificado. **No olvides cambiar al final del nombre de este documento la versión** _e.g Documentacion Base de datos relacional (vx.x.x)_.

| Usuario de Github | Aporte | Descripción | Versión |
|-|-|-|-|
|[@Sergio-DC], [@lalo1234321], [@VidalAlvarez]|Diseño del diagrama ER| Se dicutió acerca del diseño de la base de datos relacional | **v1.0.0-040820**|
| [@lalo1234321]|Se eliminó la tabla de couse_history| La relación entre el profesor y el curso se puede interpretar de dos formas respecto a las reglas de negocio:                                         1) El profesor puede crear uno o varios cursos.                                 2) El profesor ha impartido uno o varios cursos(implicitamente se entiende que el profesor ya tiene un historial de curso, por lo  tanto, se elimina la entidad intermediaria). | **v1.1.0-060820**|
|[@Sergio-DC] [@lalo1234321]| Modificaciones importantes  de la base de datos| La primera modificación que se realizó fue el cambio de nombre de la tabla FINAL_GRADE a  GRADE_REPORT, se analizó la relación entre GRADE_REPORT y EXAMINATION y se llegó a la conclusón de que la relación estabaa de más, de ésta forma sólo exisitiría la relación de FINAL_GRADE y STUDENT para poder acceder a todas la evaluaciones que realice y así obtener su boleta.| **v1.2.0-060820**|
|[@Sergio-DC],[@lalo1234321]|Se agregaron  entidades al modelo y cambios importantes en la base de datos|Se eliminó una de las dos relaciones que había entre PROFESOR Y COURSE, se agregaron 4 tablas: ANSWER,QUESTION,MODULE y GROUP_ACTIVITY |v1.3.0-070820|
|[@VidalAlvarez]|Se agregó la propiedades +codigo | Entidades Modificadas COURSE, GROUP, y STUDENT. Permitirá relacionar las entidades al ingresar al portal |v1.4.0-080820|
|[@lalo1234321]|Se agregaron campos a la tabla de curso|Se agregó el campo rating con el fin de calificar un curso y el campo de category fue añadido en esta versión para que un usuario pueda buscar un curso según su categoría.|v1.5.0-110820|
|[@lalo1234321],[@fernando3600]|Cambios importantes|Se cambio la clave foranea id_category por category |v1.5.0-150820|
|[@lalo1234321]|Cambios en la tabla STUDENT,modificaciones en todas las tablas y eliminación de tablas|Se renombró el campo id_student por id, además se cambió la propiedad primary foreign key por primary key, y se agregó un campo para el id_user que será la llave foránea de la relación entre user  y student. Las modificaciones que se realizaron en todas la tblas fueron en su campo de llave primaria fueron renombradas de id_nombreDeLaTabla a id, se eliminó la tabla de GROUP y STUDENT pasó a tener un relación de muchos a muchos con COURSE, por lo que se creó una nueva entidad de fungiera como unión de ambas tablas, la tabla tiene por nombre ENROLLMENT|v1.6.0-180820|

[@Sergio-DC]: https://github.com/Sergio-DC
[@VidalAlvarez]: https://github.com/ReynaldoAlvarez
[@lalo1234321]: https://github.com/lalo1234321
[@fernando3600]:https://github.com/fernando3600

## Diagrama Entidad Relación

[Link para editar el diagrama](https://app.lucidchart.com/invitations/accept/4e829d59-8b8f-448f-a828-7677a8c0870e)
![Diagrama-ER(v1 6 0) - Diagrama E-R](https://user-images.githubusercontent.com/64877172/90570073-a17cfb80-e174-11ea-8bf8-407bd09e90ec.png)


# Descripción de tablas

| NOMBRE DE TABLA | CLAVE PRIMARIA |  DESCRIPCIÓN |
|-|-|-|
| USER |id_user |Almacena el código (llave primaria), nombre, apellidos, email  y password del usuario. |
| PROFESOR |id_profesor |La tabla se encarga de guardar la información del id de un profesor y la valoración que tiene éste(Si es un buen o mal profesor) como referencias.|
| STUDENT| id_student | Esta tabla sólo se encargará de almacenar los identificadores de los estudiantes.|
| COURSE | id_course | Se retiene información a cerca de la llave primaria del curso, llave foránea del profesor, título o nombre de la asignatura, una breve descripción del curso, el temario, fecha de inicio, fecha de finalización, requerimientos y si es privado o público el curso.|
| TOPIC | id_topic | Nos ayuda a preservar información de la llave primaria de éste, la llave foránea del curso a la cual pertenece, y el nombre del tema o sección. |
| GROUP | id_group | Esta tabla mantendrá datos del grupo; el id primario, la llave foránea del estudiante y la llave foránea del course al que pertenece. | 
| EXAMINATION | id_examination | Nos ayuda a guardar toda la información referente a las pruebas aplicadas por un profesor; el id de la evaluación, la llave foránea del estudiante, la llave foránea del tema, el tipo de examen que se aplicará, nombre del examen, calificación y  la llave foránea de la calificación final | 
| FINAL_GRADE | id_final_grade | Esta tabla se encarga de la información de la calificación final de un estudiante, facilita a que persistan los siguientes datos; llave primaria de la calificación final, la llave foránea de la prueba, la llave foránea del estudiante, la calificación final y un campo para determinar si aprobó la materia. |
|QUESTION|id_question|Esta tabla hace que persista la información de una pregunta que forma ṕarte de un examen, los campos que tiene son su llave primaria, la llave foránea de la realción entre EXAMINATION y la tabla actual, el campo content es el apartado que guarda el contenido de la pregunta y el campo open_answer es donde se quedará guardada la respuesta correcta de la pregunta|
|ANSWER|NA|La tabla tiene tres campos, la llave foránea generada por la relación entre QUESTION y ANSWER|
|MODULE|id_module|Esta tabla la función de guardar los modulos o secciones en las cuales se dividirá un curso,tiene su llave primaria, una llave foránea de la tabla COURSE y la descripción de qué se va a tratar la unidad o modulo|
|GROUP_ACTIVITY|id_group_activity|La tabla almacena la informcaión de las actividades que creará un profesor en un curso, tiene su llave primaria, una llave foránea de la tabla MODULE, campos para el nombre de la actividad, las intrucciones para guiar a los alumnos, la calificación que obtendrá y una sección para las observaciones |


## Diccionario de Datos

###  USER
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|P|id_user|Integer|NULL|Almacena el código que identifica a cada usuario|

### STUDENT
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|PFK|id_student|Integer|NULL|Almacena el código que identifica a cada estudiante|

### PROFESSOR
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|PFK|id_professor|Integer|NULL|Almacena el código que identifica a cada profesor|
||valuation|Integer|Almacena la valoración que tiene un profesor|

### COURSE
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|PFK|id_course|Varchar(50)|NOT NULL|Almacena el código que identifica un curso|
|FK|id_professor|Integer|NOT NULL|Es el profesor que imparte el curso|
||title|Varchar(50)|NOT NULL|Nombre que describa el curso|
||description|Varchar(50)|NOT NULL|Almacena una descripción más detallada del curso|
||syllabus|Varchar(500)|NOT NULL|Almacena el temario del curso|
||start_date|Date|NULL|Almacena la fecha inicial del curso|
||end_date|Date|NULL|Almacena la fecha final del curso|
||requirements|Varvhar(50)|NOT NULL|**Este campo está en proceso de discusión**|
||isPrivate|Bool|NOT NULL|Bandera de estado que determina si el curso es privado o público **Este campo está en proceso de discusión**|


### COURSE_HISTORY
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|P|id_course_history|Integer|NOT NULL|**Este campo debe ser discutido**|
|FK|id_professor|Integer|NOT NULL|Profesor que impartió el curso|
||id_course|VARCHAR(50)|NOT NULL|Almacena el código que identifica a cada curso impartido por un profesor

### TOPIC
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|PK|id_topic|Integer|NOT NULL|Almacena el código que identifica un tema o módulo del curso|
|FK|id_course|VARCHAR(50)|NOT NULL|identificador del curso que determina 


### EXAMINATION
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|PK|id_examination|Integer|NOT NULL|falta descripción|
|FK|id_student|Integer|NOT NULL|falta descripción|
|FK|id_topic|Integer|NOT NULL|falta descripción|
||tipo|Varchar(50)|NOT NULL|falta descripción|
||name|Varchar(50)|NOT NULL|falta descripción|
||grade|Double|NOT NULL|falta descripción|
|FK|id_grade|Integer|NOT NULL|falta descripción|

### Tabla GROUP
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|PK|id_group|Integer|NOT NULL|Almacena el código que identifica a un grupo|
|FK|id_student|Integer|NOT NULL|Estudiante que esta en el grupo|
|FK|id_course|Varchar(50)|NOT NULL|Curso que se imparte en el grupo|

### FINAL_GRADE
|Clave|Campo|Tipo de Atributo|Es Nulo|Descripción|
|-|-|-|-|-|
|PK|id_grade|Integer|NOT NULL|Almacena el código que identifica a una boleta|
|FK|id_examination|Integer|NOT NULL|test/pruebas presentadas por el alumno para poder realizar el calculo del promedio final|
|FK|id_student|Integer|NOT NULL|Almacena al estudiante que es dueño de la boleta|
||final_grade|Double|NOT NULL|Almacena el promedio final de un curso|
||isApproved|Bool|NOT NULL|Bandera que determina si el alumno aprobó o no un curso|


