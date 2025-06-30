# Bean Creation
## Creating Beans in `SpringBoot` application using Stereotype annotations
**Apple class that needs to be managed as a bean in the `SpringBoot` application:**
```java
package com.springBoot.Introduction.IntroductionToSpringBoot;  
import org.springframework.stereotype.Component;  
  
@Component  
public class Apple {  
    void eatApple() {  
        System.out.println("I am eating an apple");  
    }  
}
```
**Main method that implements the Apple object as bean:**
```java
package com.springBoot.Introduction.IntroductionToSpringBoot;  
  
import org.springframework.beans.factory.annotation.Autowired;  
import org.springframework.boot.CommandLineRunner;  
import org.springframework.boot.SpringApplication;  
import org.springframework.boot.autoconfigure.SpringBootApplication;  
  
@SpringBootApplication  
public class IntroductionToSpringBootApplication implements CommandLineRunner {  
  
    @Autowired  
    Apple obj;  
  
    public static void main(String[] args) {  
       SpringApplication.run(IntroductionToSpringBootApplication.class, args);  
    }  
  
    @Override  
    public void run(String... args) throws Exception {  
       obj.eatApple();  
    }  
}
```
## Creating Beans in `SpringBoot` application using explicit bean declaration in configuration class
**Apple class that needs to be managed as a bean:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
public class Apple {  
    void eatApple() {  
        System.out.println("I am eating an apple");  
    }  
}
```
**`AppConfig` class which is the configuration class which contains methods for defining and configuring beans:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
import org.springframework.context.annotation.Bean;  
import org.springframework.context.annotation.Configuration;  
  
@Configuration  
public class AppConfig {  
  
    @Bean  
    Apple getApple() {  // factory method
        return new Apple();  
    }  
}
```
**Main method that implements the Apple object as bean:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
import org.springframework.beans.factory.annotation.Autowired;  
import org.springframework.boot.CommandLineRunner;  
import org.springframework.boot.SpringApplication;  
import org.springframework.boot.autoconfigure.SpringBootApplication;  
  
@SpringBootApplication  
public class IntroductionToSpringBootApplication implements CommandLineRunner {  
  
    @Autowired  
    Apple obj;  
  
    public static void main(String[] args) {  
       SpringApplication.run(IntroductionToSpringBootApplication.class, args);  
    }  
  
    @Override  
    public void run(String... args) throws Exception {  
       obj.eatApple();  
    }  
}
```
### 1. Static Factory Methods for Bean Creation
 - It is a static method that belongs to the class which is used to create and return an instance of the class.
 - There is no need to create an instance of the class to invoke the static method of the class.
 - The static method is invoked using the class name and returns an object which will be managed by the IoC container as a bean.

**For example:**
**`UserService` class whose bean will be created using the static factory method:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
public class UserService {  
    private String name;  
  
    private UserService(String name) {  
        this.name = name;  
    }  
  
    // Static factory method for bean creation  
    public static UserService createUserService(String name) {  
        return new UserService(name);  
    }  
  
    void displayUser() {  
        System.out.println("Name: " + name);  
    }  
}
```
**`AppConfig` class that contains the factory method to manage the beans:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
import org.springframework.context.annotation.Bean;  
import org.springframework.context.annotation.Configuration;  
  
import java.util.Scanner;  
  
@Configuration  
public class AppConfig {  
    @Bean  
    UserService getUserService() {  
        Scanner scanner = new Scanner(System.in);  
  
        System.out.print("Enter Name: ");  
        String name = scanner.nextLine();  
  
        return UserService.createUserService(name);  
    }  
}
```
**Main method of the application:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
import org.springframework.beans.factory.annotation.Autowired;  
import org.springframework.boot.CommandLineRunner;  
import org.springframework.boot.SpringApplication;  
import org.springframework.boot.autoconfigure.SpringBootApplication;  
  
@SpringBootApplication  
public class IntroductionToSpringBootApplication implements CommandLineRunner {  
    @Autowired  
    UserService userService;  
  
    public static void main(String[] args) {  
       SpringApplication.run(IntroductionToSpringBootApplication.class, args);  
    }  
  
    @Override  
    public void run(String... args) throws Exception {  
       userService.displayUser();  
    }  
}
```
### 2. Instance Factory Methods for Bean Creation
- It is an instance method which is used to cerate beans. This means it requires an instance of the class to be invoked.
- It is useful in cases where you need to perform some kind of setup or initialization that requires an already instantiated object.
- Spring can use this instance method to create the bean of that class.

**For example:**
**`UserService` class whose bean will be created using the instance factory method:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
public class UserService {  
    private String name;  
  
    public UserService(String name) {  // Constructor of the class
        this.name = name;  
    }  
  
    // Instance factory method for bean creation  
    public UserService createUserService(String name) {  
        return new UserService(name);  
    }  
  
    void displayUser() {  
        System.out.println("Name: " + name);  
    }  
}
```
**`Appconfig` class that contains the factory method to manage the beans:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
import org.springframework.context.annotation.Bean;  
import org.springframework.context.annotation.Configuration;  
  
import java.util.Scanner;  
  
@Configuration  
public class AppConfig {  
    @Bean  
    UserService getUserService() {  
        Scanner scanner = new Scanner(System.in);  
  
        System.out.print("Enter Name: ");  
        String name = scanner.nextLine();  
  
        UserService userService = new UserService(name);  
  
        return userService.createUserService(name);  
    }  
}
```
**Main method of the application:**
```java
package com.springBoot.week1Introduction.IntroductionToSpringBoot;  
  
import org.springframework.beans.factory.annotation.Autowired;  
import org.springframework.boot.CommandLineRunner;  
import org.springframework.boot.SpringApplication;  
import org.springframework.boot.autoconfigure.SpringBootApplication;  
  
@SpringBootApplication  
public class IntroductionToSpringBootApplication implements CommandLineRunner {  
    @Autowired  
    UserService userService;  
  
    public static void main(String[] args) {  
       SpringApplication.run(IntroductionToSpringBootApplication.class, args);  
    }  
  
    @Override  
    public void run(String... args) throws Exception {  
       userService.displayUser();  
    }  
}
```
# Beans Lifecycle
1. **Bean Creation:** The bean instance is created by invoking a static factory method or an instance factory method(for annotation-based configuration).
2. **Dependency Injection:** Spring sets the bean properties and dependencies, either through setter injection, constructor injection, or field injection.
3. **Bean Initialization:** If the bean implements the `InitializingBean` interface or defines a custom initialization method annotated with `@PostConstruct`, Spring invokes the initialization method after the bean has been configured.
4. **Bean is used:** The bean is now fully initialized and is ready to be used by the application.
5. **Bean destroyed:** Spring invokes the destruction method when the bean is no longer needed or the application context is being shut down.
## Bean Lifecycle Hooks
- `@PostConstruct`: It is used to mark a method that should be invoked immediately after a bean has been constructed and all of its dependencies have been injected.
- `@PreDestroy`: It is used to mark a method that should be invoked just before a bean is destroyed by the IoC container. This method is used to perform any necessary cleanup or resource release tasks.
## Scope of Beans
We can use the following Scope annotations at the time of declaring a bean in our program to define the scope of the beans.
**For example:**
```java
@Configuration
public class AppConfig {
    @Bean
    @Scope("singleton") // or @Scope(ConfigurableBeanFactory.SCOPE_SINGLETON)
    public Person personSingleton() {
        return new Person();
    }
}
```

**Scope:** `singleton`
**Declaration:** `@Scope("singleton")`
- Default scope of beans in Spring. 
- Spring creates a single instance of the bean which is shared across the entire Spring container (IoC container). 
- This means all requests for that bean return the same instance, making it suitable for stateless services or shared configurations.
****
**Scope:** `prototype`
**Declaration:** `@Scope("prototype")`
- A new instance of the bean is created each time it is requested. 
- Useful for stateful beans or beans that are not thread-safe, such as those holding user-specific data. 
- Spring does not manage the complete lifecycle of prototype beans, so cleanup is the developer's responsibility.
****
**Scope:** `request`
**Declaration:** `@Scope("request")`
- A new instance of the bean is created for each HTTP request. 
- Only valid in web-aware Spring `ApplicationContexts`. 
- Suitable for beans that need to contain data specific to an individual web request, such as user credentials or request parameters.
****
**Scope:** `websocket`
**Declaration:** `@Scope("websocket")`
- The bean is scoped to the lifecycle of a WebSocket session. 
- Only valid in web-aware Spring `ApplicationContexts`. 
- Used for real-time communication applications, where each WebSocket connection represents a different user session.

> [!Websocket Connection]
> A `WebSocket` connection is a persistent, bidirectional, full-duplex (data can be exchanged simultaneously in both directions) communication channel established over a single TCP connection, typically between a client (like a web browser) and a server. 
> Unlike traditional HTTP requests, which are often unidirectional and require new connections for each request, `WebSockets` allow for continuous, two-way data exchange.

****
**Scope:** `session`
**Declaration:** `@Scope("session")`
- A single instance of the bean is created for each HTTP session. 
- Only valid in web-aware Spring `ApplicationContexts`. 
- Useful for data that must persist across multiple HTTP requests within the same user session, such as user authentication information or a shopping cart.
****
**Scope:** `application`
**Declaration:** `@Scope("application")` or `@Scope("servletContext")` in some versions
- The bean is scoped to the lifecycle of a `ServletContext`. 
- Only valid in web-aware Spring `ApplicationContexts`. 
- Used when you need to share data across all sessions and requests within a web application, but not across the entire application context like singleton. 
- Example: application-wide caches or configuration.

**Notes:**
- **Singleton and prototype** scopes are available in all types of Spring containers.
- **Request, session, application, and `websocket`** scopes are only available when using a web-aware Spring `ApplicationContext`.
- **Custom scopes** can also be defined for special requirements.
