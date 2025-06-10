**Definition:**
It is a programming technique where an object or function receives the objects or functions it requires, rather than creating them internally.

**Purpose:**
To separate the concerns of constructing objects and using them, leading to *loosely coupled programs*.
> [!Loosely Coupled Programs]
> Loose coupling is a design pattern in software engineering.
> It involves reducing the interdependencies between components and the system.
> In a loosely coupled system, each component is designed to operate independently of the others, with minimal reliance on shared resources and communication protocols.

**Benefits:**
* It makes implicit dependencies explicit.
* It helps in supporting different configurations.
* It keeps code in line with the *dependency inversion principle*.

>[! Dependency inversion Principle]
>The dependency inversion principle is a design principle that states that high-level modules should depend on abstractions rather than concrete implementations. 
>This helps decouple the high-level and low-level modules, making it easier to change the low-level ones without affecting the high-level ones.

* Dependency injection is a programming technique that helps to decouple objects from their dependencies, making the code more modular, maintainable and reusable.
* It provides an object with resources it needs to function, rather than having the object create those resources itself.
* This ensures that objects are independent of how their dependencies are created and managed, allowing for more flexibility and testability.

# Key Concepts
1. **Services:** These are classes that provide functionality that other classes (such as *clients*) can use.
2. **Clients:** These are classes that use services to perform specific tasks.
3. **Interfaces:** These define the contracts that services must adhere to, allowing clients to interact with them without knowing the specific implementation details.
4. **Injectors:** These are responsible for providing the dependencies required by a client. They can be implemented using frameworks or custom code.
# Types of Dependency Injection
## Constructor Injection
This involves providing dependencies as arguments to class's constructor during object instantiation. This approach is transparent and well-defined, promoting loose coupling and enhancing testability and code readability.
## Setter Injection
This involves injecting dependencies through setter methods within a class. This technique is  more flexible and can be used for gradual adoption, especially in *legacy codebases*.
>[!Legacy Codebase]
>A legacy codebase is an existing codebase that was written some time ago and is still in use today.
>It may have been written by developers who are no longer part of the team or even by an entirely different organization.

# Advantages
1. **Loose Coupling:** Dependency injection helps to decouple objects from their dependencies, making it easier to change or replace dependencies without affecting the core functionalities of the class.
2. **Improved testability:** Mock dependencies can be easily injected during unit testing, ensuring that each component is tested independently of external dependencies.
3. **Enhanced code readability:** Dependencies are explicitly declared within the constructors or setter methods, making it easier for developers to understand the class's required dependencies.
4. **Increased Flexibility:** Dependency injection allows for more flexibility in how dependencies are managed and provides a clear separation of concerns between objects.
# Disadvantages
1. **Refactoring Requirements:** Existing code might need to be modified to accept dependencies through constructors or setter methods, which can be time-consuming.
2. **Constructor Overload:** Classes with numerous dependencies can lead to lengthy and cumbersome constructors, impacting readability.

**Real World Example:**
Consider a `Client` class that uses a `Service` to perform some task. Without dependency injection, the `Client` class might create the `Service` object itself, which can lead to tight coupling and make it difficult to test or change the `Service` implementation. With dependency injection, the `Client` class would receive the `Service` object from an injector, allowing it to use the service without knowing how it was created. This decouples the `Client` from the `Service` and makes it easier to test and maintain the code.
# How Dependency Injection helps in loosely coupled programs?
Dependency Injection helps in loosely coupled programs by providing a mechanism to decouple objects from their dependencies, making the system more modular, flexible and maintainable. 
1. **Decoupling Object Creation:** Dependency Injection separates the creation of objects from their usage. Instead of an object creating its own dependencies, it receives them from an external entity (injector). This decouples the object form the specific implementation details of its dependencies.
2. **Abstraction:** Dependency Injection promotes abstraction by allowing objects to depend on interfaces or abstract classes rather than concrete implementations. This makes it easier to switch between different implementations without affecting the dependent objects.
3. **Inversion of Control:** Dependency injection implements the Inversion of Control (IoC) principle, where the control of object creation and management is inverted. The injector is responsible for creating and managing dependencies, rather than the object themselves. This reduces the coupling between the objects and their dependencies.
4. **Testability:** Dependency Injection enhances testability by allowing dependencies to be easily mocked or stubbed. This makes it easier to test objects in isolation without affecting the rest of the system.
5. **Flexibility:** Dependency Injection enables more flexibility in the system by allowing different implementations of dependencies to be easily swapped in and out. This makes it easier to adapt to changing requirements or to integrate with different components.
6. **reduced Interdependencies:** Dependency Injection reduces interdependencies between objects by decoupling them from specific implementations. This makes it easier to change or replace without affecting the rest of the system.