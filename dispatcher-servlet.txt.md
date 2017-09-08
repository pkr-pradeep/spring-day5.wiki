http://www.jcombat.com/spring/applicationcontext-webapplicationcontext
http://www.jcombat.com/spring/spring-mvc-with-maven

--------------------------

@ModelAttribute
http://stackoverflow.com/questions/23576213/what-is-the-difference-between-modelattribute-model-addattribute-in-spring

http://docs.spring.io/spring/docs/4.3.8.RELEASE/spring-framework-reference/htmlsingle/#mvc-ann-modelattrib-method-args

http://stackoverflow.com/questions/37315329/difference-between-pathvariable-and-modelattribute
http://stackoverflow.com/questions/3423262/what-is-modelattribute-in-spring-mvc

https://dzone.com/articles/using-spring-mvc%E2%80%99s


http://stackoverflow.com/questions/21495616/difference-between-modelattribute-and-commandname-atributes-in-form-tag-in-sprin

--------------------------

http://stackoverflow.com/questions/18486660/what-are-the-differences-between-model-modelmap-and-modelandview

<?xml version="1.0" encoding="UTF-8"?>
<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">

	<!-- The definition of the Root Spring Container shared by all Servlets and Filters -->
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/spring/root-context.xml</param-value>
	</context-param>
	
	<!-- Creates the Spring Container shared by all Servlets and Filters -->
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>

	<!-- Processes application requests -->
	<servlet>
		<servlet-name>appServlet</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>/WEB-INF/spring/appServlet/servlet-context.xml</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
		
	<servlet-mapping>
		<servlet-name>appServlet</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>

</web-app>

https://en.wikipedia.org/wiki/Post/Redirect/Get
http://stackoverflow.com/questions/28697681/spring-mvc-controller-what-is-the-difference-between-return-forward-return

https://www.tutorialspoint.com/spring/logging_with_log4j.htm

http://www.journaldev.com/2433/spring-mvc-tutorial
http://jeromejaglale.com/doc/spring4_tutorial/form_validation
http://jeromejaglale.com/doc/spring4_tutorial/display_process_form