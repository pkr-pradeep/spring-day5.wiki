OOP vs AOP
Drawbacck of OOP
Flilpkart Exmaple
class Authenticate{

//Aspect Needed
//Logging
validateUser()
}

class Payment{


//Aspect Needed
//Logging
//Transactional
withdrawCustomerAccount(){
}

//Aspect Needed
//Logging
//Transactional
depositMerchantAccount(){
}
}

class Scm{

//Aspect Needed
//Logging
disptachOrder(){
}
}

Step1-Create Maven Projects
Step2-Add POM dependencies for aspectJ

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
 http://maven.apache.org/xsd/maven-4.0.0.xsd">

	<groupId>com.bnymellon.gd</groupId>
	<artifactId>spring-aop-advices</artifactId>
	<version>1.0-SNAPSHOT</version>
	<modelVersion>4.0.0</modelVersion>

	<properties>
		<springframework.version>4.3.7.RELEASE</springframework.version>
		<aspectJ.version>1.6.11</aspectJ.version>
	</properties>


	<dependencies>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>${springframework.version}</version>
		</dependency>
		<!-- AspectJ -->
		<dependency>
			<groupId>org.aspectj</groupId>
			<artifactId>aspectjrt</artifactId>
			<version>${aspectJ.version}</version>
		</dependency>
		<dependency>
			<groupId>org.aspectj</groupId>
			<artifactId>aspectjweaver</artifactId>
			<version>${aspectJ.version}</version>
		</dependency>
	</dependencies>
</project>
	
Step3-Build your interface implementation and mian method 
Step4-Enable aop in application using 

<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xmlns:aop="http://www.springframework.org/schema/aop"
	
	xsi:schemaLocation="http://www.springframework.org/schema/beans
	http://www.springframework.org/schema/beans/spring-beans-3.0.xsd 
	
	http://www.springframework.org/schema/aop 
	http://www.springframework.org/schema/aop/spring-aop-3.0.xsd ">

	<aop:aspectj-autoproxy />
</beans>

Step5-Define simple java classes and mark them as aspects using @Aspect
Step6-Define Aspect method with appropriate name return type and arguments(JointPoint or ProceedingJoinPoint)
mention throws clause if required
Step7-Define apropriate Advice type i.e.
	@Before
	@After
	@Around
	@AfterThrowing
	@AfterReturning

Step8-Define apropriate PointCut expression
@AfterReturning(pointcut = "execution(* com.gd.CustomerBo.addCustomerReturnValue(..))", returning = "result")
@AfterThrowing(pointcut = "execution(* com.gd.CustomerBo.addCustomerThrowException(..))", throwing = "error")
@Around("execution(* com.gd.CustomerBo.addCustomerAround(..))")
@Before("execution(* com.gd.CustomerBo.addCustomer(..))")
@After("execution(* com.gd.CustomerBo.addCustomer(..))")

Step8-Define beans for Aspect class and Target Object class
Step9- Execute application

- We also understood how AOP does it internally?