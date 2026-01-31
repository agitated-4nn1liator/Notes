[Wiki Article](https://en.wikipedia.org/wiki/Software_design_pattern)

- Software design patterns are proven solutions to common problems in software design, categorized primarily into creational, structural and behavioral patterns.
# Categories Of Software Design Patterns
## Creational Patterns
- These patterns deal with object creation mechanisms, trying to create an object in a way that is decoupled from the system.
- They abstract the instantiation process to make the system more flexible in how objects are created and represented.
- It is used when the creation process is complex and should be hidden, or may change in the future.

**Common Creational Patterns:**
- **Singleton:** Ensures that a class has only one instance and provides a global access point.
- **Factory Method:** Lets subclasses decide which class to instantiate.
- **Abstract Factory:** Provides an interface for creating families of related or dependent objects.
- **Builder:** Separates object construction from its representation (often used for complex objects).
- **Prototype:** Creates a new object by copying an existing object.
## Structural Patterns
- These patterns deal with object composition - how classes and objects can be combined to form a larger structure.
- They help ensure that if one part of the system changes, the overall design doesn't get disrupted.
- It is used when you need to compose objects or classes in a flexible and efficient way.

**Common Structural Patterns:**
- **Decorator:** Adds behavior to objects dynamically without altering their structure.
- **Adapter:** Bridges the gap between incompatible objects.
- **Facade:** Hides the complexity of a subsystem by providing a unified interface.
- **[[Proxy Design Pattern]]:** Represents another object to control access to it.
- **Composite:** Allows treating individual objects and composition of objects uniformly.
- **Bridge:** Separates abstraction from implementation so they can vary independently.
- **Flyweight:** Reduces memory use by sharing common parts of the object.
## Behavioral Patterns
- These patterns focus on communication between objects - how they interact, how they delegate responsibilities and how they behave over time.
- It is used when you want to control how objects communicate or alter behavior dynamically.

**Common Behavioral Patterns:**
- **Strategy:** Allows selecting an algorithm's behavior at runtime.
- **Observer:** Defines a subscription mechanism to notify multiple objects of changes.
- **Command:** Encapsulates a request as an object.
- **Mediator:** Centralizes communication between classes to reduce dependency.
- **State:** Allows an object to change its behavior when its internal state changes.
- **Chain of Responsibility:** Passes a request along a chain of handlers until it is handled.
- **Template Method:** Defines the skeleton of an algorithm but lets subclasses override steps.
- **Iterator:** Provides a way to access elements of an object sequentially.
- **Memento:** Captures and restores an object's internal state.
# Overview Of Widely Used Patterns
## Strategy Pattern (Behavioral)
- Encapsulates interchangeable algorithms or strategies within a family and lets clients switch them out at runtime..
- It is used when you want to allow an object to change its behavior dynamically, such as sorting data in different ways.
- **For example,** payment processing in an ecommerce system can use different payment strategies (credit card, PayPal, wallet), all implementing the same interface but with different logic.
## Decorator Pattern (Structural)
- Dynamically adds new responsibilities or behaviors to objects without modifying their structure.
- It is used when you want to enhance individual objects without changing the class code, avoiding an explosion of subclasses.
- **For example,** adding visual effects or features to GUI components (like scrollbars or borders) at runtime, or adding logging, validation, or caching to an object.
## Singleton Pattern (Creational)
- Ensures a class has only one instance and provides a global point of access to it.
- It is useful for logging, configuration managers, or connection pools where a single shared resource is required.
## Factory Method Pattern (Creational)
- It defines an interface for object creation, but lets subclasses decide which class to instantiate.
- It is used when the exact type of the object is decided by the user's action or at runtime, such as document or report generators in different formats.
## Observer Pattern (Behavioral)
- Establishes a one-to-many dependency, where a change in one object (the subject) notifies and updates all dependent objects (observers).
- It is used in event-driven systems such as UI frameworks or stock price monitoring.
## Facade Pattern (Structural)
- Provides a simplified, unified interface to a complex subsystem.
- It is used when you want to hide complex logic or interactions behind an easy-to-use API, common in libraries or toolkits.
## Adapter Pattern (Structural)
- Allows objects with incompatible interfaces to work together by converting one interface into another.
- It is used in integrating legacy code or different third-party libraries that use dissimilar APIs.
