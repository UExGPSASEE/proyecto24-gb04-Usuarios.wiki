## **Objetivos del sprint**

Desarrollar las funcionalidades, el HTML y el CSS de la página principal, basada en las diferentes recomendaciones que un usuario puede recibir: top vídeos, ordenación de vídeos según el género y recomendaciones de video dependiendo de los seguidos. Además, se debe tener en cuenta el historial de vídeos con el objetivo de  encontrar de forma sencilla los vídeos que se han visto anteriormente. También, se debe realizar el refinamiento del backlog, así como realizar la retrospectiva del sprint anterior para mejorar el flujo de trabajo en equipo.


## **Especificaciones de historias de usuarios** 

- **HU10. Top vídeos.** 

  - Descripción:Como usuario querría que en la pantalla de inicio aparezca un top de los vídeos más vistos del mes/semana  y poder personalizar ese top según el país o el continente.

  - Criterios de aceptación: 

    -El usuario debe poder visualizar la lista de vídeos. 

    -El usuario debe poder visualizar los vídeos ordenados por el top.

    -El usuario debe poder interaccionar con cada vídeo del top.
 

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SUB1-HU10. Creación del HTML asociado**: 30 minutos. Asignación: Milagros Tejado García. 

    - **SUB2-HU10. Creación de la hoja de estilo CSS asociada:** 30 minutos. Asignación: Carlos García Sánchez. 

    - **SUB3-HU10. Desarrollo de las tareas de los endpoint:**: 1 horas. Asignación: Juan Manuel Mayo Beltrán. 

    - **SUB4-HU10. Desarrollo del intercambio de información entre microservicios:** 1 hora. Asignación: Javier Chacón Milán. 


- **HU11. Recomendaciones inicio.** 

  - Descripción: Como usuario me gustaría que en la página de inicio apareciesen recomendaciones según los vídeos que haya visualizado.

  - Criterios de aceptación: 

    - El usuario debe poder ver las recomendaciones basadas en los vídeos visualizados. 

    -Se deben actualizar las recomendaciones según los vídeos que vaya viendo.Se deben actualizar las recomendaciones según los vídeos que vaya viendo. 

    -Debe haber diversidad en las recomendaciones. 

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SB1-HU11. Crear el HTML**: 30 minutos. Asignación: Carlos García Sánchez. 

    - **SB2-HU11. Crear CSS:** 30 minutos. Asignación: Milagros Tejado García. 

    - **SB3-HU3. SB3-HU11. Implementar la lógica de visualización y actualización dinámica de recomendaciones:** 30 minutos. Asignación: Nicolás Benito Benito.

    - **SB4-HU11. Crear/Modificar la API para obtener las recomendaciones desde el servidor (Back-end):** 1 hora . Asignación: Javier Chacón Milán.

    - **SB5-HU11.Conectar el Front-end con el Back-end:** 30 minutos. Asignación: Juan Manuel Mayo Beltrán. 

- **HU12. Ver historial.** 

  - Descripción: Como usuario me gustaría ver mi historial de vídeos visualizados para poder encontrar de forma sencilla vídeos que he visto anteriormente

  - Criterios de aceptación: 

    - El usuario debe poder acceder y ver el historial.   

    - El usuario debe poder reproducir desde el historial.   

    - El usuario debe poder ver el historial actualizado con cada vídeo que ve

  - Puntos de historia o estimación: 5 horas. 

  - Desglose por tareas: 

    - **SUB1-HU4. Crear HTML**: 30 minutos. Asignación: Milagros Tejado García. 

    - **SUB2-HU4. Crear CSS** 30 minutos. Asignación: Carlos García Sánchez.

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

