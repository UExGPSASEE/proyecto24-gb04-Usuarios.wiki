## **Objetivos del sprint**

Desarrollar las funcionalidades, el HTML y el CSS de la página principal, basada en las diferentes recomendaciones que un usuario puede recibir: top vídeos, ordenación de vídeos según el género y recomendaciones de video dependiendo de los seguidos. Además, se debe tener en cuenta el historial de vídeos con el objetivo de  encontrar de forma sencilla los vídeos que se han visto anteriormente. También, se debe realizar el refinamiento del backlog, así como realizar la retrospectiva del sprint anterior para mejorar el flujo de trabajo en equipo.


## **Especificaciones de historias de usuarios** 

<!--StartFragment-->

- **HU10. Top vídeos.** 

  - Descripción:Como usuario querría que en la pantalla de inicio aparezca un top de los vídeos más vistos del mes/semana  y poder personalizar ese top según el país o el continente.

  - Criterios de aceptación: 

    - El usuario debe poder visualizar la lista de vídeos. 

    - El usuario debe poder visualizar los vídeos ordenados por el top.

    - El usuario debe poder interaccionar con cada vídeo del top.  

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SUB1-HU10. Creación del HTML asociado**: 30 minutos. Asignación: Carlos García Sánchez.

    - **SUB2-HU10. Creación de la hoja de estilo CSS asociada:** 30 minutos. Asignación: Milagros Tejado García.  

    - **SUB3-HU10. Desarrollo de las tareas de los endpoint**: 1 hora y 30 minutos. Asignación: Juan Manuel Mayo Beltrán. 

    - **SUB4-HU10. Desarrollo del intercambio de información entre microservicios:** 30 minutos. Asignación: Nicolás Benito Benito.

- **HU11. Recomendaciones inicio.** 

  - Descripción: Como usuario me gustaría que en la página de inicio apareciesen recomendaciones según los vídeos que haya visualizado.

  - Criterios de aceptación: 

    - El usuario debe poder ver las recomendaciones basadas en los vídeos visualizados. 

    - Se deben actualizar las recomendaciones según los vídeos que vaya viendo. 

    - Debe haber diversidad en las recomendaciones. 

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SB1-HU11. Crear el HTML**: 30 minutos. Asignación: Milagros Tejado García.

    - **SB2-HU11. Crear CSS:** 30 minutos. Asignación: Carlos García Sánchez. 

    - **SB3-HU11. Implementar la lógica de visualización y actualización dinámica de recomendaciones:** 30 minutos. Asignación: Juan Manuel Mayo Beltrán.

    - **SB4-HU11. Crear/Modificar la API para obtener las recomendaciones desde el servidor (Back-end):** 1 hora. Asignación: Javier Chacón Milán.

    - **SB5-HU11.Conectar el Front-end con el Back-end:** 30 minutos. Asignación:  Nicolás Benito Benito.

* **HU12. Ver historial.** 

  - Descripción:  Como usuario me gustaría ver mi historial de vídeos visualizados para poder encontrar de forma sencilla vídeos que he visto anteriormente.

  - Criterios de aceptación: 

    - El usuario debe poder acceder y ver el historial.  

    - El usuario debe poder reproducir desde el historial.  

    - El usuario debe poder ver el historial actualizado con cada vídeo que ve. 

  - Puntos de historia o estimación: 5 horas. 

  - Desglose por tareas: 

    - **SUB1-HU12.Crear HTML**: 30 minutos. Asignación: Carlos García Sánchez.

    - **SUB2-HU12. Crear CSS:** 30 minutos. Asignación: Milagros Tejado García.

    - **SUB3-HU12. Crear/Modificar API para obtener historial:** 2 horas. Asignación: Javier Chacón Milán. 

    - **SUB4-HU12. Conectar el Front-End con el Back-End:** 1 hora. Asignación: Juan Manuel Mayo Beltrán.

    - **SUB5-HU12. Implementar almacenamiento y gestión del historial en el Back-End:** 1 hora. Asignación: Nicolás Benito Benito. 

* **HU13. Ver visualizaciones.**

  - Descripción: Como usuario me gustaría poder ver las visualizaciones que tiene el vídeo.

  - Criterios de aceptación: 

    - El usuario debe poder ver el contador de visualizaciones.  

    - El usuario debe poder ver las actualizaciones en tiempo real.  

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SUB1-HU13. Crear diseño HTML asociado**: 30 minutos. Asignación: Milagros Tejado García. 

    - **SUB2-HU13. Aplicar CSS asociado:** 30 minutos. Asignación: Carlos García Sánchez.

    - **SUB3-HU13. Desarrollo del backend:** 2 horas. Asignación: Juan Manuel Mayo Beltrán. 

    - **SUB4-HU13. Conectar backend y frontend:** 1 hora. Asignación: Javier Chacón Milán. 

    - **SUB5-HU13. Crear la base de datos y tablas:** 1 hora. Asignación: Nicolás Benito Benito.

- **HU14. Ordenación por género.**  

  - Descripción: Como usuario me gustaría que apareciesen los vídeos ordenados por género.

  - Criterios de aceptación: 

    - El usuario debe poder seleccionar y visualizar los vídeos por género específicos que desee.  

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SUB1-HU14. Diseño del código HTML asociado**: 30 minutos. Asignación: Carlos García Sánchez. 

    - **SUB2-HU14. Aplicar CSS asociado:** 30 minutos. Asignación: Milagros Tejado García.

    - **SUB3-HU14. Desarrollo del backend:** 1 hora. Asignación: Javier Chacón Milán.  

    - **SUB4-HU14. Conectar frontend y backend:** 30 minutos. Asignación: Juan Manuel Mayo Beltrán. 

    - **SUB5-HU14. Crear la base de datos y tablas :** 30 minutos. Asignación: Nicolás Benito Benito. 

- **HU15. Ver los “me gusta”.**

  - Descripción: Como usuario me gustaría poder ver los me gustas que tiene el vídeo.

  - Criterios de aceptación: 

    - El usuario debe poder visualizar el contador de “me gusta”. 

    - El usuario debe poder visualizar en tiempo real los “me gusta”. 

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SB1-HU15. Diseñar el html para gestionar un contador de 'me gustas'**: 30 minutos. Asignación: Carlos García Sánchez. 

    - **SB2-HU15. Aplicar estilo css:** 30 minutos. Asignación: Milagros Tejado García.

    - **SB3-HU15. Creación del Back-End para obtener el número de 'me gustas':** 1 hora. Asignación: Nicolás Benito Benito.

    - **SB4-HU15. Gestión de la base de datos:** 30 minutos. Asignación: Javier Chacón Milán.

    - **SB5-HU15. Conexión del Front-End con el Back-End:** 30 minutos. Asignación: Juan Manuel Mayo Beltrán. 


- **HU17. Recomendación de vídeos.**

  - Descripción:Como usuario, me gustaría que el sistema me recomendara videos basados en mi historial de visualizaciones, para facilitar descubrir contenido nuevo.

  - Criterios de aceptación: 

    - Se debe poder generar recomendaciones basadas en el historial. 

    - Las recomendaciones deben de ser diversas. 

    - El usuario debe poder ver las recomendaciones. 

  - Puntos de historia o estimación: 3 horas. 

  - Desglose por tareas: 

    - **SUB1-HU17. Crear código HTML**: 30 minutos. Asignación: Milagros Tejado García.

    - **SUB2-HU17. Aplicar código CSS asociado:** 30 minutos. Asignación: Carlos García Sánchez.

    - **SUB3-HU17. Crear backend y conectar con frontend:** 1 hora y 30 minutos. Asignación: Carlos García Sánchez.

    - **SUB4-HU17. Crear base de datos y tablas:** 30 minutos. Asignación: Nicolás Benito Benito.

- **HU20. Motor de búsqueda.**

  - Descripción:Como usuario quiero poder utilizar un motor de búsqueda para poder buscar contenidos por su título

  - Criterios de aceptación: 

    - El usuario debe poder buscar por título.  

  - Puntos de historia o estimación: 5 horas. 

  - Desglose por tareas: 

    - **SB1-HU20. Diseño del html para el campo de búsqueda**: 30 minutos. Asignación: Carlos García Sánchez. 

    - **SB2-HU20. Aplicación de estilo css para la barra de búsqueda:** 30 minutos. Asignación: Milagros Tejado García. 

    - **SB3-HU20. Creación del Back-End para manejar las solicitudes de búsqueda:** 2 horas. Asignación: Carlos García Sánchez. 

    - **SB4-HU20. Gestión de la base de datos:** 1 hora. Asignación: Nicolás Benito Benito.

    - **SB5-HU20. Conexión del Front-End con el Back-End:** 1 hora. Asignación: Juan Manuel Mayo Beltrán.

<!--EndFragment-->


## **Estimación del trabajo**

Esta tabla especifica el tiempo necesario para realizar cada historia de usuario así como para las tareas de la gestión del sprint y refinamiento del backlog:
<!--StartFragment-->

<!--StartFragment-->

|                                  |         |         |         |         |         |         |                |
| -------------------------------- | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :------------: |
| **HU**                           | **SB1** | **SB2** | **SB3** | **SB4** | **SB5** | **SB6** | **HORA/TAREA** |
| HU10. Top vídeos.                |   30m   |   30m   | 1h 30 m |   30m   |         |         |       3h       |
| HU11. Recomendaciones inicio.    |   30m   |   30m   |   30m   |    1h   |   30m   |         |       3h       |
| HU12. Ver historial.             |   30m   |   30m   |    2h   |    1h   |    1h   |         |       5h       |
| HU13. Ver visualizaciones        |   30m   |   30m   |    2h   |    1h   |    1h   |         |       5h       |
| HU14. Ordenación por género.     |   30m   |   30m   |    1h   |   30m   |   30m   |         |       3h       |
| HU15. Ver los “me gusta”.        |   30m   |   30m   |    1h   |   30m   |   30m   |         |       3h       |
| HU17. Recomendación de vídeos.   |   30m   |   30m   |  1h 30m |   30m   |         |         |       3h       |
| HU20. Motor de búsqueda.         |   30m   |   30m   |    2h   |    1h   |    1h   |         |       5h       |
| **MGT**                          | **SB1** | **SB2** | **SB3** | **SB4** | **SB5** | **SB6** | **HORA/TAREA** |
| MGT1-Refinamiento del Backlog    |   30m   |   30m   |    -    |    -    |    -    |    -    |       1h       |
| MGT2-Planificación del sprint    |   10m   |   25m   |   25m   |    -    |    -    |    -    |       1h       |
| MGT3-Revisión del sprint         |   30m   |   30m   |    -    |    -    |    -    |    -    |       1h       |
| MGT4-Retrospectiva del sprint    |   15m   |   15m   |   15m   |   15m   |    -    |    -    |       1h       |
| **TOTAL HORAS**                  |   34h   |         |         |         |         |         |                |

- **Capacidad del equipo:** Las horas totales por día es de 14 horas por lo que las horas de cada sprint dedicadas al proyecto serán 42 horas.

- **Estimación de tareas:** Las horas totales de esfuerzo en el primer sprint son 34 horas. No excede la capacidad del equipo.

Estas 34 horas de esfuerzo se dividirán en 3 días a lo largo de la semana, correspondiente al sprint 3. Estos días de trabajo serán asignados el lunes, miércoles y sábado.

Las tareas a realizar cada día son: 

**Lunes:** Se comenzará con la realización del sprint planning, al igual que la documentación, y se tendrá en cuenta la estimación del trabajo del sprint. 

**Miércoles:** Se realizará la creación del html, css, backend y se gestionarán las bases de datos de las historias de usuario relacionadas con las recomendaciones de inicio, el top de vídeos, ver el historial y ver las visualizaciones. 

**Sábado:** Se implementará el html, css y backend de las historias de usuario que tienen que ver con la ordenación por género, ver los “me gusta”, la recomendación de vídeos y el motor de búsqueda. 


|                |                                                                                                                                          |                       |                         |                        |
| :------------: | :--------------------------------------------------------------------------------------------------------------------------------------: | :-------------------: | :---------------------: | :--------------------: |
| **Integrante** |                                                         **Subtareas a realizar**                                                         | **Esfuerzo empleado** | **Esfuerzo disponible** | **¿Excede capacidad?** |
|      MILA      |           MGT1-SUB1MGT2-SUB1MGT2-SUB3MGT3-SUB1MGT4-SUB1MGT4-SUB3HU10-SUB2HU11-SUB1HU12-SUB2HU13-SUB1HU14-SUB2HU15-SUB2HU17-SUB1HU20-SUB2 |         6,10h         |          8,25h          |           NO           |
|      JAVI      |                             MGT1-SUB2MGT2-SUB2MGT3-SUB2MGT4-SUB2MGT4-SUB4HU11-SUB4HU12-SUB3HU13-SUB4HU14-SUB3HU15-SUB4                   |           7h          |            9h           |           NO           |
|     NICOLÁS    |                                 HU10-SUB4HU11-SUB5HU12-SUB5HU13-SUB5HU14-SUB5HU15-SUB3HU17-SUB4HU20-SUB4                                 |           6h          |           7,5h          |           NO           |
|     CARLOS     |                         HU10-SUB1HU11-SUB2HU12-SUB1HU13-SUB2HU14-SUB1HU15-SUB1HU17-SUB2HU17-SUB3HU20-SUB1HU20-SUB3                       |          7,5h         |          8,25h          |           NO           |
|     JUANMA     |                                      HU10-SUB3HU11-SUB3HU12-SUB4HU13-SUB3HU14-SUB4HU15-SUB5HU20-SUB5                                     |           7h          |            9h           |           NO           |



La suma de todas las estimaciones de esfuerzo dan un total de 34 horas y la suma del esfuerzo disponible es de 42 horas. Por tanto se puede asegurar que la suma de las estimaciones no supera la capacidad del equipo.


<!--EndFragment-->


<!--EndFragment-->

## **Criterio de hecho** 

<!--StartFragment-->

Para definir el Criterio de Hecho (DoD) para cada historia de usuario se deben seguir estos criterios de aceptación.

1. **HU10. Top vídeos.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la visualización del top de vídeos en la pantalla de inicio.  

   - Gestión de errores.

   - Código revisado y aprobado en la revisión de pares.

   - Documentación actualizada sobre la funcionalidad de visualización del top vídeos.

   - Demostración de la funcionalidad en el entorno de pruebas.

   - Pruebas de rendimiento completadas y validadas.

2. **HU11. Recomendaciones inicio.**  

   - Pruebas unitarias y de integración realizadas y aprobadas para mostrar las recomendaciones de inicio. 

   - Validación de lógica de recomendaciones, para que los vídeos recomendados se basen en los que el usuario ha visualizado previamente. 

   - Revisión de código completada y aprobación en la revisión de pares.

   - Documentación actualizada sobre la funcionalidad de las recomendaciones en el inicio. 

   - Pruebas de rendimiento realizadas y demostración en el entorno de pruebas realizadas. 

3. **HU12. Ver historial.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de ver el historial de vídeos. 

   - Validación del orden en que se muestran.

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

4. **HU13. Ver visualizaciones.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para mostrar las visualizaciones de un vídeo. 

   - Validación del contador de visualizaciones. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

5. **HU14. Ordenación por su género.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de ordenar los vídeos por su género. 

   - Validación de la ordenación correcta.

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

6. **HU15. Ver los “me gusta”.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de ver los “me gusta” de los vídeos. 

   - Validación del contador de “me gusta”. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

7. **HU17. Recomendación de vídeos.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad de recomendación de vídeos personalizada. 

   - Validación de la lógica de recomendaciones. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

8. **HU20. Motor de búsqueda.** 

   - Pruebas unitarias y de integración realizadas y aprobadas para la funcionalidad del motor de búsqueda. 

   - Validación de los resultados de búsqueda, para verificar que funcione correctamente. 

   - Código revisado y aprobada la revisión de pares.

   - Documentación actualizada.

   - Pruebas de rendimiento y de aceptación de usuario completadas y aprobadas.

   - Demostración en el entorno de pruebas. 

<!--EndFragment-->

## **Sprint Planning**
<!--StartFragment-->

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nº Sprint**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Fecha inicio**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 11/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Fecha fin**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 18/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Miembros**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| • Nicolás Benito Benito<br/>• Javier Chacón Milán<br/>• Carlos García Sánchez<br/>• Milagros Tejado García<br/>• Juan Manuel Mayo Beltrán                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Objetivos**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| • Realización de los commits con git<br/>• Realización del sprint planning<br/>• Retrospectiva del sprint<br/>• Refinamiento del backlog<br/>• El usuario debe poder ver las visualizaciones que tiene el vídeo. <br/>• El usuario debe poder ordenar los vídeos por género. <br/>• El usuario debe poder ver en la página de inicio vídeos recomendados según los vídeos que haya visualizado. <br/>• El usuario debe ver su historial de vídeos visualizados. <br/>• El sistema debe poder recomendar vídeos al usuario, según los vídeos basados en su historial de visualizaciones. <br/>• El usuario debe poder ver en la pantalla de inicio el top vídeos más vistos del mes/semana y poder personalizar ese top según el país o el continente. <br/>• El usuario debe poder utilizar un motor de búsqueda para poder buscar contenidos por su título. <br/>• El usuario debe poder ver los “me gusta” que tiene el vídeo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Pila de producto**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| • HU10. Top videos. <br/>• HU11. Recomendaciones inicio.• HU12.Ver historial.  <br/>• HU13. Ver visualizaciones. <br/>• HU14. Ordenación por género. <br/>• HU15. Ver los “me gusta”. <br/>• HU17. Recomendación de vídeos. <br/>• HU20. Motor de búsqueda.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Organización/día**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Lunes**<br/>• Realización de Sprint Planning <br/>• Documentación del Sprint Planning<br/>• Estimación de trabajo del sprint. <br/>**Miércoles**<br/>• Implementación de HU11.<br/>Creación del HTML. <br/>Estilo CSS. <br/>Implementar la lógica de visualización y actualización dinámica de recomendaciones.<br/>Crear/Modificar la API para obtener las recomendaciones desde el servidor (Back-end).<br/>Creación de las Tablas de la BD.<br/>Conectar el Front-end con el Back-end.<br/><br/>• Implementación de HU10.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Desarrollo de las tareas de los endpoint.<br/>Desarrollo del intercambio de información entre microservicios.  <br/><br/>• Implementación de HU12.<br/>Creación del HTM.<br/>Estilo CSS.<br/>Crear/Modificar API para obtener historial.<br/>Conectar el Front-End con el Back-End.<br/>Implementar almacenamiento y gestión del historial en el Back-End.  <br/><br/>• Implementación de HU13.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Desarrollo del backend.<br/>Conectar backend y frontend.<br/>Crear la base de datos y tablas.<br/>**Sábado**<br/><br/>• Implementación de HU14.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Desarrollo del backend.<br/>Conectar frontend y backend.<br/>Crear la base de datos y tablas.<br/><br/>• Implementación de HU15.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Creación del Back-End para obtener el número de 'me gustas'.<br/>Gestión de la base de datos.<br/>Conexión del Front-End con el Back-End.<br/><br/>• Implementación de HU17.<br/>Creación del HTML.Estilo CSS.<br/>Crear backend y conectar con frontend.<br/>Crear base de datos y tablas.<br/><br/>• Implementación de HU20.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Creación del Back-End para manejar las solicitudes de búsqueda.<br/>Gestión de la base de datos.<br/>Conexión del Front-End con el Back-End. |
| **Hora reunión/día**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Lunes - 17:30 - 19:30<br/>Miércoles - 10:30 - 14:00<br/>Sábado - 10:30 - 14:00                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

<!--EndFragment-->



<!--StartFragment-->

## **Sprint Review**

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nº Sprint**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Fecha inicio**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 11/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Fecha fin**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 11/11/24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Miembros**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| • Nicolás Benito Benito<br/>• Javier Chacón Milán<br/>• Carlos García Sánchez<br/>• Milagros Tejado García                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Objetivos**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Desarrollar las funcionalidades, el HTML y el CSS de interacción con contenido multimedia para permitir que los usuarios suban, visualicen y gestionen vídeos en su perfil, así como interactuar mediante comentarios y "me gusta". También, se debe realizar el refinamiento del backlog, así como realizar la retrospectiva del sprint anterior para mejorar el flujo de trabajo en equipo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Resultados del Sprint**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Se han completado todas las tareas a tiempo sin exceder la capacidad de cada miembro del equipo. Asimismo, se han cumplido los criterios de aceptación, se ha realizado la documentación necesaria y se ha trabajo con GitHub conectado a Eclipse. También se ha actualizado Jira manualmente.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Feedback del equipo**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -Mejora con los tiempos. 
  -Aunque se puede mejorar y hacer mucho más rápido.
  -Reparto de Tareas mucho más equitativa.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Tareas Completadas (Estado : Finalizado)**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| • Realización de Sprint Planning <br/>• Documentación del Sprint Planning<br/>• Estimación de trabajo del sprint. <br/><br/>• Implementación de HU2:<br/>Creación del HTML.<br/>Estilo CSS.Crear/Modificar la API para obtener el contenido desde el servidor.<br/>Conectar el Front-End con el Back-end.<br/>Optimizar el rendimiento de la carga del contenido.<br/><br/>• Implementación de HU4:Creación del HTML. <br/>Estilo CSS.Desarrollo de las tareas de los endpoint.<br/>Creación de la BD asociada.<br/>Creación de las Tablas de la BD. <br/>Establecimiento de la conexión con la BD asociada. <br/><br/>• Implementación de HU19:<br/>Creación del HTML <br/>Estilo CSS.<br/>Gestionar la ruta en el Back-End para manejar la solicitud de 'me gusta'.<br/>Gestionar la base de datos.<br/>Creación de las Tablas de la BD. <br/>Establecimiento de la conexión con la BD asociada.<br/>• Implementación de HU16.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Conectar los comentarios con la base de datos. <br/>Conectar el Front-End con el Back-End. <br/><br/>• Implementación de HU5.<br/>Creación del HTML.<br/>Estilo CSS.<br/>Desarrollo de las tareas de los endpoint. <br/>Establecimiento de la conexión con la BD asociada.<br/><br/>• Implementación de HU3.<br/>Creación del HTML. <br/>Estilo CSS.<br/>Creación del Back-End en relación a la recepción y manejo del video subido. <br/>Gestión de la base de datos. <br/>Conexión entre Front-End y Back-End. <br/><br/>• Implementación de HU18.<br/>Creación del HTML. <br/>Estilo CSS.<br/>Desarrollo del backend para editar los datos del vídeo.<br/>Conectar el frontend con el backend.<br/>Conexión entre Front-End y Back-End.<br/>Crear la base de datos y las tablas.  |
| **Tareas Incompletas (Estado: En proceso/Sin comenzar)**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Acciones a tomar para los siguientes sprints**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

## **Sprint Retrospective**

## **Actas de reunión**
<!--StartFragment-->

|                                                                                                               |
| ------------------------------------------------------------------------------------------------------------- |
| ACTA DE REUNIÓN                                                                                               |
| FECHA                                                                                                         |
| 11/11/24 - 17:30                                                                                              |
| INTEGRANTES                                                                                                   |
| • Javier Chacón<br/>• Milagros Tejado <br/>• Carlos García<br/>• Nicolás Benito<br/>• Juan Manuel Mayo Beltrán                    |
| TEMAS A TRATAR                                                                                                |
| • Comienzo del Sprint Planning<br/>• Sprint review del segundo sprint. <br/>• Sprint retrospective del segundo sprint.  |
| CONCLUSIONES/CORRECCIONES A REALIZAR                                                                          |
|                                                                                                               |


|                                                                                           |
| ----------------------------------------------------------------------------------------- |
| ACTA DE REUNIÓN                                                                           |
| FECHA                                                                                     |
| 13/11/24 - 17:30                                                                          |
| INTEGRANTES                                                                               |
| • Javier Chacón<br/>• Nicolás Benito<br/>• Milagros Tejado<br/>• Carlos García<br/>• Juan Manuel Mayo Beltrán |
| TEMAS A TRATAR                                                                            |
| • Crear HTML y CSS de todas las tareas                                                    |
| CONCLUSIONES/CORRECCIONES A REALIZAR                                                      |
| • Se han creado los HTML y CSS de todas las tareas.                                       |

<!--EndFragment-->


FALTA EN EL SPRINT 3: SPRINT RETROSPECTIVE, LAS DEMÁS ACTAS DE REUNIÓN Y SPRINT REVIEW