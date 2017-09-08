Day 2

What is Dependency Injection?
What is Inversion of Control (Ioc)?
What is IoC ?
What is IoC Container?
Two Types of Containers
	- BeanFactory (Defaults to Lazy loading)
	- ApplicationContext (Defaults to early loading)
How Container Stores our bean?
What is Spring configuration file called applicationContext.xml file
What are various .xsd files used by applicationContext.xml files
Encourage interface driven development
Have correct use of abstract class
Spring bean inheriatnce
Use of abstract="true" in bean configuration and how its different than creating abstract class?
--------------------------------------
Assignment of simple-banking-app

interface Atm{
double checkBalance();
boolean withdrawl(int amount);
boolean deposit(int amount);
}

abstract Rbi{
double balance;
floar rateOfInterest;
}

class Hdfc extends Rbi implements Atm{
}
	
class Icici extends Rbi implements Atm{
}
---------------------------------------
Step1: create maven project and add correct pom dependencies:
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.gd</groupId>
	<artifactId>has-a-relationship-with-spring</artifactId>
	<version>0.0.1-SNAPSHOT</version>


	<properties>
		<springframework.version>4.3.7.RELEASE</springframework.version>
	</properties>


	<dependencies>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>${springframework.version}</version>
		</dependency>
	</dependencies>

</project>

Step2: Update project to make sure all jars are downloaded
Step3: Write business interfaces to be exposed to client
Step4: Create required abstract classes as applicable
Step5: Create required concreate classes as applicable
Step6: Create applicationContext.xml and defined requried bean definitions
Step7: Consume beans using getBean() method of ApplicationContext






