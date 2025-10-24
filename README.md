# -S15-Normalizaci-n-de-Bases-de-Datos
Durante el proceso de normalización de la tabla Registro_Cursos, se aplicaron de forma progresiva las tres primeras formas normales (1NF, 2NF y 3NF) con el objetivo de obtener un modelo de datos estructurado.

# En la Primera Forma Normal (1NF), el principal reto fue eliminar los valores multivaluados. La tabla original contenía listas de estudiantes y correos dentro de una sola celda, lo cual impedia identificar claramente a cada registro. Al dividir estos datos en filas individuales se logro que todos los valores fueran unicos, cumpliendo la primera regla de normalización.

# En la Segunda Forma Normal (2NF), se identificaron dependencias parciales: algunos campos dependían solo de una parte de la clave compuesta (por ejemplo, el nombre del curso dependía del curso, no del estudiante). Para resolverlo, se separaron las entidades principales: Profesor, Curso y Estudiante, además se creo una tabla intermedia Curso_Estudiante para representar la relación muchos a muchos. Con esto, se eliminó la duplicidad de información y se logró una estructura más lógica.

# En la Tercera Forma Normal (3NF), se abordaron las dependencias transitivas. Se observó que el campo Facultad dependía del curso, no directamente de la clave primaria. Por ello, se creó una nueva entidad Facultad, logrando que cada tabla dependiera únicamente de su clave principal. Esto permitió una base de datos más coherente y sin redundancias indirectas.

En conclusión, el proceso de normalización transformó una tabla inicial desorganizada en un modelo relacional limpio, escalable y eficiente.
