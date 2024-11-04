## **Objetivo del sprint**
Implementar las funcionalidades básicas para el registro del usuario, la edición del perfil del mismo y la opción de "seguir" o "dejar de seguir" a otros usuarios, garantizando una integración efectiva entre la interfaz y el sistema de backend. 

## **Especificaciones historias de usuario**

* ### HU1. Registro de usuario. 

**Descripción:** como usuario me gustaría poder registrarme para tener un perfil único que pueda personalizar.

**Criterios de aceptación:**

1. El usuario debe poder registrarse en la página. 
2. El usuario debe poder iniciar sesión con un correo electrónico y una contraseña.
 
**Puntos de historia o estimación:** 5 horas. 

**Desglose por tareas:**

**SB1-HU6.** Diseño del html correspondiente a la página de registro: 45 minutos. Asignación: Javier Chacón Milán. 

**SUB2-HU6.** Diseñar el código CSS asociado: 45 minutos. Asignación: Javier Chacón Milán. 

**SUB3-HU6.** Realizar las tareas de endpoint para seguir un perfil: 1 hora. Asignación: Juan Manuel Mayo Beltrán. 

**SUB4-HU6.** Crear la base de datos asociada: 45 minutos. Asignación: Juan Manuel Mayo Beltrán. 

**SUB5-HU6.** Crear las tablas de la base de datos asociadas: 30 minutos. Asignación: Carlos García Sánchez. 

**SUB6-HU6.** Añadir la lógica del backend para actualizar el estado de "seguido" a "no seguido": 1 hora y 15 minutos. Asignación: Nicolás Benito Benito. 

* ### **H21. Editar Perfil.** 

**Descripción:** Como usuario me gustaría editar mi perfil.

**Criterios de aceptación:**

1. El usuario debe poder modificar los campos de su perfil (nombre, correo…). 

2. Deben poder validarse los datos modificados antes de guardarlos. 

3. El usuario debe poder confirmar los cambios antes de hacerlo.
 
**Puntos de historia o estimación:** 4 horas. 

**Desglose por tareas:**

**SB1-HU21.** Diseño del html correspondiente: 30 minutos. Asignación: Carlos García Sánchez. 

**SUB2-HU21.** Diseñar el código CSS asociado: 30 minutos. Asignación: Carlos García Sánchez. 

**SUB3-HU21.** Implementar validaciones en el front-end (Java): 45 minutos. Asignación: Javier Chacón Milán. 
 
**SUB4-HU21.** Crear/Modificar la API para actualizar los datos del perfil (Back-end): 30 minutos. Asignación: Juan Manuel Mayo Beltrán. 

**SUB5-HU21.** Gestionar la subida de imagen de perfil (Back-end): 30 minutos. Asignación: Nicolás Benito Benito. 

**SUB6-HU21.** Conectar el Front-end con el Back-end: 1 hora y 15 minutos. Asignación: Nicolás Benito Benito. 

* ### **HU6. Seguir perfiles.**

**Descripción:** Como usuario me gustaría seguir a otros perfiles para visualizar diferentes tipos de contenido.

**Criterios de aceptación:**

1. El usuario debe poder ver un botón que permita seguir o dejar de seguir a otro perfil.
 
2. Al pulsar “seguir” o “dejar de seguir”, el estado debe actualizarse en tiempo real, mostrando “siguiendo” o “seguir”.
  
**Puntos de historia o estimación:** 5 horas. 

**Desglose por tareas:**

**SUB1-HU6.** Crear el código HTML para la funcionalidad de seguir un perfil: 30 minutos. Asignación: Nicolás Benito Benito. 

**SUB2-HU6.** Diseñar el código CSS asociado: 30 minutos. Asignación: Nicolás Benito Benito. 

**SUB3-HU6.** Realizar las tareas de endpoint para seguir un perfil: 1 hora. Asignación: Javier Chacón Milán. 
 
**SUB4-HU6.** Crear la base de datos asociada.: 30 minutos. Asignación: Carlos García Sánchez.

**SUB5-HU6.** Crear las tablas de la base de datos asociadas: 30 minutos. Asignación: Carlos García Sánchez.

**SUB6-HU6**. Añadir la lógica del backend para actualizar el estado de "seguido" a "no seguido": 2 horas. Asignación: Juan Manuel Mayo Beltrán.

## Estimación del trabajo

Esta tabla especifica el tiempo necesario para realizar cada historia de usuario así como las tareas de la gestión del sprint y refinamiento del backlog
 
![image](https://github.com/user-attachments/assets/2b2bccd3-1a87-425d-b2b6-51164525ce24)

* **Capacidad del equipo:** Las horas totales por día es de 14 horas por lo que las horas de cada sprint dedicadas al proyecto serán 42 horas.

* **Estimación de tareas:** Las horas totales de esfuerzo en el primer sprint son 18 horas. No excede la capacidad del equipo.

Estas 18 horas de esfuerzo se dividirán en 3 días a lo largo de la semana, correspondientes al sprint 1. Los días de trabajo serán asignados el lunes, miércoles y sábado.

Las tareas a realizar cada día son: 

**Lunes:** Se comenzará con la realización del sprint planning,al igual que la documentación, y se tendrá en cuenta la estimación del trabajo del sprint.

**Miércoles:** Se  realizará todo lo relacionado con la creación del html, css y Back-End, además de las tareas relacionadas con la conexión y creación de la base de datos del Registro de usuario.También se comenzará con la siguiente historia de usuario que sería la de editar perfil, con su correspondiente html y css y se implementarán sus validaciones en el front-end.

**Sábado:** Se continuará con la implementación de editar perfil, se creará la Api para actualizar datos, se gestionará la subida de la imagen de perfil, y se llevará a cabo la conexión entre el Front-end y el Back-end. Una vez acabado se empezará con la siguiente historia de usuario que se corresponde con la de seguir perfiles, donde se crearán los html y css correspondientes y se harán las tareas de endpoint para seguir un perfil. A su vez, se creará la base de datos y las tablas asociadas y por último se actualizará el estado de “seguido” a no “seguido”.

![image](https://github.com/user-attachments/assets/222dbe90-3c73-414d-910a-f6573c5274a0)

La suma de todas las estimaciones de esfuerzo dan un total de 18 horas y la suma del esfuerzo disponible es de 42 horas. Por tanto se puede asegurar que la suma de las estimaciones no supera la capacidad del equipo.

## **Definición del Criterio de Hecho**

Para definir el Criterio de Hecho (DoD) para cada historia de usuario se deben seguir los siguientes criterios de aceptación:

**HU1. Registro de usuario**

-Validación de datos de usuario y manejo de errores implementados.

-Código revisado y aprobado en la revisión de pares.

-Documentación actualizada sobre el proceso de registro de usuario.

-Demostración de la funcionalidad en el entorno de pruebas.

**HU21. Editar perfil** 


-Revisión de código completada y retroalimentación implementada.

-Documentación técnica sobre los cambios realizados en la edición del perfil.

**HU6. Seguir perfiles** 

-Validación de la funcionalidad de "seguir" y "dejar de seguir" perfiles, con pruebas unitarias.

-Código revisado y comentarios pertinentes añadidos.

-Documentación sobre el comportamiento esperado.

-Pruebas de aceptación de usuario completadas y aprobadas.


## Sprint planning

![image](https://github.com/user-attachments/assets/f3bcb7cb-75c6-48f4-8e03-0fe1389b0f09)
![image](https://github.com/user-attachments/assets/19611690-0399-45e3-ac08-401fe4cabdec)


## Sprint review

![image](https://github.com/user-attachments/assets/17382c66-4fb6-4961-a38b-d1f75d30ec60)
![image](https://github.com/user-attachments/assets/95055ae5-1897-43fa-aab0-b058c08cd2ef)

## Sprint retrospective

![image](https://github.com/user-attachments/assets/2ce163af-cade-441a-9a34-b6e1a48b4617)
![image](https://github.com/user-attachments/assets/eb83d117-3e76-461a-aef6-13c5cd5468c6)



