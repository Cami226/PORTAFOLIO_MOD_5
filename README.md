# PORTAFOLIO_MOD_5




M5_Evaluación de portafolio[Actividad Evaluada]



Evaluación de portafolio
Contexto del Proyecto

Formas parte de un equipo de desarrollo que trabaja para una biblioteca universitaria. Tu tarea es crear una aplicación web dinámica que permita a los usuarios consultar los libros disponibles y registrar nuevas solicitudes de préstamo. Esta aplicación debe desarrollarse con tecnologías Java EE, aplicando arquitectura en capas, el patrón MVC, y debe ser desplegada en un servidor de aplicaciones como Apache Tomcat.


Requerimientos de la Aplicación

Los usuarios deben poder ver el catálogo de libros.

Los usuarios deben poder llenar un formulario con su nombre, correo y el ID del libro que quieren solicitar en préstamo.

El sistema debe guardar esa solicitud en una base de datos.

El administrador puede ver todas las solicitudes desde una página protegida (sin login por ahora, solo acceso directo).

La aplicación debe seguir el patrón Modelo-Vista-Controlador.

El despliegue debe hacerse en un servidor Apache Tomcat local.


Instrucciones

1. Caracterización del entorno J2EE

Realiza una breve investigación (por equipo o individual) y responde:

¿Qué es Java EE y qué tecnologías lo componen?

¿Cuál es el rol de JSP, Servlets y DAO en una arquitectura J2EE?

¿Qué ventajas ofrece frente a otras tecnologías de desarrollo web?

Incluye estas respuestas en un documento breve (caracterización-j2ee.pdf).

2. Implementación de la capa de vista con JSP

Crea las siguientes páginas JSP:

index.jsp: Muestra el listado de libros (nombre, autor, disponibilidad).

solicitud.jsp: Contiene un formulario para solicitar un préstamo.

confirmacion.jsp: Página de confirmación tras enviar el formulario.

admin.jsp: Página que lista todas las solicitudes almacenadas.

Estas páginas deben mostrar datos enviados por los servlets a través del uso de atributos de request (request.setAttribute).

3. Servlets para manejar peticiones GET y POST

Implementa al menos dos servlets:

CatalogoServlet: maneja GET para mostrar el listado de libros en index.jsp.

SolicitudServlet: maneja POST para recibir el formulario y redirigir a confirmacion.jsp.

Usa redirecciones o RequestDispatcher según sea adecuado.

El servlet debe validar que los campos del formulario estén completos antes de continuar.

4. Capa de acceso a datos con el patrón DAO

Crea las clases DAO necesarias:

LibroDAO: para obtener el listado de libros desde una tabla libros.

SolicitudDAO: para insertar nuevas solicitudes y obtener todas las solicitudes.

Usa JDBC y una base de datos como MySQL, H2 o Derby.

Las clases DAO deben seguir el principio de responsabilidad única.

5. Aplicación del patrón MVC

Asegúrate de separar correctamente:

Modelo: Clases Libro, Solicitud y los DAO.

Vista: Archivos JSP.

Controlador: Servlets.

El flujo debe quedar claramente definido en el proyecto y documentado (incluye diagrama si es posible).

6. Despliegue en servidor de aplicaciones

Prepara tu archivo .war o el directorio completo con web.xml.

Despliega la aplicación en un servidor Apache Tomcat (puede ser local).

Asegúrate de que el acceso sea posible a través de navegador.

Incluye en el README instrucciones para compilar, configurar la base de datos, y desplegar.
