![EstructuraProyecto__1___MConverter eu_-removebg-preview](https://github.com/user-attachments/assets/0e9045b2-2d05-4a40-b5db-a404e2fd5318)
<!--StartFragment-->


### **Descripción de la Arquitectura de Microservicios**<a id="h.gcnlo5twi7ok"></a>

La imagen muestra una arquitectura basada en microservicios que se organiza en los siguientes componentes principales:


#### **1. Microservicio Frontend**<a id="h.okwf55bw4bi9"></a>

- **Responsabilidades:**

  - Gestiona las vistas dinámicas utilizando **HTML**, **CSS** y el motor de plantillas **Thymeleaf**, con atributos pasados en el modelo.

  - Contiene un controlador con métodos que realizan llamadas a los otros microservicios.

  - Incluye una capa de servicios (`Clases Service`) que se encarga de realizar llamadas a otros microservicios para proporcionar datos al controlador.


#### **2. Microservicio de Usuarios**<a id="h.yqpi249mr9l6"></a>

- **Responsabilidades:**

  - Define un controlador que contiene métodos endpoint relacionados con la gestión de usuarios y utiliza modelos para estructurar la información.

  - Una capa de servicios (`Clases Service`) proporciona datos al controlador y se conecta con la base de datos mediante la capa de acceso (`Clases Access`).

  - La conexión a la base de datos de usuarios se realiza mediante **JDBC**.

  - Modelo principal gestionado: **Users** (base de datos de usuarios).


#### **3. Microservicio de Videos**<a id="h.6527oxk9wfz"></a>

- **Responsabilidades:**

  - Contiene un controlador con métodos endpoint relacionados con la gestión de videos.

  - La capa de servicios (`Clases Service`) proporciona datos al controlador a partir de la base de datos o llamando a otros microservicios.

  - La capa de acceso (`Clases Access`) se encarga de interactuar con la base de datos de videos mediante **JDBC**.

  - Modelos principales gestionados: **Video** (base de datos de videos) y **Comments** (base de datos de comentarios).


#### **4. Microservicio de Recomendaciones**<a id="h.9exxmyrhzhvm"></a>

- **Responsabilidades:**

  - El controlador gestiona métodos endpoint relacionados con la generación de recomendaciones y trabaja con modelos para estructurar la información.

  - Una capa de servicios (`Clases Service`) realiza llamadas a otros microservicios para obtener datos que utiliza en la generación de recomendaciones.

  - La capa de acceso (`Clases Access`) conecta con su base de datos mediante **JDBC**.


#### **Interacciones entre los Componentes**<a id="h.d4vdnke39jcx"></a>

- La comunicación entre microservicios se realiza a través de **endpoints**, intercambiando datos mediante solicitudes y respuestas.

- Cada microservicio está claramente aislado, y los datos que se intercambian entre ellos se gestionan en forma de modelos de respuesta.

Esta arquitectura modular asegura que cada componente tenga responsabilidades bien definidas y facilita la escalabilidad y el mantenimiento del sistema.



<!--EndFragment-->
