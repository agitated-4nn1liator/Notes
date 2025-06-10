# Java Enterprise Edition
- Formerly known as Java Platform and now known as Jakarta EE.
- A set of specifications and technologies for developing and deploying enterprise-level java applications.

**Core Technologies in `JavaEE`:**
- **JDBC (Java Database Connectivity)**: API that enables java applications to interact with relational databases.
- **JNDI (Java Naming and Directory Interface):** API that enables java applications to look up data and resources by name in a directory service.
- **EJBs (Enterprise Java Beans):** Specifications for building modular, reusable and distributed business components. They run in a container that provides services like transactions, security, and remote method invocation, simplifying the development of scalable enterprise application.
- **RMI (Remote Method Invocation):** Standard API for distributed object communication within Java EE. It enables objects to communicate and invoke methods on objects running in different JVMs, possibly on a different physical machine.
- **JSP (Java Server Pages):** They enable development of dynamic web pages by embedding java code into HTML. JSPs are compiled into servlets and are executed on the server, allowing for generation of dynamic content in web applications.
- **Java Servlets:** They are java classes that handle HTTP requests and generate responses. They are typically used to implement web application logic. They form the foundation of most Java-based web applications and can be extended by JSPs.
- **XML (Extensible Markup Language):** XML is a markup language used to represent the structure of data in a platform-independent way. In Java EE, XML is mainly used for configuration, data interchange, and defining deployment descriptors.
- **JMS (Java Message Service):** API that enables java applications to create, send, receive and read messages in an asynchronous and loosely-coupled manner. It supports both point-to-point and publish-subscribe models.
- **Java IDL (Interface Definition Language):** It enables Java applications to interact with CORBA (Common Object Request Broker Architecture) objects, allowing for interoperability between Java and Non-Java systems in distributed environments.
- **JTS (Java Transaction Service):** It provide the infrastructure to manage distributed transactions across multiple resources in Java EE applications. It ensures that all parts of the transaction is completed successfully or rolled back together, maintaining data integrity.
# Spring
- Spring is a Dependency framework to make Java applications loosely coupled.
- It makes the development process easy for `JavaEE` applications.
- It enables you to build applications from "plain old Java objects" (POJOs) and to apply enterprise services non-invasively to POJO.
- It was developed by Rod Johnson in 2003 and was later acquired by VMWare.

**Important components:**
- Core container
- AOP (Aspect Oriented Programming)
- JDBC
- Web 
- Testing

![[Spring Framework Runtime.png | center]]
## IoC Container
- Stands for Inversion of Control.
- It manages the lifecycle of beans(application objects) and injects dependencies into them.
- Promotes loose coupling and modularity.
- Instead of allowing objects to create their own dependencies, it provides them, inverting the control flow.
- It reads metadata which can be in XML, annotations, or Java code, to understand how to instantiate and assemble beans.
- In Spring Boot, the IoC container is automatically set up. Spring Boot's auto-configuration further simplifies the process by configuring beans based on the project's dependencies and settings.

![[IoC container.png | center]]
### Types of IoC Container
There are 2 main types of IoC containers:
1. **Bean Factory:** It is the basic container that instantiates beans (application objects managed by IoC Container, representing a component or service within the application) on demand.
2. **Application Context:** It is built on top of Bean Factory and provides more advanced feature like AOP (Aspect Oriented Programming) integration (refer to [[Programming Paradigms]]), message resource handling, and application resource publication. Spring Boot typically uses Application Context.
## [[Beans]]
- It is a managed object that is instantiated, assembled, and managed by the Spring IoC container.
- Beans form the backbone of a Spring application and are the core building blocks that are wired together to create the application.

**[[Spring Annotations]]:**
- Traditionally, Spring allows a developer to manage bean dependencies by using XML-based configuration.
- There is an alternative way to define beans and their dependencies. It is a java-based configuration.
- Unlike the XML approach, Java-based configuration allows you to manage bean components programmatically. That's why Spring annotations were introduced.

There are 2 ways to create beans in our applications:
1. **Using Stereotype Annotations:** Annotate your class with one of the stereotype annotations (`@Component`, `@Service`, `@Repository`, `@Controller`). These annotations inform Spring that the class should be managed as a bean. The component annotation is the parent of all other annotations such as the service annotation, repository annotation and controller annotation. These annotations inherit from the component annotation.
2. **Explicit Bean Declaration in Configuration Class:** Create a configuration class and annotate it with `@Configuration`. This class will contain methods to define and configure beans.