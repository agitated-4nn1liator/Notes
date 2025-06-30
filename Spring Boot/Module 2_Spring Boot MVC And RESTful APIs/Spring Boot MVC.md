- MVC stands for Model, View, and Controller.
- Spring Boot MVC refers to the use of the Model-View-Controller (MVC) architectural pattern within applications built using Spring Boot.
- Spring MVC utilizes annotations like `@Controller`, `@RequestMapping`, `@GetMapping`, and `@PostMapping` to define controllers and map incoming web requests to specific handler methods.
- Spring Boot MVC is also commonly used for building RESTful APIs, where controllers handle requests and return data (often in JSON format) rather than rendering full HTML pages.

**MVC Pattern:**
- **Model:** Represents the application's data and business logic.
- **View:** Handles the presentation layer, rendering the model's data to the user (e.g., HTML pages).
- **Controller:** Manages user input, processes requests, and coordinates interactions between the Model and View.
# Dispatcher Servlet
- Spring MVC works around the Front Controller, i.e., dispatcher servlet.
- The dispatcher servlet handles and dispatches all incoming HTTP requests to the appropriate controllers.
- It uses `@Controller` and `@RequestMapping` as default request handlers.
- The `@Controller` annotation defines that a particular class is a controller.
- The `@RequestMapping` annotation maps web requests to Spring Controller methods.
- It delegates requests to appropriate controllers, based on the configured `HandlerMapping`, and returns a `ModelAndView` object to be rendered by a `ViewResolver`.

**Spring MVC flow:**
![[spring-mvc-flow.png | 450]]

**Front Controller**
- When any web request is made, it first goes to the Front Controller, which is the Dispatcher Servlet.
- The Front Controller stands first, which is why it is named as such. After the request reaches it, the Dispatcher Servlet determines the appropriate controller to handle the request.
- Then, it dispatches the HTTP request to the specific controller.
## Understanding `DispatcherServlet`
It is the core pf the Spring MVC architecture.

**Initialization:**
- When the Spring MVC application starts, `DispatcherServlet` is initialized, and it loads the application context containing all the configurations related to the web application.

**Request Handling:**
Upon receiving a request, the `DispatcherServelt` performs the following tasks:
1. **Receives the request:** `DispatcherServlet` intercepts the incoming request.
2. **Finds the Handler**: It uses `HandlerMapping` to determine the appropriate handler (controller) for the request.
3. **Executes the Handler**: Once the handler is determined, `DispatcherServlet` calls the corresponding controller method.
4. **Returns the Model and View**: The controller returns a `ModelAndView` object, which contains the model data and the view name.
5. **Renders the View**: `DispatcherServlet` uses `ViewResolver` to render the view based on the `ModelAndView` object.
# Architecture
![[spring-boot-mvc-architecture.png | center]]
**Layers of the Spring Boot MVC architecture:**
1. *Client*: They send HTTP requests in form of XML or JSON files which are converted to POJO by `jackson` before handing the request to Controller.
2. *Controller*: It handles the HTTP request and returns HTTP responses back to the client. It is the first point of contact of client's data to the application in Spring Boot MVC architecture. At this layer, we can perform various operations such as logging the data, or authenticating it.
3. *Service layer*: It defines the business logic. It handles the authorization of the request. It talks with the Model layer.
4. *Model:* They are the repositories in the architecture, also known as Entities. These repositories are mapped to the tables within the database on which operations are performed. It is a good practice to add repositories that can access the database. While service layer can directly access the database, but it is not recommended.
# Layered Architecture
![[layered-architecture.png| 450]]
1. **Presentation Layer:** This layer contains Controllers and is responsible for authentication and JSON translation.
2. **Business Layer:** This layer contains business logic and is responsible for performing validation and authorization.
3. **Persistence Layer:** This layer contains the storage logic and has access to the actual database. It can access the database using JPQL(Jakarta Persistence Query Language) which is automatically translated into SQL by Hibernate.
4. **Database:** This layer contains the actual database.
## Presentation Layer
- First point of contact between clients and application.
- It handles user interaction, HTTP requests, and responses.
- It consists mainly of controller classes annotated with `@Controller` or `@RestController`.
- It is responsible for receiving requests, validating input, invoking business logic via service layer, and returning appropriate responses (often as JSON or HTML).
- It uses DTOs (Data Transfer Objects) to communicate with the business layer.

**Annotated Controllers:**
- Spring MVC provides an annotated-based programming model where `@Controller` and `@RestController` components use annotations to express request mappings, request input, exception handling and more.
- The `@RestController` is a shorthand for `@Controller` and `@ResponseBody`, meaning all methods in the controller will return JSON/XML directly to the response body.
## Business Layer
- It contains the core business logic and application rules.
- It is implemented using service classes annotated with `@Service`.
- It enforces business rules, performs validation, and orchestrates operations between the presentation and persistence layers.
- It ensures that only valid operations are performed.
## Persistence Layer
- It manages data access and storage logic.
- It consists of Repository classes annotated with `@Repository`, which interact with the database using JPA (Jakarta Persistence API), JDBC, or other data access technologies.
- It is responsible for CRUD operations and mapping between database tables and application entities.
## Database Layer
- It represents the actual database of the system (e.g., `MySQL`, `PostgreSQL`, `MongoDB`).
- It stores the persistent data for the application.
- The persistence layer communicates with this layer directly to execute SQL queries or other data access operations.
## How The Layers Interact
1. The **Presentation Layer** receives an HTTP request.
2. It delegates processing to the **Business Layer**.
3. The **Business Layer** applies business logic and, if needed, calls the **Persistence Layer** for data access.
4. The **Persistence Layer** interacts with the **Database Layer** to fetch or update data.
5. Results flow back up through the layers to the client.
# Jakarta Persistence API (JPA)
- It is a JAVA specification that standardizes the way JAVA applications interact with relational databases ([[DBMS - Database Management Systems#1. Relational Database]]).
- It acts as a bridge between the object-oriented JAVA code and the relational database tables.
- It enables developers to persist (store), retrieve, update, and delete java objects in the database without writing extensive SQL queries.
## Key Features And Concepts
**Object Relational Mapping (ORM)**
- JPA allows mapping JAVA classes (entities) to database tables using annotations or XML.
- It makes it easier to work with data as objects in java and storing them as rows in a database.

**Specification, Not Implementation**
- JPA itself is a set of interfaces and annotations.
- To actually use JPA, you need an implementation such as Hibernate, `EclipseLink`, or `OpenJPA`.

**`EntityManager`:**
- It is the core API provided by JPA to manage the lifecycle of entities (JAVA objects mapped to database tables).
- It handles operations like persisting, retrieving, updating, and deleting objects.

**JPQL (Java Persistence Query Language)**
- JPA provides its own query language, similar to SQL.
- However, JPQL operates on JAVA objects and their relationships, not directly on database tables.

**CRUD Operations**
- JPA simplifies Create, Read, Update, and Delete operations by allowing developers to work with Java objects instead of writing raw SQL queries.

## How JPA Works
1. **Define Entities:** Annotate Java classes with `@Entity` and other JPA annotations to specify how they map to database tables and columns.
2. **Configure Persistence:** Use a configuration file (like `persistence.xml`) or Spring Boot properties to define database connection details and the JPA implementation.
3. **Use `EntityManager`:** Obtain an `EntityManager` to perform database operations on entities.
4. **Query with JPQL:** Use JPQL or criteria queries to retrieve and manipulate data in an object-oriented way.

![[JPA.png | center]]
> Hibernate is the JPA provider (implementation of JPA).
# Request Mappings
- They are mechanisms in Spring Boot that link incoming HTTP requests to specific handler methods inside the controller classes.
- You can use `@RequestMapping` annotation to map requests to controller methods.
- It has various attributes to march by URL, HTTP methods, request parameters, headers and media types.

There are also HTTP method specific shortcut variants of `@RequestMapping`:
- `@GetMapping`
- `@PostMapping`
- `@PutMapping`
- `@DeleteMapping`
- `@PatchMapping`
## `@RequestMapping`
- This annotation is used to map HTTP requests to specific handler methods in controller classes.
- This annotation is highly customizable and allows you to define which method should handle a particular HTTP request, based on several factors like:
	- URL path
	- HTTP method (GET, POST, etc.)
	- Request Parameters
	- Headers
	- Media types (JSON or XML)

**Basic Syntax:**
```java
@RequestMpping(value = "/path", method = RequestMethod.GET)
public ResponseEntity<String> getHandler() {
	return ResponseEntity.ok("Hello World!");
}
```

**Attributes of `@RequestMapping`**
- **`value` or `path`:** Defines the URL path to map the request.
- `name`: optional parameter used to provide a unique name for request mapping.
- **`method`:** Specifies the HTTP method (GET, POST, PUT, etc.).
- **`params`:** Restricts the request mapping to requests that contain specific query parameters.
- `headers`: Restricts the request mapping to requests that contain specific header values.
- `consumes`: Specifies the media types that the request must be in (e.g., `application/json`).
- `produces`: Specifies the media types that the response will be in.

**For example;**
```java
@RequestMapping(value = "/users", method = RequestMethod.GET, produces = "application/json")
public List<User> getAllUsers() {
    return userService.findAll();
}
```
## More Specific Variants (Shortcuts)
- Spring provides shortcut annotations for common HTTP methods, which makes your code cleaner and more readable. 
- These annotations are functionally equivalent to `@RequestMapping` but are designed to be more specific to each HTTP method.
### `@GetMapping`
- Handles HTTP **GET** requests, typically used for retrieving resources.
- It is equivalent to `@RequestMapping(method = RequestMethod.GET)`.
- You use `@GetMapping` to handle GET requests that retrieve data from the server (such as querying user details, fetching a list of items, etc.).

**For example;**
```java
@GetMapping("/users")
public List<User> getAllUsers() {
    return userService.findAll();
}
```
### `@PostMapping`
- It handles HTTP POST requests, typically used for submitting data to the server for creating new resources.
- It is equivalent to `@RequestMapping(method = RequestMethod.POST)`.
- It is used to handle POST requests such as creating a new user, submitting a form, or creating a new record in the database.

**For example;**
```java
@PostMapping("/users")
public ResponseEntity<User> createUser(@RequestBody User user) {
    User createdUser = userService.createUser(user);
    return ResponseEntity.status(HttpStatus.CREATED).body(createdUser);
}
```
### `@PutMapping`
- It handles HTTP PUT requests, typically used for updating/replacing an existing resource.
- It is equivalent to `@RequestMapping(method = RequestMethod.PUT)`.
- You use `@PutMapping` when you want to update an existing resource completely (e.g., replacing a user’s details with new information).

**For example;**
```java
@PutMapping("/users/{id}")
public ResponseEntity<User> updateUser(@PathVariable Long id, @RequestBody User user) {
    User updatedUser = userService.updateUser(id, user);
    return ResponseEntity.ok(updatedUser);
}
```
### `@PatchMapping`
- It handles HTTP **PATCH** requests, typically used for making partial updates to an existing resource.
- Equivalent to `@RequestMapping(method = RequestMethod.PATCH)`.
- You use `@PatchMapping` when you need to update only a part of an existing resource (e.g., updating a user's email without changing other fields).

**For example;**
```java
@PatchMapping("/users/{id}")
public ResponseEntity<User> updateUserEmail(@PathVariable Long id, @RequestBody User user) {
    User updatedUser = userService.updateUserEmail(id, user.getEmail());
    return ResponseEntity.ok(updatedUser);
}
```
### `@DeleteMapping`
- It handles HTTP **DELETE** requests, typically used for deleting a resource.
- Equivalent to `@RequestMapping(method = RequestMethod.DELETE)`.
- You use `@DeleteMapping` when you want to delete a resource, like removing a user, an item, or any entity from the server.

**For example;**
```java
@DeleteMapping("/users/{id}")
public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
    userService.deleteUser(id);
    return ResponseEntity.noContent().build();
}
```
# Dynamic URL Path
- In **Spring Boot MVC**, a **Dynamic URL path** refers to a URL structure that can include **variable parts**, which change based on the context or data. 
- This allows you to design more flexible and RESTful endpoints where parts of the URL can act as **parameters**.
- It can be used to pass the data from URLs to controllers.

There are 2 ways to specify a dynamic URL path:
1. `@PathVariable` : `/employees/123`
Use path variables when the parameter is an essential part of the URL path that identifies a resource.
**For example;**
```java
@RestController
public class EmployeeController {
	@GetMapping(path = "/{employeeID}")
	public Integer getEmployee(@PathVariable Long employeeID) {
		return "Employee ID: " + employeeID;
	}
}
```

2. `@RequestParam` : `/employees?id=123`
Use query parameters when the parameter is optional and used for filtering, sorting or other modifications to the request.
**For example,**
```java
@RestController
public class EmployeeController {
	@GetMapping(path = "/url")
	public String listEmployees(@RequestParam(required = false, defaultValue = "0"), @RequestParam(required = false) String name) {
		return "Age: " + age + ", Name: " + name;
	}
}
```
# Request Body
- `@RequestBody` is used to bind the HTTP request to a JAVA object in the controller method.
- When a client sends data in the body of a request (e.g., JASON or XML, or other serialized data), `@RequestBody` maps this data to the java object.
- It is typically used in POST, PUT, and PATCH methods where the client sends data that needs to be processed by the server.
- It converts JSON or XML data from the request body into a JAVA object using a message converter (e.g., `Jackson` for JSON), such as `MappingJackson2HttpMessageConverter`.
- Jackson is a popular java library for JSON processing, used to convert JSON into java objects and vice-versa.
- For XML, Spring can use `Jaxb2RootElementHttpMessageConverter`.
- Spring uses `content-type` header in the HTTP request to decide which converter to use.
- The converted object is passed to the method parameter annotated with `@RequestBody`.

**For example;**
```java
@PostMapping("/users")
public ResponseEntity<User> createUser(@RequestBody User user) {
    // The user object is automatically populated with data from the request body
    User createdUser = userService.createUser(user);
    return ResponseEntity.status(HttpStatus.CREATED).body(createdUser);
}
```

**Error Handling:**
- If the request body doesn't match the expected structure or cannot be deserialized, Spring will throw a **`HttpMessageNotReadableException`**, resulting in a **400 Bad Request** response.
## Customizing Deserialization
Using certain annotations, you can customize how Spring deserializes the request body.
**For example:**
- `@JsonProperty` - used to map JSON fields to differently named JAVA fields.
- `@Valid` - to trigger validation on the incoming objects.

**Example usage:**
```java
public class User {
    @JsonProperty("username") // Map the JSON property 'username' to 'name' field in User class
    private String name;

    @NotNull(message = "Email must not be null")
    private String email;
    
    // Getters and Setters
}
```
**In the controller:**
```java
@PostMapping("/users")
public ResponseEntity<User> createUser(@RequestBody @Valid User user) {
    // If the user object is invalid, validation will fail and return 400 Bad Request
    User createdUser = userService.createUser(user);
    return ResponseEntity.status(HttpStatus.CREATED).body(createdUser);
}
```
Here, if the `User` object is not valid (e.g., the email is `null`), Spring will return a `400 Bad Request` response.