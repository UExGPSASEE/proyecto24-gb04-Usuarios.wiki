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
