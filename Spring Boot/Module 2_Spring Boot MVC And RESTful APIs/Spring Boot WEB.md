# APIs
- Stands for Application Programming Interface.
- It defines the rules that you must follow to communicate with other software systems.
- Developers expose or create APIs so that other applications can communicate with their applications programmatically. 
- APIs can be thought of as the gateway between clients and resources on the web.
- **For example,** the timesheet application exposes an API that asks for an employee's full name and a range of dates. When it receives this information, it internally processes the employee's timesheet and returns the number of hours worked in that date range.
## REST (Refer [RESTful API](https://aws.amazon.com/what-is/restful-api/))
- Representational State Transfer (REST) is a software architecture that defines conditions on how APIs should work.
- REST-based architecture is used to support high-performing and reliable communication at scale.
- APIs can be designed using several different architectures. APIs that follow REST architecture are called RESTful APIs.
### Principles Of REST Architectural Style
The following are the principles of REST architectural style: 
#### Uniform Interface
- It indicates that the server transfers information in a standard format.
- The formatted resource is called a representation in REST.
- The formatted resource can be different from internal representation of the resource stored on the server. 
- **For example,** the server may store the information as text but sends it in an HTML representation format.

Uniform interface imposes 4 architectural constraints:
1. Requests should identify resources, which they do so by using uniform resource identifier.
2. Clients have enough information in the resource representation to modify or delete the resource if they want to. The server meets this condition by sending metadata that describes the resource further.
3. Clients receive information about how to process the representation further. The server achieves this by sending self-descriptive messages that contain metadata about how the client can best use them.
4. Clients receive information about all other related resources they need to complete a task. The server achieves this by sending hyperlinks in the representation so that clients can dynamically discover more resources.
#### Statelessness
- It refers to a communication method in which the server completes every client request independently of all previous requests.
- Clients can request resources in any order and each request is stateless or isolated from other requests.
- The REST API design implements that the server can identify and fulfill the request every time.
#### Layered System
- In a layered system architecture, the client can connect to other authorized intermediaries between the client and server, and it will still receive responses from the server. 
- Servers can also pass on requests to other servers. 
- You can design your RESTful web service to run on several servers with multiple layers such as security, application, and business logic, working together to fulfill client requests. 
- These layers remain invisible to the client.
#### `Cacheability`
- RESTful web services support caching, which is the process of storing some responses on the client or on an intermediary to improve server response time. 
- For example, suppose that you visit a website that has common header and footer images on every page. 
- Every time you visit a new website page, the server must resend the same images. 
- To avoid this, the client caches or stores these images after the first response and then uses the images directly from the cache. 
- RESTful web services control caching by using API responses that define themselves as cacheable or noncacheable.
#### Code On Demand
- In REST architectural style, servers can temporarily extend or customize client functionality by transferring software programming code to the client. 
- For example, when you fill a registration form on any website, your browser immediately highlights any mistakes you make, such as incorrect phone numbers. 
- It can do this because of the code sent by the server.
### REST APIs
- They are a set of rules and conventions for building and interacting with web services that follow design principles of REST architectural style.
- REST is an approach that allows development of networked applications which allow different software applications to communicate over the internet using standard web protocols, such as HTTP.
- They are stateless, meaning the server doesn't store client context between requests. This ensures the backend doesn't have to maintain each session of the API.
- They support request methods for CRUD operations, such as GET, POST, PUT, PATCH, DELETE.

**How REST APIs Work?**
- A client (like a web browser or mobile app) sends a request to a REST API endpoint (a specific URL) using an HTTP method. 
- The server processes the request, performs the necessary action (such as retrieving or updating data), and sends back a response, often in a format like JSON or XML.
### REST Endpoints
- REST endpoint is a specific URL on a server that acts as a point of contact for clients to access resources or functionality provided by a RESTful API.
- It is essentially an address where the client sends requests to interact with the server's data or services.
- In a RESTful API, resources, like users, products, or blog posts, are identified by unique URL.
- Clients interact with these resources using standard HTTP methods like GET, POST, PUT/PATCH, and DELETE.

**Anatomy of an endpoint:**
A typical REST endpoint URL includes:
- **Host:** The server's address, such as `api.example.com`.
- **Path:** The specific resource or action being accessed, such as `/users/123/profile`.
- **Optional query parameters:** Used for filtering or sorting data, such as `?sort=asc&limit=10`.

**For example;**
- `https://api.example.com/users` might be the endpoint to retrieve all users.
- `https://api.example.com/users/123` might be an endpoint to retrieve a specific user with ID `123`.
### HTTP Methods
**GET**
- Retrieves data from the server.
- It does not modify the data on the server.
- Multiple identical requests will have the same result.
- Responses can be cached for improved performance.
- It is used for requesting information such as a web page, user data, or a list of items.

**For example:**
- `GET /users` - Retrieves a list of all users.
- `GET /users/1` - Retrieves details of the user with ID 1.
****
**POST**
- Submits data to the server to create a new resource.
- Data is sent int request body (e.g., form data or JSON payload).

**For example:**
- `POST /users` - Creates a new user by sending the user details in the request body.
- `POST /login` - Submits the login credentials to authenticate the user.
****
**PUT**
- Updates an existing resource or creates a new one if it doesn't exist.
- The entire resource id replaced by the request data.
- The request body should contain the complete data of the resource.

**For example:**
- `PUT /users/1` - Updates the details of user of ID 1 with the new data sent in the request body.
****
**PATCH**
- Apply partial updates to an existing resource.
- Only the data fields that need to be updated need to be included in the request body.
- It doesn't replace the entire resource. Only modifies the fields specified in the request body.

**For example:**
- `PATCH /users/1` - Updates only the specified fields for user 1.
****
**DELETE**
- Removes a resource form the server.
- The resource is identified by its URL, and no additional data is needed.

**For example:**
- `DELETE /users/1` – Deletes the user with ID 1.
- `DELETE /posts/10` – Deletes the post with ID 10.

**Request HTTP Method examples:**
- `GET /users`: Retrieves a list of all users.
- `GET /users/{id}`: Retrieves a specific user by ID.
- `POST /users`: Create a new user.
- `PUT /users/{id}`: Update an existing user by ID.
- `PATCH /users/{id}`: Partially update an existing user by ID.
- `DELETE /users/{id}`: Deletes a user by ID.
## SOAP APIs
- Stands for Simple Object Access Protocol APIs.
- It is also a message specification for exchanging information between systems and applications.
- It is a more structured and formalized way of designing APIs.
- SOAP is older, established, and dependable nut can be slower than other architectural styles like REST.
- While it uses HTTP for passing messages, its architectural patterns are not as closely aligned with HTTP as REST.
- SOAP can also employ other protocols besides HTTP, such as Simple Mail Transport Protocol (SMTP), Transmission Control Protocol (TCP), and User Data Protocol (UDP).
- SOAP gives you much more guidance on the structure of the request and response, as well as the message content and how it will be encoded.
- It uses XML as the data format for messages being sent and received by an API client.

> Using SOAP, when designing APIs, focusses on the message, whereas REST focusses more on defining messages as resources.

It provides 4 distinct dimensions to the API protocol:
1. **Envelope:** Defines the structure of the message.
2. **Encoding:** Rules for expressing the type of data.
3. **Requests:** How each SOAP API request is structured.
4. **Response:** How each SOAP API response is structured.
### Key Characteristics Of SOAP APIs
- **XML-based messaging:** SOAP APIs use XML to structure the messages and define the structure and content of requests and responses.
- **Protocol-driven:** SOAP is a protocol itself, hence, it defines very rigid rules and standards for communication, such as message structure, encoding and error handling.
- **Emphasis on standards:** They are known for their strong emphasis on standardization, which can be useful for complex enterprise-level applications where consistency and reliability are paramount.
- **Security:** SOAP offers built-in security features, including authentication and encryption, making it suitable for sensitive data exchange.
- **Reliability:** SOAP APIs are designed for reliable transactions, with features like message integrity checks and error handling mechanisms.
### How SOAP APIs Work?
1. **Request:** A client application sends a SOAP request (an XML message) to a SOAP API endpoint.
2. **Processing:** The SOAP API endpoint receives the request, validates it against the defined XML schema, and processes the request based on the defined operations.
3. **Response:** The API endpoint returns a SOAP response (another XML message) to the client, including the results of the operation or any error information.
### Common Use Cases
- **Enterprise integration:** SOAP APIs are frequently used in enterprise environments for integrating different systems and applications, such as CRM, ERP, and other business-critical systems.
- **Financial transactions:** SOAP's security and reliability features make it suitable for financial transactions and other sensitive data exchanges.
- **Legacy systems:** SOAP APIs can be used to connect with legacy systems that may not be compatible with newer technologies.
### Advantages Of SOAP
- Since SOAP supports multiple protocols such as HTTP, SMTP, TCP, and UDP, it allows for more flexibility when it comes to moving data, content, and media.
- SOAP is language, transport, and even platform independent, whereas REST requires the use of HTTP.
- SOAP is very secure, which makes it perfect for systems that handle sensitive data, such as financial services and online banking applications.
- SOAP works well in distributed enterprise environments, instead of depending on direct point-to-point communication.
- SOAP has built-in error handling features, which makes it easy to understand what happened when a request fails.
### Disadvantages Of SOAP
- It doesn't support caching API calls making it slower than REST.
- SOAP is much more complicated than REST, which can have performance implications.
- SOAP is much less adaptable than REST.
## Differences Between REST and SOAP APIs
| **Aspect**                 | **REST**                                              | **SOAP**                                              |
| -------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
|                            | Representational State Transfer                       | Simple Object Access Protocol                         |
| **Style**                  | Architectural style                                   | Protocol                                              |
| **Standard**               | No strict standard, uses HTTP methods                 | Very strict standard (WSDL, XML schema)               |
| **Protocol**               | Primarily HTTP/HTTPS                                  | Protocol agnostic (HTTP, SMTP, TCP, UDP)              |
| **Transport**              | Lightweight                                           | Heavyweight (due to XML and headers)                  |
| **Supported data formats** | Commonly JSON, XML, YAML, etc.                        | Only XML                                              |
| **Readability**            | More human readable (JSON)                            | Verbose and complex (XML)                             |
| **Contract**               | No strict contract (Optional `OpenAPI`/Swagger)       | Strict contract defined by WSDL                       |
| **Coupling**               | Loosely coupled                                       | Tightly coupled                                       |
| **HTTP Methods**           | GET, POST, PUT, DELETE                                | Uses single POST method (all actions go through POST) |
| **Orientation**            | Resource oriented, focusses on resources (`/users/1`) | Action oriented (`getUsersById`)                      |
| **Performance**            | Faster                                                | Slower                                                |
| **Scalability**            | Better suited for large-scale systems                 | Less scalable                                         |
| **Security standards**     | Relies on HTTPS, OAuth, JWT, etc.                     | Built-in WS-Security (encryption, signature, etc.)    |
| **Suitable for**           | Public APIs                                           | Enterprise applications needing strict security       |
| **Useage Today**           | Widely popular for modern web/mobile APIs             | Mostly legacy enterprise systems                      |
# `spring-boot-starter-web`
- This dependency is used for building `RESTful` applications using Spring MVC.
- It uses Tomcat as the default embedded container.

It contains the following dependencies:
- `spring-boot-starter`: contains all dependencies required to create a Spring Boot application, such as IoC, DI, etc.
- `jackson`: contains dependencies required for conversion between JSON to POJO(Plain-Old-Java-Objects). It handles JSON serialization and de-serialization, making it easy to work with RESTful data formats.
- `spring-core`: contains core dependencies for the Spring application.
- `spring-mvc`: stands for Model-View-Controller. It is an architecture for building scalable projects. It provides the foundational framework for building web applications and REST APIs.
- `spring-boot-starter-tomcat`: contains a fully configured embedded server, `tomcat`. It is the default embedded servlet container, so you don't need to install a separate web server.

**Features:**
- it is compatible with web development.
- It can be auto-configured.

**Why use it?**
- **Simplifies dependency management:** Instead of manually specifying and managing multiple individual dependencies, you add just one starter, and it brings in everything needed for web development.
- **Auto-configuration:** Spring Boot automatically configures the application based on the included dependencies, reducing boilerplate and setup time.
- **Production-Ready:** Out-of-the-box, it supports REST controllers, JSON processing, and runs with an embedded server, making it easy to get started and deploy.

**How to use?**
To include the `spring-boot-starter-web` dependency, add the following in the Maven `pom.xml` file.
```text
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
Or, the equivalent in Gradle.
## Differences with `spring-boot-starter-tomcat`
|Aspect|`spring-boot-starter-web`|Tomcat (via `spring-boot-starter-tomcat`)|
|---|---|---|
|**Purpose**|Provides all dependencies to build web applications with Spring MVC, REST APIs, and includes an embedded servlet container by default|Provides only the embedded Tomcat servlet container and its dependencies|
|**Includes**|Spring MVC, Jackson (JSON), core Spring libraries, and `spring-boot-starter-tomcat`|Only Tomcat libraries for running a servlet container|
|**Web Framework**|Yes (Spring MVC and REST support)|No (just the server, not the web framework)|
|**Embedded Server**|Yes (Tomcat by default, but can be replaced with Jetty or Undertow)|Yes (Tomcat only)|
|**Typical Use Case**|Building full-featured web apps or REST APIs with Spring Boot|Using Tomcat as the server for custom or non-Spring web apps, or replacing the default server in other starters|
|**Dependency Hierarchy**|Includes `spring-boot-starter-tomcat` as a transitive dependency|Does not include Spring MVC or other web libraries|
# Spring Boot Web Project Structure
- Client talks to controller using HTTP requests.
- Controller converts the incoming request into DTO (Data Transfer Objects) and passes it to the service layer It resides in the presentation layer.
- Service layer (Business layer) interacts with the repository using entities. These are different from the DTO because we do not want to expose the database to clients.
- Repository (Persistence layer) is where CRUD operations are performed on the actual database using the entities.
![[spring-boot-web-project-structure.png | center]]

> [!Note]
> Controller can only talk to the service layer using DTO. It can not access the repository or the actual database directly.
> Service layer can delegate the task to repository which is responsible for CRUD operations to be performed on actual database using the entities. 
> Additionally, service layer defines the business logic such as validation and authorization.

In a basic Spring Boot Web project, these layers can be defined using different packages. These packages are: `controllers`, `services`, `repositories`, `configs`, and `utils`.

`controllers`
- Handle incoming HTTP requests and return responses to the client.
- Maps HTTP endpoints using annotations like `@RestController`, `@RequestMapping`, `@GetMapping`, etc.
- Uses DTOs (Data Transfer Objects) to delegate business logic to the service layer.

**For example,**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping
    public List<UserDto> getAllUsers() {
        return userService.getAllUsers();
    }
}
```
****
`services`
- Encapsulates the business logic of the application and performs business operations.
- Transforms DTOs into entities and vice-versa.
- Calls repositories methods for data access using entities.
- Classes are annotated with `@Service` annotation.

**For example;**
```java
@Service
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public List<UserDto> getAllUsers() {
        return userRepository.findAll()
                             .stream()
                             .map(this::convertToDto)
                             .collect(Collectors.toList());
    }

    private UserDto convertToDto(User user) {
        return new UserDto(user.getId(), user.getName());
    }
}
```
****
`repositories`
- Handles data access and persistence operations.
- Extends Spring Data JPA interfaces like `JpaRepository` or `CrudRepository`..
- Defines custom database queries if needed.

**For example;**
```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
```
****
`configs`
- This package is used to store application configuration classes.
- Its purpose is to configure beans, security, CORS, Swagger, etc.
- Classes are annotated with `@Configuration`, `@Enable...`, etc.

**For example;**
```java
@Configuration
public class WebConfig {
    @Bean
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }
}
```
****
`utils`
- This package contains utility classes used throughout the application.
- It provides reusable logic or constants.
- It should not depend on the Spring context.

**For example;**
```java
public class DateUtil {
    public static LocalDate parseDate(String dateStr) {
        return LocalDate.parse(dateStr, DateTimeFormatter.ISO_DATE);
    }
}
```
## Important Terminologies
`dto`
- Stands for Data Transfer Objects.
- Represents data sent between client and server.
- Avoids exposing entity objects directly.
- Contains only necessary fields for transfer.

**For example;**
```java
public class UserDto {
    private Long id;
    private String name;

    // Constructors, Getters, Setters
}
```
****
`entities`
- Defines JPA (Jakarta Persistence API) entities that map to database tables.
- Represents persistent domain objects.
- Uses annotations like `@Entity`, `@Id`, `@Column`.

**For example;**
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;

    // Getters, Setters
}
```
