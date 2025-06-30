# `InitializingBean`
- Part of the Spring framework.
- Used by beans that need to perform certain actions after all of their properties have been set by the Spring container.
- Used for custom initialization logic, such as validation, resource allocation, or checking that all required properties have been set before the been is put to service.

The interface declares a single method:
```java
void afterPropertiesSet() throws Exception;
```
- This method is called by the Spring container after all the dependencies have been injected in the been.
- You can use this method to perform any initialization that requires all dependencies to be set.
- If there is a misconfiguration or an essential property is missing, you can throw an exception from this method to signal that the bean is not properly configured.

**Example usage:**
```java
import org.springframework.beans.factory.InitializingBean;

public class MyBean implements InitializingBean {
    private String property;

    public void setProperty(String property) {
        this.property = property;
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        // Custom initialization logic
        if (property == null) {
            throw new Exception("Property must be set!");
        }
        System.out.println("Bean is fully initialized with property: " + property);
    }
}
```
> Instead of implementing `InitializingBean`, we can use the `init-method` attribute in XML, or `@PostConstruct` methods.
> Using `InitializingBean` ties the code to the Spring framework, while custom `init` methods or annotations keep the code more decoupled from Spring.

# `CommandLineRunner`
- It is a functional interface provided by the Spring Boot framework.
- It allows developers to execute specific code after the Spring Boot application has started and the application context has been fully initialized.

It contains a single method:
```java
void run(String... args) throws Exception;
```
- This method receives the command line arguments passed to the application.
- All beans implementing this interface will have their run method automatically invoked after the application context is loaded, but before the `SpringApplication.run()` method completes.
- Multiple `CommandLineRunner` beans can exist in a single application and their order can be controlled using `Ordered` interface or `@Order` annotation.
- It is commonly used for tasks like database initialization, cache setup or any custom startup logic.

**Example Usage:**
```java
@Component
public class DatabaseInitializer implements CommandLineRunner {
    @Autowired
    private BookRepository bookRepository;

    @Override
    public void run(String... args) {
        bookRepository.save(new Book("Book A", BigDecimal.valueOf(9.99), LocalDate.of(1982, 8, 31)));
        System.out.println("Database initialized!");
    }
}
```
**Why not main?**
- The main method is static and does not have access to the Spring-managed beans or dependency injection.
## Controlling Execution Order
**`@Order` Annotation:**
- Annotate your `CommandLineRunner` beans with `@Order(n)`, where `n` is an integer.
- Beans with lower order values run before those with higher values.
```java
@Component
@Order(1)
public class FirstRunner implements CommandLineRunner {
    public void run(String... args) { /* ... */ }
}

@Component
@Order(2)
public class SecondRunner implements CommandLineRunner {
    public void run(String... args) { /* ... */ }
}
```
**Ordered Interface:**
- Alternatively, your bean can implement the `Ordered` interface and override the `getOrder()` method to return its order value.
- This approach is functionally equivalent to using `@Order`, but uses Java code rather than annotations.
```java
@Component
public class MyBean implements CommandLineRunner, Ordered {
	@Override
	public void run(String... args) {
		System.out.println("FirstRunner executed");
	}

	@Override
	public int getOrder() {
		return 1; // lower values have higher priority
	}
}
```
