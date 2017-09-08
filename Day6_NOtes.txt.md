Spring MVC:
https://dzone.com/tutorials/java/spring/spring-mvc-tutorial-1.html
Spring MVC beginner tutorial with Spring Tool Suite IDE
http://www.codejava.net/frameworks/spring/spring-mvc-beginner-tutorial-with-spring-tool-suite-ide


@Controller vs @RestController
http://stackoverflow.com/questions/25242321/difference-between-spring-controller-and-restcontroller-annotation


Spring RESTful
http://websystique.com/springmvc/spring-4-mvc-rest-service-example-using-restcontroller/


http://viralpatel.net/blogs/tutorial-spring-3-mvc-introduction-spring-mvc-framework/



2nd half:
---------------------
Why Spring Boot?
Benifits of Spring Boot
1. Helps developer which Jars to add by providing starter dependencies
2. Jar Version compatibility taken care implecetly with best jar in market
3. Issues with App in container being resolved by container inside app (Embeded container)
4. Environemnt setting dependencies made easy e.g Tomat JNDI envr. settings
5. Can test how behaviour of application in differnt staging ageas ( PROD, QA)
6. Making spring/java applications Cloud ready ( pre requisite for Microservices)
7. Even web applications can be tested using jUnit test cases

Where to find spring boot
http://projects.spring.io/spring-boot/
http://repo1.maven.org/maven2/org/springframework/boot/

Simple Java Application
	-spring-boot-starter dependency
	-http://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter/
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter</artifactId>
		</dependency>
		
	
http://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter/1.3.1.RELEASE/spring-boot-starter-1.3.1.RELEASE.pom
http://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starters/1.3.1.RELEASE/spring-boot-starters-1.3.1.RELEASE.pom
http://repo1.maven.org/maven2/org/springframework/boot/spring-boot-parent/1.3.1.RELEASE/spring-boot-parent-1.3.1.RELEASE.pom
http://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/1.3.2.RELEASE/spring-boot-dependencies-1.3.2.RELEASE.pom


https://github.com/spring-projects
https://github.com/spring-projects/spring-boot/blob/master/spring-boot-starters/spring-boot-starter/pom.xml

http://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-parent/1.3.1.RELEASE/spring-boot-starter-parent-1.3.1.RELEASE.pom

		<parent>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-parent</artifactId>
			<version>1.3.1.RELEASE</version>
		</parent>
		

For Spring boot Web Application
	-spring-boot-starter-web dependency
	-http://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-web/
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		
		<parent>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-parent</artifactId>
			<version>1.3.1.RELEASE</version>
		</parent>



