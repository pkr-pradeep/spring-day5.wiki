1. AOP- COmes under umbrella of OOP
2. Why AspectJ?
   VIMP Terms in AOP
	- Aspect ( Cross cutting concens)
	- Advice (What Aspect and at what time it must ge applied)
		- Before
		- After
		- AfterReturing
		- Around
		- After throwing
		- In Spring AOP we have interfaces and classess for Applying AOP
			- Before (Interface MethodBeforeAdvice )
			- After  (Interface AfterAdvice )
			- AfterReturing (Interface AfterReturningAdvice )
			- Around (Interface MethodInterceptor )
			- After throwing (Interface ThrowsAdvice )
	- JointPoint 		
		- The popssible methods on which aspects can be applied
	- PointCut
		- Expression signifing which joint point the aspect must be applied (Using ApectJ expression Language)
	- Target Object
		- Object being advised by one or more aspects.
	-Tyes of Spring AOP
		1. Proxy based AOP
			a. Above mentioned 5 interfaces
			b. 3 classes (ProxyFactoryBean,NameMatchMethodPointcut, NameMatchMethodPointcutAdvisor)
		2. Declarative based AOP
			spring-aop.4.3.xsd
			<aop:config>
			<aop:aspect>
			<aop:before>
			<aop:after>
			<aop:after-returning>
			<aop:around>
			<aop:after-throwing>
		3. Annoation based AOP
			spring-aop.4.3.xsd
			<aop:aspectj-autoproxy/>
			@AspectJ
			@Before
			@After
			@AfterReturning
			@Around
			@AfterThrowing
			@PointCut(expression (ddddfdf))
3. What ASpsectJ Provides?
	- Class Level Method level and properties leval AOP
4. Spring AOP vs AspectJ
5. Spring AOP
	- Spring only supports method level AOP
	- Needs spring-aop.x.x.jar, aspectjrt.jar & aspectweaver.jar
	- Only 3 dependencies
6. Spring AOP can be enabled or desabled
7. ProxyFactoryBean keeps Proxy beans which are spring beans added with aspects/advices