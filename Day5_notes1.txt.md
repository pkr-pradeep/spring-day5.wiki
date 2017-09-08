-MVC 1 vs MVC 2
-How MVC1 works
-Drawbacks of MVC1
-Spring MVC
-ApplicationContext vs WebApplicationContext
	http://www.jcombat.com/spring/applicationcontext-webapplicationcontext
-Spring MVC with Maven
	http://www.jcombat.com/spring/spring-mvc-with-maven
------------------------------------------------------------------------------
-POM Entries
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.gd.lnd</groupId>
	<artifactId>springmvc-crud-using-maven</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>war</packaging>

	<properties>
		<java.version>1.8</java.version>
		<spring-framework.version>4.3.7.RELEASE</spring-framework.version>
	</properties>

	<dependencies>
		<!-- Spring JDBC Support -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-jdbc</artifactId>
			<version>${spring-framework.version}</version>
		</dependency>
		<!-- Spring WEB MVC Jar -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-webmvc</artifactId>
			<version>${spring-framework.version}</version>
		</dependency>
		<!-- Oracle SQL Driver -->
		<dependency>
			<groupId>com.oracle</groupId>
			<artifactId>ojdbc6</artifactId>
			<version>11.1.0.7.0</version>
		</dependency>
		<!--JSTL Jar -->
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>jstl</artifactId>
			<version>1.2</version>
			<scope>runtime</scope>
		</dependency>

		<!-- JSTL standard jar -->
		<dependency>
			<groupId>taglibs</groupId>
			<artifactId>standard</artifactId>
			<version>1.1.2</version>
			<scope>runtime</scope>
		</dependency>

		<!-- Apache DBCP jar -->
		<dependency>
			<groupId>commons-dbcp</groupId>
			<artifactId>commons-dbcp</artifactId>
			<version>1.4</version>
		</dependency>
	</dependencies>
	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>2.5.1</version>
				<configuration>
					<source>${java.version}</source>
					<target>${java.version}</target>
				</configuration>
			</plugin>
		</plugins>
	</build>
</project>
------------------------------------------------------------------------------
What is @PathVariable:
------------------------------------------------------------------------------
What is @ModelAttribute:
http://stackoverflow.com/questions/23576213/what-is-the-difference-between-modelattribute-model-addattribute-in-spring

http://docs.spring.io/spring/docs/4.3.8.RELEASE/spring-framework-reference/htmlsingle/#mvc-ann-modelattrib-method-args

http://stackoverflow.com/questions/37315329/difference-between-pathvariable-and-modelattribute

http://stackoverflow.com/questions/3423262/what-is-modelattribute-in-spring-mvc

https://dzone.com/articles/using-spring-mvc%E2%80%99s

http://stackoverflow.com/questions/21495616/difference-between-modelattribute-and-commandname-atributes-in-form-tag-in-sprin
------------------------------------------------------------------------------