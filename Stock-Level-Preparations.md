1. Tech stack

    1. Why did you use spring, java, couchbase as your tech stack
    2. Why did you choose java over .net 
    3. Why spring framework? why not any other framework?

3. Java

4. Spring
 
2. Stock level
    1. What is stock level api? what is the use of this? Why it's an api? Why are you not in cloud ?
    2. Why the folder structre is like this?
    3. Why do you have separete project for functional test instead of annotating test as functional inside the source project
    4. 


1. Component Level Diagram
2. Business case
3. Potential customer

1. Why AOP for logging
2. Git branching
2. git process(Review, PR etc)
3. deployment process(CICD)
4. How java filters work, why have you these 3 filters
5. How HttpServletRequest/HttpServletResponse works, Request-Response lifecycle including tomcat architecture, Servlet, URL Routing ?


In Spring MVC applications, the RequestDispatcher (Front Controller Below) servlet is responsible for routing incoming HTTP requests to handler methods of controllers.

During application startup, Spring will identify all Beans by way of XML Config, Java Config, or Component Scanning and store them in the ApplicationContext.
Spring Boot autoconfigures many Beans for you, including RequestMappingHandlerMapping.
When this Bean is initialized it scans the ApplicationContext for any Beans annotated with @Controller.
Then it iterates over each Controller bean and looks for methods annotated with @RequestMapping. Finally it persists these mapping/handler pairs in the MappingRegistry
The DispatcherServlet is the central HTTP request handler for your application and it will search the ApplicationContext for any Beans that implement the HandlerMapping interface, which the RequestMappingHandlerMapping Bean does (by way of inheritance).
Then it iterates over these beans asking them to resolve the corresponding handler for this request. The RequestMappingHandlerMapping bean will resolve the handler by searching its MappingRegistry.
When a match is found, the handler method is eventually invoked.

https://dzone.com/articles/spring-framework-restcontroller-vs-controller
https://stackoverflow.com/questions/45329692/how-requestmapping-internally-works-in-spring-boot

6. Use of @RestController, @RequestMapping, @Service, @Component, @Repository, @Configuration

 @Component -> generic stereotype for any Spring-managed component
 @Repository -> stereotype for persistence layer                    
 @Service  -> stereotype for service layer                        
 @Controller -> stereotype for presentation layer (spring-mvc) 

This annotations are more properly suited for processing by tools or associating with aspects. 
For example, these stereotype annotations make ideal targets for pointcuts.
https://javapapers.com/spring/spring-component-service-repository-controller-difference/

@Configuration Indicates that a class declares one or more @Bean methods and may be processed by the Spring container to generate bean definitions and service requests for those beans at runtime
@Component Indicates that an annotated class is a "component". Such classes are considered as candidates for auto-detection when using annotation-based configuration and classpath scanning.
@Configuration is meta-annotated with @Component, therefore @Configuration classes are candidates for component scanning

7. Why did you use @Builder and how it works

@Setter will change the state of object, but @Builder will not. When you want to build different immutable objects using same object building process
https://howtodoinjava.com/design-patterns/creational/builder-pattern-in-java/

8. How Identity token works(OAuth Standarad)
9. Spring Depenedency injection works
10. How Set, Map, List works in java and their use case in your application
11. How did you achieve cyclomatic complexity below 10 per class
12. How Optional works in java
13. How lambda works internally
14. How java automapping of property works(application.yml)
15. How are you handling exception in your project and why
16. use of application cache in authentication and authorization
17. Why do you check for RunTimeException instead of exception
18. Why are you doing constructor injection(benfit of doing and why not field injection)

Constructor injection has advantages in that you can make the wired in fields final but you can't do that in property injection
because the variable needs to be initialized for that.

No need to mention @Autowire for constructor injects which makes it container/framework agnostic
Constructor injection helps to write bug free code. If you wire dependencies through constructor, you can easily mock the dependecies and
inject to constructor. You can't miss any dependecies while injecting as it will give compaliation error. But there is chance you might miss
mocking and injecting a Depenedency in property injection, it will lead to error at runtime.

Wiring properties can be better if you have many fields as it avoids having very many arguments in your constructor. But this a code smell, you can't have
too many parameters in a constructor.

19. Why are you using OncePerRequestFilter ? benifit of it
20. use of final in field? e.g private final AuthenticationService authenticationService;

Final is a keyword or reserved word in Java and can be applied to member variables, methods, class and local variables in Java. Once you make a reference final you are not allowed to change that reference and compiler will verify this and raise a compilation error if you try to re-initialized final variables in Java.

Read more: https://javarevisited.blogspot.com/2011/12/final-variable-method-class-java.html#ixzz68qhYBYjA

21. why are you using httpServletRequest.getDispatcherType().equals(DispatcherType.ASYNC); Use of RequestCorrelationFilter
22. Use of ExceptionFilter in stocl level api
23. What is AntPathMatcher
24. How unmodifiableMap works internally and what is it's use
25. Where Have you defined the errorCode details in wiki
26. Why have you created @Loggable, and how annotations works in java
27. Do you need FilterConfig class ?

https://www.techiedelight.com/how-to-define-custom-filters-spring-boot-application/
adding UrlPattern doesn't work with @WebFilter. Annotating web filter can initialize filter in a order given by @Order annotation
but @WebFilter is not a spring annotation, so we have to add @ServletComponetScan to register it, which can be added along with @SpringBootApplication in main class

28. How swagger works internally
29. Why there are no @Setter in pojos
30. Why don't you have common domain objects in a domain library
31. Why did you opt for bulkget and how it works, how it works internally as well
32. Why StockLevelService interface is a genric interface, how it will help when you will add new endpoint
33. What happens when you annotate an application as @SpringBootApplication

Spring Boot @SpringBootApplication annotation is used to mark a configuration class that declares one or more @Bean methods and also triggers auto-configuration and component scanning. It’s same as declaring a class with @Configuration, @EnableAutoConfiguration and @ComponentScan annotations.
https://www.journaldev.com/21556/springbootapplication-springapplication

34. What is the use @ComponentScan

To put it in plain terms, @ComponentScan scans all the class files specified under the base package i.e. search for the files under this package for any annoted java files with @Component, @Repository, @Service and @Controller and if it finds any of them it will register it into the bean factory.
It was a pain to write everything in an XML file, where you have to specify what each class was, if it was a Service or a Controller, so Annotation came into the picture to avoid this...Internally it does the same thing like as if you had written a xml file which mentioned what was what

35. Why separete class for response object, when there are no logic involved
36. How Spring IOC container works and scope of the class (@scope in spring)
37. Why ThreadLocal and how it works
38. How apiegee, nginx works in level api,design
39. List down all types of design patterns used in your code and why have used those
40. Where have you used java 8 features in your code
41. Spring boot interview questions
42. What is @Bean

Spring @Bean Annotation is applied on a method to specify that it returns a bean to be managed by Spring context. Spring Bean annotation is usually declared in Configuration classes methods. In this case, bean methods may reference other @Bean methods in the same class by calling them directly.
https://www.journaldev.com/21577/spring-bean-annotation

@Component auto detects and configures the beans using classpath scanning whereas @Bean explicitly declares a single bean, rather than letting Spring do it automatically.
@Component does not decouple the declaration of the bean from the class definition where as @Bean decouples the declaration of the bean from the class definition.
@Component is a class level annotation where as @Bean is a method level annotation and name of the method serves as the bean name.
@Component need not to be used with the @Configuration annotation where as @Bean annotation has to be used within the class which is annotated with @Configuration.
We cannot create a bean of a class using @Component, if the class is outside spring container whereas we can create a bean of a class using @Bean even if the class is present outside the spring container.
@Component has different specializations like @Controller, @Repository and @Service whereas @Bean has no specializations.
Sometimes automatic configuration is not an option. When? Let's imagine that you want to wire components from 3rd-party libraries (you don't have the source code so you can't annotate its classes with @Component), so automatic configuration is not possible.

43. Servlet Execution Steps ?

The clients send the request to the web server.
The web server receives the request.
The web server passes the request to the corresponding servlet.
The servlet processes the request and generates the response in the form of output.
The servlet sends the response back to the web server.
The web server sends the response back to the client and the client browser displays it on the screen.

https://stackoverflow.com/questions/3106452/how-do-servlets-work-instantiation-sessions-shared-variables-and-multithreadi

44. Use of @NoArgsConstructor(access = AccessLevel.PRIVATE) ?

http://www.javapractices.com/topic/TopicAction.do?Id=40

45. When to use Stream and ParellalStream in java 8 ?
46. What is the use of @EnableCouchbaseRepositories?
47. Can you migrate your application to cloud? any plan for that?
48. Why did you choose log4j2 over spring default logback?
49. Why constructor injection is not consistent across, some place has @RequiredArgsConstructor and some has constructor?
50. How @RequiredArgsConstructor works?
51. How load balancing, apigee, reverse proxy, https implemented in level API(Complete Infra)
52. Monitoring and Alerting for your API
53. How do you ensure availability in your API?
54. Complete load profiles and response time of availability API?
55. Is your Spring boot API multithreaded?
https://stackoverflow.com/questions/55528383/does-rest-apis-defined-in-spring-boot-handles-multi-threading-automatically
https://www.e4developer.com/2018/03/30/introduction-to-concurrency-in-spring-boot/
56. Why did you choose Junit 5 over Junit 4? What are the benefits ?
57. How spring auto load properties work(ConfigurationProperties)? why do you need both @ConfigurationProperties and @Configuration, @Getter, @Setter for this?
58. Why did you use @Getter, @Setter instead of @Builder for stock level response object?
Spring uses jackson to serialise response object in spring boot application. In case of @Builder constructor scope is private, jackson needs constructor to be public to do serialisation.

59. Have you used SOLID pattern in your code and where? Read more about SOLID
60. Read Donne Martin
61. Provide the load volume of your application?
62. What you will do on sudden increase in load? How will you scale up/down your application
63. Have you define the SLA for level API?
64. Why utils class members are static final ?
65. Why built v5, v3/v4 was solving purpose?

We have removed some attributes which were solely associated with CR System(Sub Location), as we are moving towards becoming stock master we don't need to 
support these attributes. Even some attributes were not related to stock level(displayQuantity). And some attributes were irrelevant for stock level representation. 
Some attributes were initially provided to support future capability in v3 and v4 but were never useful for consumers. These attributes are 
_link, _metadata which were created initially to provide HATEOAS capability. So if you will look into stock level API, it's only responsibility is to provide stock level representation. The point of Hypermedia control is that they tell us what to do next. May be one use case we need to consider to include availability URI as Hypermedia control in stock level API, but that might be true in. future use case not now. With this We can future proof the API by staying envelope(_metadata) free by default and enveloping only in exceptional cases.

We have changed Stock Level Request structure to be more readable. Now the request URL improve readability and in turn developer experience.
In stock service we don't have any resource identifier for stock level. Stock level is always about a location and product. So we build a composite key from location and product which represents stock level resource. So with this new URL structure consumer can have understanding about the hierarchal relationship between product and location. So from this URL consumer can have clear understanding I want stock level for these products which are present in this location. With this we can represent one to many relationship in request URL defination

In legacy versions there were no relationship defined

https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api
https://www.moesif.com/blog/technical/api-design/REST-API-Design-Best-Practices-for-Sub-and-Nested-Resources/