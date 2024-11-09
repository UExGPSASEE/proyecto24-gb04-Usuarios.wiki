## **Objetivos del sprint**

Desarrollar las funcionalidades, el HTML y el CSS de interacción con contenido multimedia para permitir que los usuarios suban, visualicen y gestionen vídeos en su perfil, así como interactuar mediante comentarios y "me gusta". También, se debe realizar el refinamiento del backlog, así como realizar la retrospectiva del sprint anterior para mejorar el flujo de trabajo en equipo.

## **Especificaciones de historias de usuarios** 

- **HU2. Visualizar contenido.** 

  - Descripción:Como usuario me gustaría tener la posibilidad de visualizar cualquier tipo de contenido.

  - Criterios de aceptación: 

    - El usuario debe poder visualizar su perfil. 

    - El usuario debe poder visualizar los vídeos de su perfil. 

  - Puntos de historia o estimación: 5 horas. 

  - Desglose por tareas: 

    - **SB1-HU2. Crear HTML**: 30 minutos. Asignación: Milagros Tejado García. 

    - **SUB2-HU2. Crear CSS:** 30 minutos. Asignación: Carlos García Sánchez. 

    - **SUB3-HU2. Crear/Modificar la API para obtener el contenido desde el servidor(Back-end)**: 2 horas. Asignación: Juan Manuel Mayo Beltrán. 

    - **SUB4-HU2. Conectar el Front-End con el Back-end (integración):** 1 hora. Asignación: Javier Chacón Milán. 

    - **SUB5-HU2. Optimizar el rendimiento de la carga del contenido:** 1 hora. Asignación: Nicolás Benito Benito. 

- **H3. Subir vídeos.** 

  - Descripción: Como usuario me gustaría poder subir videos a mi perfil.

  - Criterios de aceptación: 

    - El usuario debe poder subir los vídeos a la plataforma. 

    - El usuario debe poder subir los vídeos en el formato permitido. 

    - El usuario debe poder subir solo los vídeos menores que el límite de tamaño permitido. 

  - Puntos de historia o estimación: 5 horas. 

  - Desglose por tareas: 

    - **SB1-HU3. Diseño de la página html correspondiente**: 30 minutos. Asignación: Carlos García Sánchez. 

    - **SB2-HU3. Aplicación de estilo css a la página de subida:** 30 minutos. Asignación: Milagros Tejado García. 

    - **SB3-HU3. Creación del Back-End en relación a la recepción y manejo del video subido:** 1 hora y 30 minuto. Asignación: Nicolás Benito Benito.

    - **SB4-HU3. Gestión de la base de datos:** 30 minutos. Asignación: Javier Chacón Milán.

    - **SB5-HU3. Conexión entre Front-End y Back-End:** 1 hora. Asignación: Juan Manuel Mayo Beltrán. 

- **HU4. Escribir comentarios.** 

  - Descripción: Como usuario me gustaría poder escribir comentarios.

  - Criterios de aceptación: 

    - El usuario debe poder escribir comentarios en los vídeos.  

    - El usuario debe poder enviar el comentario.  

    - El usuario debe escribir el comentario de menor tamaño que el límite de tamaño del comentario. 

  - Puntos de historia o estimación: 5 horas. 

  - Desglose por tareas: 

    - **SUB1-HU4. Creación del HTML asociado**: 45 minutos. Asignación: Milagros Tejado García. 

    - **SUB2-HU4. Creación de la hoja de estilo CSS asociada:** 45 minutos. Asignación: Carlos García Sánchez.

    - **SUB3-HU4. Desarrollo de las tareas de los endpoint:** 1 hora. Asignación: Javier Chacón Milán.  

    - **SUB4-HU4. Creación de la BD asociada:** 30 minutos. Asignación: Nicolás Benito Benito.

    - **SUB5-HU4. Creación de las Tablas de la BD:** 30 minutos. Asignación: Juan Manuel Mayo Beltrán.

    - **SUB6-HU6. SUB6-HU4. Establecimiento de la conexión con la BD asociada:** 1 hora. Asignación: Juan Manuel Mayo Beltrán. 

- **HU5. Previsualizar contenido.**

  - Descripción: Como usuario  me gustaría previsualizar el contenido para decidir si consumirlo.

  - Criterios de aceptación: 

    - El usuario debe poder pasar el cursor sobre miniaturas de los vídeos para activar la previsualización.  

    - El vídeo debe reproducirse 5 o 10 segundos, automáticamente sin que el usuario tenga que hacer clic.  

    - Si el usuario hace clic en la previsualización, el vídeo se reproducirá en la pantalla de reproducción. 

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SUB1-HU5. Creación del HTML asociado**: 30 minutos. Asignación: Milagros Tejado García. 

    - **SUB2-HU5. Creación de la hoja de estilo CSS asociada:** 30 minutos. Asignación: Carlos García Sánchez.

    - **SUB3-HU5. Desarrollo de las tareas de los endpoint:** 1 hora y 30 minutos. Asignación: Nicolás Benito Benito.

    - **SUB4-HU5. Establecimiento de la conexión con la BD asociada:** 30 minutos. Asignación: Javier Chacón Milán. 

* **HU16. Ver los comentarios..** 

  - Descripción: Como usuario me gustaría ver los comentarios que tiene el vídeo.

  - Criterios de aceptación: 

    - El usuario debe poder acceder a los comentarios.  

    - El usuario debe poder visualizar los comentarios.  

    - Los comentarios se deben cargar de forma rápida y sin problemas. 

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SUB1-HU16. Diseñar el HTML asociado**: 45 minutos. Asignación: Carlos García Sánchez. 

    - **SUB2-HU16. Realizar el CSS asociado:** 45 minutos. Asignación: Milagros Tejado García.

    - **SUB3-HU4. Desarrollo de las tareas de los endpoint:** 1 hora. Asignación: Javier Chacón Milán.  

    - **SUB4-HU16. Conectar frontend y backend:** 30 minutos. Asignación: Juan Manuel Mayo Beltrán. 

* **HU18. Editar datos vídeo.**

  - Descripción: Como usuario quiero poder editar los datos de un video que he subido.

  - Criterios de aceptación: 

    - El usuario debe poder acceder a la edición de datos. 

    - El usuario debe poder modificar los campos editables. 

    - El sistema debe validar los campos.

    - Se deben guardar los cambios realizados. 

    - Cuando se terminen de editar se debe poner un mensaje de éxito o fracaso si no se han validado.  

  - Puntos de historia o estimación: 5 horas. 

  - Desglose por tareas: 

    - **SUB1-HU18. Crear código HTML asociado**: 30 minutos. Asignación: Milagros Tejado García. 

    - **SUB2-HU18. Aplicar estilo CSS asociado:** 30 minutos. Asignación: Carlos García Sánchez. 

    - **SUB3-HU18. Desarrollo del backend para editar los datos del vídeo:** 2 horas. Asignación: Javier Chacón Milán.

    - **SUB4-HU18. Conectar el frontend con el backend:** 1 hora. Asignación: Juan Manuel Mayo Beltrán.

    - **SUB5-HU18. Crear la base de datos y las tablas:** 1 hora. Asignación: Nicolás Benito Benito.

* **HU19. Dar me gusta.**

  - Descripción: Como usuario quiero dar me  gusta sobre los vídeos que visualice.

  - Criterios de aceptación: 

    - El usuario debe poder acceder al botón “me gusta”. 

    - El usuario debe poder dar “me gusta” a un vídeo haciendo clic en el botón correspondiente. 

    - El usuario debe poder quitar el “me gusta”.

    - Se debe poder visualizar el número de “me gusta”. 

    - Después de dar “me gusta” debe aparecer un cambio visual en el botón para saber si le has dado “me gusta” o no.  

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SB1-HU19. Creación del html correspondiente**: 30 minutos. Asignación: Carlos García Sánchez. 

    - **SB2-HU19. Aplicar estilo css para el botón de 'me gusta':** 30 minutos. Asignación: Milagros Tejado García. 

    - **SB3-HU19. Gestionar la ruta en el Back-End para manejar la solicitud de 'me gusta':** 1 hora. Asignación: Javier Chacón Milán.

    - **SB4-HU19. Gestionar la base de datos:** 15 minutos. Asignación: Juan Manuel Mayo Beltrán.

    - **SB5-HU19. Creación de las Tablas de la BD:** 30 minutos. Asignación: Nicolás Benito Benito.

    - **SB6-HU19. Establecer conexión con la base de datos.:** 15 minutos. Asignación: Nicolás Benito Benito.


## **Estimación del trabajo**

Esta tabla especifica el tiempo necesario para realizar cada historia de usuario así como para las tareas de la gestión del sprint y refinamiento del backlog:


|                               |         |         |         |         |         |         |                |
| ----------------------------- | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :------------: |
| **HU**                        | **SB1** | **SB2** | **SB3** | **SB4** | **SB5** | **SB6** | **HORA/TAREA** |
| HU2. Visualizar contenido.    |   30m   |   30m   |    2h   |    1h   |    1h   |         |       5h       |
| HU3. Subir vídeos.            |   30m   |   30m   |  1h 30m |   30m   |    1h   |         |       4h       |
| HU4. Escribir comentarios     |   45m   |   45m   |  1h 30m |   30m   |   30m   |    1h   |       5h       |
| HU5. Previsualizar contenido. |   30m   |   30m   |  1h 30m |   30m   |         |         |       3h       |
| HU16. Ver los comentarios.    |   30m   |   30m   |   30m   |  1h 30m |         |         |       3h       |
| HU18. Editar datos vídeo.     |   30m   |   30m   |    2h   |   1h    |    1h   |         |       5h       |
| HU19. Dar me gusta.           |   30m   |   30m   |    1h   |   15m   |   30m   |   15m   |       3h       |
| **MGT**                       | **SB1** | **SB2** | **SB3** | **SB4** | **SB5** | **SB6** | **HORA/TAREA** |
| MGT1-Refinamiento del Backlog |   30m   |   30m   |    -    |    -    |    -    |    -    |       1h       |
| MGT2-Planificación del sprint |   10m   |   25m   |   25m   |    -    |    -    |    -    |       1h       |
| MGT3-Revisión del sprint      |   30m   |   30m   |    -    |    -    |    -    |    -    |       1h       |
| MGT4-Retrospectiva del sprint |   15m   |   15m   |   15m   |   15m   |    -    |    -    |       1h       |
| **TOTAL HORAS**               |   32h   |         |         |         |         |         |                |

- **Capacidad del equipo:** Las horas totales por día es de 14 horas por lo que las horas de cada sprint dedicadas al proyecto serán 42 horas.

- **Estimación de tareas:** Las horas totales de esfuerzo en el primer sprint son 32 horas. No excede la capacidad del equipo.

Estas 32 horas de esfuerzo se dividirán en 3 días a lo largo de la semana, correspondiente al sprint 2. Estos días de trabajo serán asignados el lunes, miércoles y sábado.

Las tareas a realizar cada día son: 

**Lunes:** Se comenzará con la realización del sprint planning,al igual que la documentación, y se tendrá en cuenta la estimación del trabajo del sprint.

**Miércoles:** Se realizará la creación del html, css, backend y se gestionarán las bases de datos de las historias de usuario relacionadas con la visualización del contenido, dar ‘me gusta’ y escribir comentarios.

**Sábado:** Se implementará el html, css y backend de las historias de usuario que tienen que ver con la subida y edición de cada uno de los vídeos del perfil de cada usuario. Además se hará posible la vista de la previsualización de cada contenido y de la visualización de los comentarios de cada usuario.

|                |                                                                                                           |                       |                         |                        |
| :------------: | :-------------------------------------------------------------------------------------------------------: | :-------------------: | :---------------------: | :--------------------: |
| **Integrante** |                                          **Subtareas a realizar**                                         | **Esfuerzo empleado** | **Esfuerzo disponible** | **¿Excede capacidad?** |
|      MILA      |     HU2-SUB1 HU3-SUB2HU4-SUB1HU5-SUB1HU16-SUB2HU18-SUB1MGT2-SUB1 MGT2-SUB2MGT2-SUB3MGT3-SUB1MGT3-SUB2     |           2h          |          8,25h          |           NO           |
|      JAVI      | HU2-SUB4 HU3-SUB4HU4-SUB3HU5-SUB4HU16-SUB3HU18-SUB3MGT1-SUB1MGT2-SUB2MGT4-SUB1MGT4-SUB2MGT4-SUB3MGT4-SUB4 |         3,25h         |            9h           |           NO           |
|     NICOLÁS    |                                 HU2-SUB5 HU3-SUB3HU4-SUB4HU5-SUB3HU18-SUB5                                |         3,25h         |           7,5h          |           NO           |
|     CARLOS     |                           HU2-SUB2 HU3-SUB1   HU4-SUB2HU5-SUB2HU16-SUB1 HU18-SUB2                         |         3,25h         |          8,25h          |           NO           |
|     JUANMA     |                            HU2-SUB3HU3-SUB5 HU4-SUB5HU4-SUB6 HU16-SUB4HU18-SUB4                           |         4,25h         |            9h           |           NO           |

La suma de todas las estimaciones de esfuerzo dan un total de 32 horas y la suma del esfuerzo disponible es de 42 horas. Por tanto se puede asegurar que la suma de las estimaciones no supera la capacidad del equipo.

## **Definición del Criterio de Hecho**

Para definir el Criterio de Hecho (DoD) para cada historia de usuario se deben seguir estos criterios de aceptación.

1. **HU2. Visualizar contenido.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la visualización del perfil y los vídeos. 

   - Manejo de errores.

   - Código revisado y aprobado en la revisión de pares.

   - Documentación actualizada sobre la funcionalidad de visualización de contenido.

   - Demostración de la funcionalidad en el entorno de pruebas.

   - Optimización del rendimiento completada y validada.

2. **HU3. Subir vídeos.**  

   - Pruebas unitarias y de integración realizadas y aprobadas para subir vídeos.

   - Validación del formato de vídeo y tamaño, para comprobar que se permiten los formatos soportados y asegurarse de que no supera el tamaño límite.

   - Revisión de código completada y aprobación en la revisión de pares.

   - Gestión de errores y notificaciones para informar al usuario en caso de que el vídeo no tenga el formato o tamaño adecuado.

   - Documentación actualizada sobre la funcionalidad de subida de vídeos. 

   - Pruebas de rendimiento realizadas y demostración en el entorno de pruebas realizadas. 

3. **HU4. Escribir comentarios.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de escribir y enviar comentarios. 

   - Validación de la longitud del comentario.

   - Manejo de errores para el caso de que el comentario no pueda enviarse o exceda el tamaño permitido. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

4. **HU5. Previsualizar contenido.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de previsualizar contenido. 

   - Validación del tiempo de previsualización para asegurar que el vídeo se reproduzca entre 5 y 10 segundos al pasar el cursor sobre la miniatura.

   - Funcionalidad de clic en la previsualización para redirigir al usuario a la ventana de reproducción del vídeo. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

5. **HU16. Ver los comentarios.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de ver los comentarios. 

   - Verificación de carga rápida de los comentarios.

   - Gestión de errores y notificaciones para informar al usuario en caso de error. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

6. **HU18. Editar datos vídeo.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de editar los datos del vídeo. 

   - Validación de los campos editables, para asegurar que se cumplen los requisitos. 

   - Gestión de errores y notificaciones para informar al usuario en caso de error. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

7. **HU19. Dar me gusta.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de dar “me gusta” a un vídeo. 

   - Validación de la interacción para asegurar que el usuario pueda dar “me gusta”, se actualice el contador de “me gusta” en tiempo real y cambie visualmente el botón. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas.

## **Sprint Planning**

<!--StartFragment-->

<!--StartFragment-->

<!--StartFragment-->

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nº Sprint**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Fecha inicio**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 4/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Fecha fin**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 11/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Miembros**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| • Nicolás Benito Benito<br/>• Javier Chacón Milán<br/>• Carlos García Sánchez<br/>• Milagros Tejado García                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Objetivos**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| • Realización de los commits con git<br/>• Realización del sprint planning<br/>• Retrospectiva del sprint<br/>• Refinamiento del backlog<br/>• El usuario debe poder visualizar el contenido en su perfil<br/>• El usuario debe poder subir vídeos a su perfil<br/>• El usuario debe escribir comentarios en los vídeos<br/>• El usuario debe previsualizar el contenido de los vídeos<br/>• El usuario debe tener la posibilidad de editar los datos de los vídeos.<br/>• El usuario tendrá la opción de dar ‘me gusta’ a los vídeos.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Pila de producto**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| • HU2. Visualizar contenido. <br/>• HU3. Subir vídeos. <br/>• HU4. Escribir comentarios. <br/>• HU5. Ver los comentarios. <br/>• HU16. Ver los comentarios. <br/>• HU18. Editar datos vídeo. <br/>• HU19. Dar me gusta.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Organización/día**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Lunes**<br/>• Realización de Sprint Planning <br/>• Documentación del Sprint Planning<br/>• Estimación de trabajo del sprint. <br/><br/>**Miércoles**<br/>• Implementación de HU2:<br/>Creación del HTML.<br/>Estilo CSS.Crear/Modificar la API para obtener el contenido desde el servidor.<br/>Conectar el Front-End con el Back-end.<br/>Optimizar el rendimiento de la carga del contenido.<br/><br/>• Implementación de HU4:Creación del HTML. <br/>Estilo CSS.Desarrollo de las tareas de los endpoint.<br/>Creación de la BD asociada.<br/>Creación de las Tablas de la BD. <br/>Establecimiento de la conexión con la BD asociada. <br/><br/>• Implementación de HU19:<br/>Creación del HTML <br/>Estilo CSS.<br/>Gestionar la ruta en el Back-End para manejar la solicitud de 'me gusta'.<br/>Gestionar la base de datos.<br/>Creación de las Tablas de la BD. <br/>Establecimiento de la conexión con la BD asociada.<br/><br/>**Sábado**<br/>• Implementación de HU16.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Conectar los comentarios con la base de datos. <br/>Conectar el Front-End con el Back-End. <br/><br/>• Implementación de HU5.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Desarrollo de las tareas de los endpoint. <br/>Establecimiento de la conexión con la BD asociada.<br/><br/>• Implementación de HU3.<br/>Creación del HTML. <br/>Estilo CSS.<br/>Creación del Back-End en relación a la recepción y manejo del video subido. <br/>Gestión de la base de datos. <br/>Conexión entre Front-End y Back-End. <br/><br/>• Implementación de HU18.<br/>Creación del HTML. <br/>Estilo CSS.<br/>Desarrollo del backend para editar los datos del vídeo.<br/>Conectar el frontend con el backend.<br/>Conexión entre Front-End y Back-End.<br/>Crear la base de datos y las tablas.  |
| **Hora reunión/día**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Lunes - 17:30 - 19:30<br/>Miércoles - 10:30 - 14:00<br/>Sábado - 10:30 - 14:00                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

<!--EndFragment-->

<!--EndFragment-->

<!--EndFragment-->

<!--StartFragment-->

## **Sprint Review**

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nº Sprint**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Fecha inicio**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 04/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Fecha fin**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 11/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Miembros**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| • Nicolás Benito Benito<br/>• Javier Chacón Milán<br/>• Carlos García Sánchez<br/>• Milagros Tejado García                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Objetivos**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Desarrollar las funcionalidades, el HTML y el CSS de interacción con contenido multimedia para permitir que los usuarios suban, visualicen y gestionen vídeos en su perfil, así como interactuar mediante comentarios y "me gusta". También, se debe realizar el refinamiento del backlog, así como realizar la retrospectiva del sprint anterior para mejorar el flujo de trabajo en equipo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Resultados del Sprint**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Feedback del equipo**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Tareas Completadas (Estado : Finalizado)**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| • Realización de Sprint Planning <br/>• Documentación del Sprint Planning<br/>• Estimación de trabajo del sprint. <br/><br/>• Implementación de HU2:<br/>Creación del HTML.<br/>Estilo CSS.Crear/Modificar la API para obtener el contenido desde el servidor.<br/>Conectar el Front-End con el Back-end.<br/>Optimizar el rendimiento de la carga del contenido.<br/><br/>• Implementación de HU4:Creación del HTML. <br/>Estilo CSS.Desarrollo de las tareas de los endpoint.<br/>Creación de la BD asociada.<br/>Creación de las Tablas de la BD. <br/>Establecimiento de la conexión con la BD asociada. <br/><br/>• Implementación de HU19:<br/>Creación del HTML <br/>Estilo CSS.<br/>Gestionar la ruta en el Back-End para manejar la solicitud de 'me gusta'.<br/>Gestionar la base de datos.<br/>Creación de las Tablas de la BD. <br/>Establecimiento de la conexión con la BD asociada.<br/>• Implementación de HU16.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Conectar los comentarios con la base de datos. <br/>Conectar el Front-End con el Back-End. <br/><br/>• Implementación de HU5.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Desarrollo de las tareas de los endpoint. <br/>Establecimiento de la conexión con la BD asociada.<br/><br/>• Implementación de HU3.<br/>Creación del HTML. <br/>Estilo CSS.<br/>Creación del Back-End en relación a la recepción y manejo del video subido. <br/>Gestión de la base de datos. <br/>Conexión entre Front-End y Back-End. <br/><br/>• Implementación de HU18.<br/>Creación del HTML. <br/>Estilo CSS.<br/>Desarrollo del backend para editar los datos del vídeo.<br/>Conectar el frontend con el backend.<br/>Conexión entre Front-End y Back-End.<br/>Crear la base de datos y las tablas.  |
| **Tareas Incompletas (Estado: En proceso/Sin comenzar)**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Acciones a tomar para los siguientes sprints**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

<!--EndFragment-->

<!--StartFragment-->

|   |
| - |
|   |


## **Actas de reunión**

<!--StartFragment-->

|                                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ACTA DE REUNIÓN**                                                                                                                                                                                                                                          |
| **FECHA**                                                                                                                                                                                                                                                    |
| 04/11/24 - 17:30                                                                                                                                                                                                                                             |
| **INTEGRANTES**                                                                                                                                                                                                                                              |
| • Nicolás Benito Benito<br/>• Javier Chacón Milán<br/>• Carlos García Sánchez<br/>• Milagros Tejado García <br/>• Juan Manuel Mayo Beltrán                                                                                                                                                             |
| **TEMAS A TRATAR**                                                                                                                                                                                                                                           |
| • Sprint review del primer sprint. <br/>• Sprint retrospective del primer sprint. <br/>• Sprint planning del segundo sprint. <br/>• Documentación guía de estilos para CSS en la wiki.                                                                                      |
| **CONCLUSIONES/CORRECCIONES A REALIZAR**                                                                                                                                                                                                                     |
| • Añadir feature a la rama de gitHub, para tener las tareas agrupadas. <br/>• Poner las horas que se ha tardado en cada tarea en Jira. <br/>• Mirar vídeo de los commits. <br/>• Correo al profesor para saber qué hacer con los commits ya realizados y no pasados a Jira. |

\
\
\
\
\
\


|                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ACTA DE REUNIÓN**                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **FECHA**                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 06/11/24 - 17:30                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **INTEGRANTES**                                                                                                                                                                                                                                                                                                                                                                                                                        |
| • Nicolás Benito Benito<br/>• Javier Chacón Milán<br/>• Carlos García Sánchez<br/>• Milagros Tejado García <br/>• Juan Manuel Mayo Beltrán                                                                                                                                                                                                                                                                                                          |
| **TEMAS A TRATAR**                                                                                                                                                                                                                                                                                                                                                                                                                     |
| • Solucionar vinculación de commits con Jira<br/>• Preparar el repositorio remoto<br/>• Comenzar con Sprint 2 tras finalizar el 1 en Jira<br/>• Creación de un nuevo repositorio para el componente de vídeos<br/>• Revisión de HTML y CSS creados                                                                                                                                                                                                         |
| **CONCLUSIONES/CORRECCIONES A REALIZAR**                                                                                                                                                                                                                                                                                                                                                                                               |
| • Tras la aclaración con el profesorado, se nos indicó realizar de nuevo los commits en el repositorio remoto vinculando adecuadamente con Jira.<br/>• El repositorio remoto deberá tener los nombres de ramas y mensajes de commits como es indicado en las prácticas.<br/>• Crear un nuevo repositorio para el componente de vídeos y añadir a los miembros del equipo• Comprobar que se cumple la guía para estilos en los css y html creados |

<!--EndFragment-->

<!--EndFragment-->


Terminar Sprint review 
Sprint retrospective
Terminar Actas de reunión