**Source:** https://www.geeksforgeeks.org/functional-interfaces-java/
****
In java, a functional interface is an interface that contains only one abstract method, allowing it to be used with lambda expressions and method references.
## Key Characteristics
- **Single Abstract Method(SAM):** A functional interface must have only one abstract method.
- **Default and Static methods:** Functional interfaces can have multiple default and static methods, in addition to a single abstract method.
- `@FunctionalInterface` **Annotation:** While not mandatory, `@FunctionalInterface` annotation can be used to indicate that an interface is meant to be a functional interface allowing the compiler to catch errors if the interface doesn't conform to the rules.

**Examples:**
- `Runnable` from `java.lang` package. It only contains `run()` method.
- `Consumer`, `Supplier`, `Function`, and `Predicate` from `java.util.Function` package
- `Comparable` interface only contains `compareTo()` method.
- `ActionListener` interface only contains the `actionPerformed()` method.
- `Callable` interface only contains the `call()` method.
## Usage
- **Lambda Expressions:** Lambda expressions can be used to provide implementations for the single abstract method of a functional interface.
- **Method References:** Method references can also be used to implement functional interfaces.
- **JAVA 8 Streams API:** Functional interfaces are extensively used in JAVA 8 streams API.

**For Example:**
```java
public class functionalInterfaceExample {
  public static void main(String[] args) {
    new Thread(() -> System.out.println("Thread created")).start();
  }
}

//Output: Thread created
```
