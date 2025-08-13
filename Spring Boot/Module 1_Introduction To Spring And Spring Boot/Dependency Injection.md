**Dependency:** Any object that another object requires to function correctly. For example, if `class A` requires `class B` to perform some task, then `class B` is a dependency of `class A`.

**Dependency Injection:**
- It is a design pattern used to implement Inversion of Control (IoC).
- This means that the control of creating and managing dependencies is shifted from the object itself to an external entity - in Spring's case, the IoC container.
- Instead of objects creating their own dependencies, Spring container injects the dependencies at runtime.
- Dependency Injection (DI), in the context of Spring Framework, is a design pattern and technique used to achieve loose coupling between components in a software application.

**Benefits of Dependency Injections:**
- **Loose Coupling:** Components are decoupled from their dependencies, making them easier to maintain and test. (See [[Coupling]])
- **Flexible Configuration:** Dependencies can be configured externally, allowing for easier customization and swapping of components.
- **Improved Testability:** Components can be easily mocked or replaced during testing, allowing for more thorough and isolated unit tests.

**How dependency injection works in Spring?**
- **Bean Declaration:** Beans are defined either via XML configuration, JAVA annotations, or Java-based configuration classes.
- **Wiring Dependencies:** Dependencies are specified through constructors, setter methods, or directly on fields using annotations like `@AutoWired`.
- **Container Management:** The Spring IoC container reads the configuration, instantiates the beans, resolves their dependencies and injects them as needed.
- **Lifecycle Management:** Spring manages the complete lifecycle of the bean, including their creation, initialization, dependency injection, and destruction.
# How to Inject Dependencies (Types Of Dependency Injection)
**Field Injection:** 
- Dependencies are directly provided into the fields of a class using `@Autowired`.
- While concise, it is less recommended due to testability concerns.

**For example,**
```java
@Component
public class UserDao {
    @Autowired
    private DataSource dataSource;
}
```
****
**Constructor Injection** 
- Dependencies are provided through a class constructor as parameters.
- This is recommended for mandatory dependencies and promotes immutability and testability.

**For example:**
```java
@Component
public class UserDao {
    private final DataSource dataSource;
    @Autowired
    public UserDao(DataSource dataSource) {
        this.dataSource = dataSource;
    }
}
```
> To resolve conflicts, we can use `@Primary` annotation against the bean we wish to prioritize. (See [[Spring Annotations#`@Primary`]])

****
**Setter Injection**
- Dependencies can be set via public setter methods.
- It is useful for optional dependencies.

**For example,**
```java
@Component
public class UserDao {
    private DataSource dataSource;
    @Autowired
    public void setDataSource(DataSource dataSource) {
        this.dataSource = dataSource;
    }
}
```
## Injecting Dependencies Using Configuration Files
- Spring applications commonly use configuration files like `application.properties` or `application.yml` to externalize and inject values into beans. 
- This supports flexible, environment-specific configuration and enables dependency injection of primitive values, strings, and even bean properties.
### Methods To Inject Dependencies From `application.properties`
**1. Using `@Value` annotation:**
- You can inject individual property values directly into fields, constructor parameters, or setter methods using the `@Value` annotation.

```text
# application.properties
app.message=Hello from properties!
```

```java
@Component
public class MessageService {
    @Value("${app.message}")
    private String message;
}
```
Here, Spring will inject the value of `app.message` from `application.properties` into the message field.
****
**2. Using `@ConfigurationProperties`:**
- For grouping and binding related properties, use the `@ConfigurationProperties` annotation. 
- This is ideal for injecting a set of properties into a bean.

```text
# application.properties
mail.hostname=host@mail.com
mail.port=9000
mail.from=mailer@mail.com
```

```java
@Component
@ConfigurationProperties(prefix = "mail")
public class MailProperties {
    private String hostname;
    private int port;
    private String from;
    // getters and setters
}
```
Spring automatically binds all properties with the `mail.` prefix to the fields of the `MailProperties` bean.
You can enable this binding using `@EnableConfigurationProperties(MailProperties.class)` on your main application class if the bean is not annotated with `@Component`.
****
**3. Using Environment object:**
- You can also access properties programmatically via the `Environment` object.

```java
@Autowired
private Environment env;

public void printMessage() {
    System.out.println(env.getProperty("app.message"));
}
```
This approach is useful for dynamic or conditional property retrieval. It will retrieve the value of `app.message` from the `application.properties` file.

> We can also use `@ConditionalOnProperty` annotation to configure beans based on the presence of certain properties in the configuration files. (See [[Spring Annotations#`@ConditionalOnProperty`]])

****
**4. Using Run/Debug Configurations (`IntelliJ IDEA`)**
- In the IDE, we can create our custom run/debug configurations to run, debug and test the code.
- We can specify the Environment Variables to configure the run/debug process.

![[run-debug-configurations.png | center]]

**For example,** let's say we have a property named `deploy.environment` to inject dependencies based on the deployment environment. The current value is set to `development`.
```text
# application.properties
deploy.environment=development
```
By default, any Bean that rely on this property will be configured based on its value, which is `development` here. But if we wish to change the property to `production` without affecting the codebase or the application properties, we can do so by specifying it in the run/debug configurations.
To do so, we can include `DEPLOY_ENVIRONMENT=production` in the environment variable field of the Configurations window.
