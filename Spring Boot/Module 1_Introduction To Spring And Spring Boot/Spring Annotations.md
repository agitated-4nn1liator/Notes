# Spring Stereotype Annotations
- These are annotations that mark classes with a specific role or purpose within the application.
- These annotations are part of the **Spring Framework**.
- These annotations help Spring automatically manage and configure beans, simplifying the application development process.
- They are primarily used for Dependency Injection (DI), bean lifecycle management, and configuration in Spring-based applications.
- They aid in simplifying the configuration process.
## `@Component`
- It indicates that the class is a Spring-managed component (bean).
- When the application starts, spring scans the package and automatically register classes marked with `@Component` as beans in the application context.
- It is the most generic of the Spring Stereotype annotations.

```java
@Component
public class MyComponent {
	// Class implementation
}
```
## `@Service`
- It is a specialized `@Component` and is typically used to mark a class as service, such as utility classes, etc.
- It doesn't add any extra functionality than `@Component`, but it makes the class role more clear.
- It is used for classes that provide business logic or service-related functionality.

```java
@Servvice
public class MyService {
	// Business logic here
}
```
## `@Repository`
- It is also a specialized `@Component`.
- It is used for classes that interact with databases or other persistence storage.
- It has some additional features like exception translation.
- It is commonly used to annotate DAO (Data Access Object) classes.
- It also allows Spring to translate any persistence-related exceptions into `DataAccessException` hierarchy.

```java
@Repository
public class MyRepository {
	// database interaction code
}
```
## `@Controller`
- This indicates that the class is a Spring MVC controller.
- It is typically used for handling HTTP requests in a web application.
- It is a key annotation in the Spring MVC framework, usually found in the presentation layer.
- Controllers handle incoming requests, interacts with services and return a model and view to the client.

```java
@Controller
public class MyController {
	@RequestMapping("/home")
	public String home() {
		return "home"; // return a view name
	}
}
```
## `@Configuration`
- It marks the class as the source of bean definitions for the application context.
- It is used to configure beans in Java-based Spring configuration.
- It is used to define Spring configuration classes.
- You can use `@Bean` methods within the `@Configuration` class to define individual beans.

```java
@Configuration
public class AppConfig {
	@Bean
	public MyService myService() {
		return new MyService;
	}
}
```
## `@Bean`
- It is used to declare an individual bean in the `@Configuration` class.
- Methods annotated with `@Bean` will be instantiated and return objects that will be managed as beans by the Spring container.

```java
@Configuration
public class AppConfig {
	@Bean
	public MyService myService() {
		return new MyService;
	}
}
```
## `@AutoWired`
- It performs dependency injection.
- It automatically injects the appropriate bean into the class.
- The bean can be injected by type, name, or constructor.
- It can be used to inject dependencies into fields, constructors or setter methods.

```java
@Component
public class MyComponent {
	@AutoWired
	private MyService myService;
}
```
## `@PostConstruct`
- It indicates a method that should be executed after the bean has been fully initialized and all the dependencies have been injected.
- It is helpful for running custom initialization logic right after the bean's dependencies have been injected and before the bean is used by the application.

```java
@Component
public class MyComponent {
	@PostConstruct
	public void init() {
		// initilaization logic
	}
}
```
## `@PreDestroy`
- It marks a method that needs to be executed right before the bean is destroyed.
- It is useful for releasing resources, closing connections, or performing any cleanup tasks when the bean is being destroyed, typically when the Spring container is being shutdown.

```java
@Component
public class MyComponent {
	@PreDestroy
	public void cleanup() {
		// cleanup code
	}
}
```
## `@SpringBootApplication`
- This annotation is used to define the starting point of the `SpringBoot` application.
- One `SpringBoot` application should only have a single `@SpringBootApplication` annotation in it.
- This annotation inherits from the Component annotation. This implies that the `SpringBootApplication` is itself a component and that the main class is managed as a bean.
- It is a composite annotation in Spring Boot, meaning it combines multiple annotations into one.

It is equivalent to having following three annotations:
1. `@Configuration`: Marks the class as the source of bean definitions for the application context. It indicates that the class can be used to configure beans.
2. `@EnableAutoConfiguration`: Tells Spring Boot to automatically configure the application based on the dependencies present on the class path. 
3. `@ComponentScan`: Instructs Spring to scan the current package and its sub-packages for annotated components and register them as beans in the application context.
## `@Primary`
- It is used to resolve the ambiguity when multiple beans of the same type are available for dependency injection.
- By making a single `@Bean` `@Primary`, you can instruct Spring to inject that bean by default when no specific qualifier is provided.
- By annotating one of the beans with `@Primary`, you tell Spring to prefer that bean for auto-wiring unless another bean is explicitly specified using `@Qualifier`.
- If you want to inject a different bean, use `@Qualifier` to specify it explicitly.
- Each bean should have a unique name to avoid conflicts, as `@Primary` does not resolve naming conflicts.

**For example,**
```java
@Configuration
public class Config {
    @Bean
    public Employee JohnEmployee() {
        return new Employee("John");
    }

    @Bean
    @Primary
    public Employee TonyEmployee() {
        return new Employee("Tony");
    }
}
```
When you inject `Employee` without any qualifier, Spring will inject the `TonyEmployee` bean because it is marked as `@Primary`.

**With interfaces:**
```java
@Component
public class DepartmentManager implements Manager {
    // ...
}

@Component
@Primary
public class GeneralManager implements Manager {
    // ...
}
```
When you inject `Manager`, the `GeneralManager` bean will be injected by default.
## `@Qualifier`
- It is also used to resolve ambiguity when multiple beans of the same type exists in the application context.
- It works alongside `@Autowired` to specify exactly which bean should be injected when more than one candidate is available.
- By default, Spring injects dependencies by type using `@Autowired`. 
- If there are multiple beans of the same type, Spring cannot decide which one to inject and throws a `NoUniqueBeanDefinitionException`.
- The `@Qualifier` annotation enables you to specify the exact bean to inject by name, eliminating this ambiguity.

**For example,**
```java
public interface MessageService {
    void sendMsg(String message);
}

@Component("emailService")
public class EmailService implements MessageService {
    public void sendMsg(String message) { System.out.println("Email: " + message); }
}

@Component("smsService")
public class SMSService implements MessageService {
    public void sendMsg(String message) { System.out.println("SMS: " + message); }
}
```
To inject a specific implementation, we can use:
```java
@Component
public class NotificationSender {
    @Autowired
    @Qualifier("emailService")
    private MessageService messageService;
}
```
**Usage with constructors:**
```java
public class NotificationSender {
	private final MessageService messageService;
	
	@Autowired
	public NotificationSender(@Qualifier("smsService") MessageService messageService) {
	    this.messageService = messageService;
	}
}
```
## `@ConditionalOnProperty`
- It is used to conditionally enable or disable the registration of beans based on the presence and value of specific properties in the application's configuration files (such as `application.properties` or `application.yml`).
- It allows you to control whether a bean should be created depending on whether a certain property exists and optionally whether it has a specific value.

**How it works?**
- Spring evaluates the specified property (or properties) int he environment.
- The bean is created only if the property is present and its value is not set to false.
- This behavior can be customized using attributes like `havingValue` and `matchIfMissing`.

**Key Attributes:**

| **Attribute**    | **Description**                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------- |
| `name`           | Name of the property to check. Can be used with `prefix` for grouping.                       |
| `prefix`         | The common prefix for the property name(s).                                                  |
| `havingValue`    | The expected value of the property for the condition to match (Bean registration).           |
| `matchIfMissing` | If set to `true`, the condition matches even if the property is missing (default is `false`) |
**Example Usage:**
To cerate a Bean only if the property `notification.service` exists in the application's configuration file (`application.properties`):
```text
# application.properties
notification.service=email
```

```java
@Bean
@ConditionalOnProperty(prefix = "notification", name = "service")
public NotificationSender notificationSender() {
    return new EmailNotification();
}
```
- The bean `notificationSender` will be created only if `notification.service` is defined and not set to `false`.
## `@ConditionalOnClass`
- It is used to enable or disable a configuration or bean based on the presence of specific classes on the application's class-path.
- It checks if one or more specified classes are available in the runtime class-path.
- If all of the specified classes are present, the bean is loaded.
- If any of the class is missing, the configuration is skipped without any error.
- It is useful in auto-configuration scenario when you want to enable certain features only if their dependencies are available.

**Where is it used?**
- Commonly used in Spring Boot's auto-configuration classes to conditionally apply configurations based on the presence of libraries or frameworks.
- Helps avoid `ClassNotFoundException` by preventing bean creation if required classes are absent.

**How it works internally?**
- The condition is evaluated by inspecting the bytecode metadata without loading the classes directly, making it safe to specify classes that may not be present.
- When applied on `@Configuration` classes, it controls whether the entire configuration is processed.
- When used on `@Bean` methods, extra care is needed because the JVM may load the return type class before the condition is checked; isolating such beans in separate configuration classes is recommended.

**Usage Example:**
```java
@Configuration
@ConditionalOnClass(DataSource.class) // Only load if DataSource is on the classpath
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public DataSource dataSource() {
        // Configure and return DataSource bean
    }
}
```
In this example, the `DataSourceAutoConfiguration` class is only applied if the `javax.sql.DataSource` class is present on the class-path.

- If you want to use `@ConditionalOnClass` on a `@Bean` method whose return type is the class being checked, place the bean inside a nested `@Configuration` class annotated with `@ConditionalOnClass` to avoid class loading errors.
- You can specify classes either by `Class<?>[] value()` or by class names as strings using `name()`.
## `@ConditionalOnBean`
- It is used to configure beans based on the presence of one or more specific beans int he Spring application context (Bean Factory).
- The annotated bean is created only if all the specified beans are already present in the application context.
- It checks for beans by type, name, or annotation.
- If any of the required bean is absent, the bean creation is skipped.

**Key points:**
- The condition matches when **all** specified beans are present, but they do not have to be the same bean.
- When placed on a `@Bean` method without specifying any attributes, the condition defaults to checking for a bean of the return type of that method.
- It only matches beans that have already been registered (processed) in the context at the time of evaluation, so it is recommended to use this annotation mainly in auto-configuration classes.
- If the dependent bean is created by another auto-configuration, ensure the order of auto-configuration so that the dependent bean is registered after the required bean.

**Example Usage:**
```java
@Configuration
public class MyAutoConfiguration {

    @Bean
    @ConditionalOnBean(DataSource.class)
    public MyService myService(DataSource dataSource) {
        return new MyService(dataSource);
    }
}
```
In this example, the `myService` bean will only be created if a `DataSource` bean exists in the application context.

Multiple bean conditions can also be applied:
```java
@Bean
@ConditionalOnBean({DataSource.class, CacheManager.class})
public MyService myService(DataSource dataSource, CacheManager cacheManager) {
    return new MyService(dataSource, cacheManager);
}
```
## `@SpringBootTest`
- It is used in Spring Boot testing to initialize the entire application context for integration tests.
- It enables you to run tests with the full Spring Boot environment, including all beans, configurations, and dependencies, simulating the real application runtime.

**Purpose:**
- **Starts the full application context** by loading all Spring beans, configurations, and environment settings as if the application were running normally.
- Supports **integration testing** across the layers such as controllers, services, and repositories together.
- Allows customization of the application context by specifying classes, properties, environment variables, and arguments.
- Can simulate different **web environments**, including starting a real or mock web server on a defined or random port.
- Provides **`TestRestTemplate`** or **`WebTestClient`** support for testing web layers if a full servlet environment is started.

**Usage Example:** The annotation is used before a test class to have Spring Boot initialize the context for the test.
```java
@SpringBootTest
public class MyServiceIntegrationTest {

    @Autowired
    private MyService myService;

    @Test
    public void testServiceMethod() {
        // your test code
    }
}
```
**Important Attributes of `@SpringBootTest`:**

| **Attribute**    | **Description**                                                                                                                                       | **Default Value**                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `classes`        | Specifies which configuration classes to use for loading the context, if none, searches automatically.                                                | Empty, auto-detects               |
| `webEnvironment` | Defines the web environment type to create - no web environment, mock servlet environment, or real servlet environment with a random or defined port. | `MOCK` (mock servlet environment) |
| `properties`     | In-line properties to add or override in the Spring Environment during the test.                                                                      | Empty Array                       |
| `args`           | Application arguments to pass when starting the context.                                                                                              | Empty array                       |
| `useMainMethod`  | How the main method of the `SpringBootConfiguration` class is used to start the application.                                                          | `NEVER`                           |
**Web Environment Options:**
- `MOCK`: It is the default value which loads the mock servlet environment. No actual server is started.
- `RANDOM_PORT`: Starts the server on a random available port.
- `DEFINED_PORT`: Starts the server on the port defined in properties.
- `NONE`: No web environment is started.
## `@Test`
- `@Test` annotation is part of `JUnit`, the most widely used testing framework in java.
- This annotation marks a method as a test method, signaling to the `JUnit` that the method should be used as a test case.
- It identifies `public void` methods with no arguments that contain test codes.

**For example:**
```java
@Test
public void exampleTest() {
    // test code here
}
```

**Features and Optional Attributes (`JUnit4`):**
- `timeout`: Specifies a timeout in milliseconds. If the test runs longer than the specified limit, it fails.
**For example:**
```java
@Test(timeout = 1000)
public void testTimeout() {
	// test code
}
```

- `expected`: Specifies an exception class that the test method is expected to throw. If the method throws this exception, the test passes, otherwise, it fails.
**For example:**
```java
@Test(expected = IllegalArgumentException.class)
pulic void testException() {
	// test code
}
```

**In `JUit5`:**
- In `JUnit5`, the `@Test` does not include parameters like `timeout` and `expected`.
- Instead, it uses other constructs, such as Assertions and Extensions, to handle timeouts and expected exceptions.

