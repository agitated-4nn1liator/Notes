[Spring Boot Official Documentation](https://docs.spring.io/spring-boot/index.html)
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

> In Spring application, objects are created, wired together and live within the Spring container.

>[!Quote]
>There is no single Spring container. Spring comes with several container implementations that can be categorized into two distinct types. Bean factories are the simplest of containers, providing basic support for Dependency Injection (DI). 
>Application contexts build on the notion of a bean factory by providing application framework services, such as the ability to resolve textual messages from a properties file and the ability to publish application events to interested event listeners.

**Differences between Bean Factory and Application Context:**

| Feature                         | BeanFactory                                              | ApplicationContext                                         |
| ------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------- |
| **Initialization**              | Lazy loading, beans are created when requested           | Eager loading, singleton beans are created at startup      |
| **Functionality**               | Basic dependency injection and bean lifecycle management | All BeanFactory features plus advanced enterprise features |
| **Event Handling**              | Not supported                                            | Supports event propagation and listener registration       |
| **Internationalization (i18n)** | Not supported                                            | Supports resolving messages for internationalization       |
| **Resource Access**             | Basic                                                    | Advanced, supports loading file resources generically      |
| **Integration**                 | Lightweight, minimal integration                         | Seamless integration with Spring AOP, MVC, Data, etc.      |
| **Use Case**                    | Simple, lightweight, or memory-sensitive applications    | Complex, enterprise-level applications                     |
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
# Spring Boot VS Spring Framework
## Spring Framework
**Purpose and approach:**
- It is a modular framework that provides infrastructure support for developing JAVA applications.
- It offers features such as Dependency Injection(DI), Aspect Oriented Programming(AOP), data access, web development (Spring MVC), security and more.

**Configuration:**
- It requires extensive manual configuration.
- Beans, data sources and other components must be defined explicitly, often using XML, or JAVA-based configurations.

**Project Initialization:**
- Projects often start from scratch, requiring developers to select and configure the necessary modules and dependencies.

**Embedded Servers:**
- It typically requires deploying applications to an external server, such as `tomcat` or `Jetty`.

**Deployment:**
- Spring framework applications are typically packaged as WAR files and deployed to an application server.
## Spring Boot
**Purpose and approach:**
- It is an extension of the spring framework.
- Its primary goal is to simplify the setup and development of the Spring applications.
- It achieves this by reducing boilerplate configurations and providing defaults for multiple settings.

**Configuration:**
- Spring Boot uses starter dependencies and auto-configurations to automatically set up common components.
- Minimal set up is required to get started.

**Project Initialization:**
- It provides project initializers (such as [Spring Initializr](https://start.spring.io/)) and "starter" dependencies, which bundle commonly used libraries and configurations, making project setup much faster and less error-prone.

**Embedded Servers:**
- It includes embedded servers, allowing applications to be run as standalone Java applications without needing a separate deployment step.

**Deployment:**
- Spring Boot applications are typically packaged as executable JARs with embedded servers, simplifying deployment and testing.
## Use Cases
| Feature             | Spring Framework                        | Spring Boot                                 |
| ------------------- | --------------------------------------- | ------------------------------------------- |
| **Configuration**   | Manual, flexible, verbose               | Auto-configured, convention-based           |
| **Project Setup**   | Manual selection of modules             | Pre-packaged starters, rapid setup          |
| **Embedded Server** | No                                      | Yes                                         |
| **Deployment**      | WAR files, external server              | Executable JARs, embedded server            |
| **Learning Curve**  | Steeper, more flexibility               | Easier, less configuration                  |
| **Typical Use**     | Complex, highly customized applications | Microservices, REST APIs, rapid prototyping |
# Auto-Configuration And Spring Boot Internal Flow
- Maven is a popular [[Build Automation Tools]] used in many JAVA projects.
- In a Spring Boot project, dependencies are specified in the `pom.xml` file.
- Maven then resolves these dependencies from [Maven Central Repository](https://mvnrepository.com/) and includes them in the class path.
****
- Starters like `spring-boot-starter-parent` include a ton of third party libraries into your project by default.
- Its `AutoConfigurations` use these dependencies to setup and pre-configure these libraries automatically.
****
- The `spring-boot-dependencies` `pom.xml` contains every third-party library (and version) that Spring Boot knows.
- These libraries are pre-defined in a `dependencyManagement` section, so you don't have to specify the version numbers in your own project.
## Spring Boot Starter Dependencies
- Starter dependencies are a key feature of Spring Boot that simplify dependency management.
- A starter is a set of convenient dependency descriptors that you can include in your project.
- Each starter typically brings in the dependencies you need for specific feature or technology (e.g., web, JPA, security).

**For example,**
- For example, adding `spring-boot-starter-web` to your project brings in everything needed to build a web application, including Spring MVC and an embedded Tomcat server.
- Starters are named with the pattern `spring-boot-starter-*` (e.g., `spring-boot-starter-data-jpa`, `spring-boot-starter-security`).
## What Is Auto-Configuration?
- It refers to the mechanism that automatically configures Spring applications based on the dependencies present on the class path or other application-specific settings.
- This feature simplifies the setup and development process, allowing developers to focus more on writing business logic rather than configuring frameworks.
- When you add a dependency (for example, a database or web starter), Spring Boot detects it and configures the required beans and settings, so you don't have to write explicit configuration code.
- The auto-configuration process is triggered by annotations such as `@EnableAutoConfiguration` or, more commonly, `@SpringBootApplication`, which combines several key annotations including auto-configuration.
- Auto-configuration is non-invasive. This means if you define your own beans or configuration, Spring Boot will back off and let your custom settings take precedence.
- Spring Boot achieves this through a set of auto-configuration classes located in `spring-boot-autoconfigure.jar`.
- These classes use conditional annotations (such as `@ConditionalOnClass`, `@ConditionalOnProperty`, `@ConditionalOnMissingBean`) to decide whether or not to apply a particular configuration based on the class-path and environment.
## How Auto-Configuration Works?
- **Class path scanning:** Spring boot scans the class path for the presence of certain classes and libraries. Based on what it finds, it applies the corresponding configurations.
- **Configuration classes:** Spring boot contains numerous auto-configuration classes, each responsible for configuring a specific part of the application.
- **Conditional beans:** Each `autoconfiguration` class uses conditional checks to decide if it should be applied. These conditions include the presence of specific classes, the absence of user-defined beans, and specific property settings.
## Core Features Of `AutoConfiguration`
- **`@PropertySources` Auto-registration:** When you run the main method of your Spring Boot Application, Spring Boot will automatically register 17 of the `PropertySources` for you.
- **META - `INF/spring/org.springframework.boot.autoconfigure.AutoConfiguratio n.imports`:** Every Spring Boot project has a dependency on the following library: `org.springframework.boot:spring-boot-autoconfigure`. It is a simple `.jar` file containing pretty much all of Spring Boot’s magic.
- **Enhanced Conditional Support:** Spring Boot comes with its own set of additional `@Conditional` annotations, which make developers' lives easier.
	- `@ConditionalOnBean(DataSource.class)`. The condition is true only if the user specified a `DataSource` `@Bean` in a `@Configuration`.
	- `@ConditionalOnClass(DataSource.class)`. The condition is true if the `DataSource` class is on the class path.
	- `@ConditionalOnProperty("my.property")`. The condition is true if `my.property` is set.

So, basically, Spring boot is just a bunch of `AutoConfigurations` classes (normal Sporing `@Configurration`), that create `@Beans` for you if certain `@Conditions` are met.
## How Starter Dependencies Help Auto-Configuration
- When you add a starter dependency, it pulls in the libraries and classes for a particular feature (e.g., web, data, security) onto your class-path.
- Spring Boot’s auto-configuration mechanism scans the classpath for these libraries. If it finds them, it conditionally applies the relevant auto-configuration classes.
- **For example**, if you add `spring-boot-starter-web`, Spring Boot detects the presence of web-related libraries and automatically configures an embedded server, sets up default error handling, and configures Spring MVC—all without any manual setup.
- If you add your own configuration (such as a custom `DataSource` bean), Spring Boot’s auto-configuration will step back and let your configuration take precedence.
## Spring Boot Internal Flow
1. **Initialization:** When a Spring Boot application starts up, its main entry point is typically a class annotated with `@SpringBootApplication` (or its meta-annotations). This annotation combines several other annotations such as `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.
2. **Spring application context creation:** Spring boot creates an application context which serves as a container for managing beans and their dependencies. It scans the class path for components, configurations, and auto-configurations, and initializes the application context based on the classes and dependencies.
3. **Auto-configuration:** Spring boot auto-configures beans and components based on the class path and detected dependencies. It uses conditional annotations (`@ConditionalOnClass`, `@ConditionalOnBean`, etc.) to configure beans only if certain conditions are met.
4. **Externalized configuration:** Spring boot loads configuration properties from various sources, such as property files (such as `application.properties`), YAML files, environment variables, and command-line arguments. It provides sensible default values for configuration properties and allows them to be easily overridden and customized.
5. **Embedded Web Server Initialization:** If the application is a web application, Spring boot initializes the embedded web server (such as `Tomcat`, `Jetty`, or `Undertow`) based on the application's dependencies and configurations. It configures the server with sensible defaults and starts it to listen for incoming requests.
6. **Application Startup:** Spring boot invokes lifecycle callbacks such as `@PostConstruct` methods and initialization callbacks on beans as the application context is being initialized. Beans are instantiated, dependencies are injected, and any necessary initialization logic is executed.
7. **Application Ready:** Once the initialization process is complete, the application context is fully initialized and ready to handle requests. The embedded web server is up and running, and the application is ready to serve HTTP requests.

****
The internal flow of the application is managed through a layered, modular architecture. Spring Boot leverages key components of the Spring ecosystem.

**Request Handling And Core Processing:**
- When a client sends an HTTP request, Spring Boot applications leverage the Servlet infrastructure to receive and process these requests.
- The request is first handled by the `DispatcherServlet`, which acts as the front controller. It routes the request to the appropriate controller based on the request mapping.
- The controller then executes the relevant business logic, typically by delegating to service layer components.

**Layered Architecture:**
Spring Boot applications follow a layered architecture for separation of concerns and maintainability.
- **Presentation layer:** Handles HTTP requests and responses.. Controllers annotated with `@RestController` reside here and are responsible for interacting with the service layer.
- **Service layer:** Contains business layer and manages the flow between the presentation layer data access layer. Services are annotated with `@Service`.
- **Data access layer:** Responsible for managing interactions with database or external data sources. Repositories (`@Repository`) and entities (annotated with JPA annotations) are defined here.
- **Entity layer:** Represents the application's data model, typically mapped to database tables.
- **DTO layer:** Used for transferring data between layers, especially between the presentation and service layers.
- **Security and Configuration layers:** Handle authentication, authorization, and application configuration using annotations like `@Configuration` and `@Bean`.

**Internal data flow example:**
- A user sends an HTTP request to a REST endpoint.
- The **controller** in the presentation layer receives the request and calls the appropriate **service** method.
- The **service layer** processes business logic and interacts with the **data access layer** to retrieve or persist data.
- The **repository** communicates with the database, returning entities.
- The service may transform entities into DTOs, which are then returned to the controller.
- The controller sends the HTTP response back to the client.

**Embedded server and standalone execution:**
- Spring Boot applications typically use embedded servers (like `Tomcat` or `Jetty`), allowing the application to run as a standalone Java process without external server deployment.

**Architectural patterns:**
- **MVC (Model-View-Controller):** For web applications, separating concerns between data, user interface, and control logic.
- **Microservices:** Decomposing applications into small, independently deployable services.
- **Event-Driven Architecture:** Using Spring Events for decoupled communication between components.
- **CQRS and Saga Patterns:** For advanced use cases in distributed systems.
## Tomcat And Jetty
- Tomcat and Jetty are both popular open-source web servers and servlet containers used to serve Java web applications. 
- They are essential for handling HTTP requests, executing Java Servlets, and supporting web frameworks like Spring.

**Tomcat:**
- Developed by Apache foundation.
- Implements Java Servlet, JSP (`JavaServer` Pages), WebSocket, and Java Expression Language (EL) specifications.
- Often used as the default embedded server in frameworks like Spring Boot.
- More commonly used as a standalone server, requiring XML configuration files and separate installation.
- Known for stability, reliability, and being the standard choice for enterprise Java applications.

**Jetty:**
- Developed by Eclipse foundation.
- Also implements Java Servlet and JSP specifications.
- Designed to be lightweight and highly modular, making it easy to embed within other Java applications.
- Uses properties files for configuration, making deployment and setup more flexible.
- Preferred for microservices, cloud-native, and high-concurrency applications due to its performance and low memory footprint.
- Can be used as a standalone server or embedded directly in Java applications.

**Comparison table:**

| Feature               | Tomcat                                 | Jetty                                 |
| --------------------- | -------------------------------------- | ------------------------------------- |
| **Developer**         | Apache Software Foundation             | Eclipse Foundation                    |
| **Configuration**     | XML files, standalone                  | Properties files, easily embeddable   |
| **Performance**       | Stable, standard, slightly heavier     | Lightweight, high concurrency, fast   |
| **Community Support** | Large, well-established                | Active, but smaller                   |
| **Advanced Features** | More out-of-the-box (clustering, etc.) | Modular, requires plugins for extras  |
| **Use Case**          | Enterprise, standard Java apps         | Microservices, embedded, high-traffic |
# Maven
See [[Build Automation Tools#Maven]]
- It is a build automation and project and dependency management tool primarily used for java projects.
- It plays crucial role in the development, build and dependency management of Spring applications, including those using Spring framework's component scanning and annotation-driven configuration.
![[Maven-as-the-chef.png | center]]

**Features of Maven:**

|Function|Description|
|---|---|
|Dependency Management|Handles downloading and versioning of libraries via `pom.xml`|
|Build Automation|Compiles, tests, and packages code into executable artifacts|
|Standard Project Layout|Enforces a predictable directory and file structure|
|Plugin Support|Enables integration with Spring Boot and other tools through plugins|
|Lifecycle Management|Provides phases (compile, test, package, install, deploy) for automation|
## Project And Dependency Management
- Maven provides a standardized way to manage java projects by defining project structure, dependencies, and build configurations using a declarative XML-based format (`pom.xml`).
- `pom.xml` is used to specify project metadata, dependencies, plugins, repositories and other project related configurations.
- Spring Frameworks and its various modules (e.g., Spring Core, Spring MVC, Spring Boot) are managed as dependencies in Maven projects.
- Maven automatically downloads and manages all required dependencies for the project.
## Build Automation
- Maven automates the build process, including compilation, testing, packaging and deployment, using pre-defined lifecycle phases (e.g., clean, compile, test, package, install), into executable JAR or WAR files.
- These build processes are known as goals.
- Maven facilitates the building and packaging of Spring applications into deployable artifacts (e.g., JAR files, WAR files) for deployment in production environments.

>[!Note]
>To run a JAR file using the terminal, we can use:
>`java -jar /path/to/file.jar`
## Maven Lifecycle
- Maven's lifecycle is a structured sequence of phases that automate the process of building, testing and deploying the project.

**Core Maven lifecycles:**
- **default (build):** Handles project deployment, including compiling code, running tests, packaging, and deploying artifacts.
- **clean:** Cleans the project, removing files generated by previous builds.
- **site:** Generates documentation and project reports.

**Key lifecycle phases:** The most commonly used lifecycle (default lifecycle) includes the following major phases:
- **validate:** Ensures the project is correct and all necessary information is available.
- **compile:** Compiles the source code of the project.
- **test:** Runs unit tests on the compiled code.
- **package:** Packages the compiled code into a distributable format (e.g., JAR, WAR).
- **verify:** Runs checks to ensure the package meets quality criteria.
- **install:** Installs the package into the local Maven repository for use as a dependency in other projects.
- **deploy:** Copies the final package to a remote repository for sharing with other developers or projects.

![[maven-lifecycle.png | center | 450]]
> To run maven commands, we can use `mvwn` shell script in the Spring Boot project.

**How lifecycle and phases work**
- When you run a Maven command for a specific phase (e.g., `mvn package`), Maven executes that phase and all preceding phases in the lifecycle sequence.
- For example, `mvn install` will execute: validate → compile → test → package → verify → install.

**Clean lifecycle:** Handles cleaning up the project, typically by deleting the `target` directory and its contents. Phases include `pre-clean`, `clean`, and `post-clean`.

**Site lifecycle:** Generates project documentation and reports. Phases include `pre-site`, `site`, `post-site`, and `site-deploy`.
## Maven Commands
In a spring boot project, we can build and run our project with maven even if maven is not installed in our system using the Maven wrapper utility (`mvnw`). (See [[Spring Boot/Module 1_Introduction To Spring And Spring Boot/Project Structure#`mvnw`]])

To run maven commands without installing maven, use:
```shell
./mvnw compile
```

Some of the most commonly used maven commands are:
1. `mvn clean`
It deletes the target directory, removing all files generated by previous build.
It ensures a fresh build by cleaning out old compiled files and artifacts.
****
2. `mvn compile`
Compiles the source code of the project and stores the compiled classes in the `target/classes` directory.
It is typically the first step in the build lifecycle.
****
3. `mvn test`
Runs thee unit test using a suitable testing framework, such as `JUnit` on the compiled code.
It helps ensure the code correctness before packaging.
****
4. `mvn package`
Packages the compiled code into a distributable format, such as JAR or WAR files, in the target directory.
It is used to create the final artifact for deployment.
****
5. `mvn install`
Installs the packaged artifact into your local Maven repository (`~/.m2/repository`), making it available for other projects on your machine.
****
6.  `mvn deploy`
Deploys the final artifact to a remote repository.
Used in CI/CD pipelines for distribution.
****
7. `mvn validate`
Validates the project structure and  configurations before proceeding with the build.
It checks if the project is correct and all necessary information is available.
****
8. `mvn site`
Generates project documentation and reports into the `target/site` directory.
It is useful for generating HTML documentation.
****
9. `mvn dependency:tree`
It displays the project's dependency tree, showing all dependency and their transitive dependencies.
It is helpful in diagnosing dependency conflicts.
****
10. `mvn archetype:generate`
Creates a new Maven project from an archetype (template).
It is used for quickly setting up a new project.
**For example,**
```shell
mvn archetype:generate -DgroupId=com.example -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```
****
11. `mvn spring-boot:run`
It is used to run the spring boot project directly from the source code using Maven.
It compiles the code and launches the application without needing to package it as a JAR or WAR file.
It is especially useful during development for quick testing and iteration.
It starts the app on the configured port.
****
12. `mvn spring-boot:build-image`
It is used to build a container image, such as a Docker image, for your spring boot application using Cloud Native Build-packs.
It packages the application and build an OCI-compliant image (Open Container Initiative), which can be deployed to a container platform.
It is useful for cloud-native deployments and simplifies containerization by not requiring a custom Docker file.

### Common Command Line Options for Maven Commands
1. `-DskipTests`
Skips running tests during build process.
**For example,**
```shell
mvn package -DskipTests
```
****
2. `-P<profileName>`
Builds the project with a specific profile.
**For example,**
```shell
mvn install -Pproducton
```
****
3. `-o`
Runs Maven in offline mode, using only the local repository.
**For example,**
```shell
mvn package -o
```
****
4. `-q`
Runs maven in quiet mode, minimizing the output.
**For example,**
```shell
mvn package -q
```
****
5. `-X`
Runs maven in debug mode, showing detailed output.
**For example,**
```shell
mvn package -X
```
****
6. `-f`
It is used to specify an alternate `pom.xml` location.
**For example,**
```shell
mvn -f path/to/pom.xml package
```
