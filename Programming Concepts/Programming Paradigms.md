A programming paradigm is a relatively high-level way to structure and conceptualize the implementation of a computer program. A programming language can be classified as supporting one or more paradigms.
# Object Oriented Programming (OOP)
OOP is conceptualized as a programming paradigm built on the concept of objects. In this approach, real world entities are represented in the code as objects having certain attributes(variables) and methods(functions).
OOP focuses on the objects that developers want to manipulate rather than the logic required to manipulate them. This approach to programming is well-suited for programs that are large, complex and actively updated or maintained.
# Procedural Programming
Procedural programming is a programming paradigm, classified as imperative programming, that involves implementing the behavior of a computer program as procedures that call each other. It revolves around a sequence of instructions given to the computer. These sequences are known as procedures.
The instructions are carried out in a well defined sequence and hence this programming paradigm is considered a **top-down** approach. This approach focuses more on the functions as oppose to the OOP approach, where the focus is on objects rather than the functions.

**Difference Between Procedural Programming and Object-oriented Programming:**

| Procedural Oriented Programming | Object Oriented Programming |
| ---- | ---- |
| Program is divided into small sections, called Functions. | The program is divided into small parts called objects. |
| Follows **top-down** approach. | Follows **bottom-up** approach. |
| No access specifier. | Has access specifiers such as public, private, protected, etc. |
| Adding new data and function is not easy. | Data and functions can easily be added. |
| Doesn't have any way to hide data, so it is less secure. | Provides data-hiding, so it is more secure. |
| Function overloading is not possible. | Function overloading is possible. |
| Inheritance doesn't exist. | Introduces the concept of inheritance. |
| Function is more important than the data. | Data is more important than the function. |
| Uses the concept of **procedure abstraction**. | Uses the concept of **data abstraction**. |
| **Examples:** C, FORTRAN, Pascal, Basic, etc. | **Examples:** C++, JAVA, Python, C#, etc. |
# Functional Programming
**Source article:** https://www.turing.com/kb/introduction-to-functional-programming

Functional programming is **a declarative programming paradigm style where one applies pure functions in sequence to solve complex problems**. Functions take an input value and produce an output value without being affected by the program.
Functional programming mainly focuses on what to solve and uses expressions instead of statements. Functional programming excels mostly at mathematical functions where the values don’t have any correlation and doesn’t make use of concepts like shared state and mutable data used in object-oriented programming.
# Event Driven Programming
- Event-driven programming is a paradigm where a program's execution is determined by external events, such as user actions or system messages. 
- Instead of a linear, predefined sequence of commands, the program's flow is dictated by these events, allowing for dynamic and responsive behavior. 
- This approach is commonly used in GUI applications, web servers, and other systems where real-time responsiveness is crucial.
## Key Concepts
1. **Events:** External occurrences that trigger program actions, like button clicks, mouse movements, or network requests. 
2. **Event Handlers:** Functions or procedures that define the actions taken when a specific event occurs. 
3. **Event Loop:** A mechanism that continuously listens for events and triggers the appropriate event handlers when an event occurs. 
## Advantages of Event-Driven Programming
1. **Responsiveness:** Programs can respond to user input or other events in real-time, creating a more interactive user experience. 
2. **Asynchronous Processing:** Events can be handled asynchronously, allowing the program to continue executing other tasks while waiting for the event to occur. 
3. **Modularity and Scalability:** Components can be designed to handle specific events independently, making the system more modular and easier to scale. 
4. **Efficiency:** By handling events asynchronously, the program can efficiently use system resources. 
## Common Applications
1. **Graphical User Interfaces (GUIs):** Event-driven programming is the foundation of most GUI applications, allowing them to respond to user actions like clicking buttons or typing in text fields. 
2. **Web Servers:** Web servers use event-driven programming to handle incoming client requests efficiently, especially during periods of high traffic. 
3. **Network Applications:** Event-driven programming is suitable for building network applications where real-time responsiveness is important, such as chat applications or online games. 
4. **Microservices:** Events can be used to trigger communication between different microservices in a distributed system. 
# Aspect Oriented Programming (AOP)
- Aspect-Oriented Programming (AOP) is a programming paradigm that emphasizes modularity by allowing the separation of cross-cutting concerns from the core business logic of a program.
- This helps to make code more maintainable and easier to understand by isolating common, reusable routines that can be applied throughout an application. 
## Key Concepts
1. **Cross-cutting concerns:** These are aspects of a program that affect multiple parts of the code, such as logging, transaction management, or security. 
2. **Aspects:** AOP uses "aspects" to encapsulate these cross-cutting concerns, allowing them to be applied to different parts of the application without modifying the original code. 
3. **Join points:** These are points in the program where an aspect can be applied, such as method calls or field accesses. 
4. **Pointcuts:** Pointcuts define where the aspect's code (advice) should be applied. 
5. **Advice:** The code that an aspect executes at a join point, typically before, after, or around a method call. 
6. **Weaving:** The process of combining the aspect's code with the main application code. 
## Benefits of AOP
1. **Increased modularity:** AOP helps to separate cross-cutting concerns from the core business logic, making the code easier to understand and maintain.
2. **Reduced code duplication:** By encapsulating cross-cutting concerns in aspects, AOP reduces the need to duplicate code across multiple parts of the application.
3. **Improved flexibility:** AOP allows you to add new features and behavior to an application without modifying the existing code.
4. **Enhanced maintainability:** AOP can make it easier to debug and modify code by isolating cross-cutting concerns. 
## Examples of Cross-cutting Concerns that AOP can Handle 
1. **Logging:** Logging method calls, parameters, and return values.
2. **Transaction management:** Encapsulating method calls in transactions to ensure data consistency.
3. **Security:** Implementing access controls and authorization checks.
4. **Caching:** Caching frequently accessed data to improve performance.
5. **Input validation:** Validating user input before it's processed. 
## AOP Frameworks
1. **AspectJ:** A widely used AOP framework for Java.
2. **Spring AOP:** A powerful AOP framework integrated with the Spring framework.
3. **Aspect.NET:** An AOP framework for .NET. 