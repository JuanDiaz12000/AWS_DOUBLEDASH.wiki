
Para los timelog y defectlog del equipo de desarrollo, se tomará como base las rúbricas establecidas por el estándar Personal Software Process (PSP). Ambos logs en combinación se llenarán utilizando los formatos C16, C14 y C18.

La cabecera del formato C16 estará compuesta por los siguientes elementos:
* Nombre del desarrollador
* Proyecto
* Líder
* Fecha de llenado
* Programa
* Lenguaje de programación

El contenido del formato C16 comprenderá las horas de trabajo que un desarrollador abarca para una tarea específica dentro del proyecto. Cada una de las filas representa una sección en el tiempo de trabajo del desarrollador, tomando en cuenta que PSP considera 8 horas laborales de lunes a viernes. Estará compuesto por los siguientes elementos:
* Fecha
* Hora de inicio
* Hora de terminación
* Tiempo de interrupción
* Tiempo real de trabajo
* Fase
* Comentarios

En la sección de comentarios se añadirá el motivo de los tiempos de interrupción durante el trabajo, en caso de no haber, es posible dejar esta sección vacía. Una vez llenada la tabla, se realizará una suma del tiempo de interrupción y el tiempo real trabajado. Arriba del apartado de conclusiones, se calculará el tiempo total estimado de trabajo durante los días que cubre el timelog, para realizar un análisis en el siguiente formato. 

Una vez terminado el formato C16, se continúa con el formato C14. El formato C14 está dividido en tres tablas principales. La primera está compuesta por las fases de la tarea a realizar:
* Análisis
* Diseño
* Programación
* Compilación
* Pruebas
* Documentación
* Postmortem
* Total

A cada una de las fases se les colocará un tiempo planeado en porcentaje, un tiempo estimado en minutos, y un tiempo real obtenido con los cálculos del formato C16. Las columnas de tiempo planeado y tiempo estimado se dejarán vacías para las secciones de documentación y postmortem. Una vez calculado el tiempo real y comparando con las estimaciones, se realizarán unas conclusiones para ajustar tiempos conforme a lo planeado. 

Una vez terminada esta primera tabla, se llenarán las secciones de defectos. Los defectos identificados durante el desarrollo se pondrán por fase en la tabla “Defectos identificados”, contando el número de defectos encontrados por fase. Finalmente, la tabla de “Defectos inyectados” contabilizará cuántos defectos deben ser corregidos en cuál fase de desarrollo.

Para terminar, el formato C18 será únicamente para los defectos. Estos serán descritos de forma ligeramente más detallada. La cabecera de este formato está compuesta por:
* Nombre
* Proyecto
* Líder
* Fecha
* Programa
* Lenguaje de programación

Se tendrá una tabla de referencia para asignar un número a los defectos.

![Tabla de Referencia para Asignación de Defectos](https://drive.google.com/file/d/1XklgmQ3XbYGfAVpbvJM2zVGDELu-NoQb/view?usp=sharing)

Para cada uno de los defectos, se llenará un apartado que contiene los siguientes campos:
* Fecha
* Número (obtenido con la tabla de referencia)
* Tipo
* Inyectado en
* Identificado en
* Tiempo empleado para su correción

Habiendo completado estos tres formatos, se subirán en un único archivo de Excel a una carpeta en Drive, la cual estará dividida por áreas que conforman al proyecto (interfaces gráficas, pantallas, etc). En estas carpetas se almacenarán los timelogs y defectlogs de cada uno de los miembros del equipo de desarrollo. Los timelogs se entregarán al terminar una sección del proyecto, o si es una sección más grande, una vez a la semana. 

