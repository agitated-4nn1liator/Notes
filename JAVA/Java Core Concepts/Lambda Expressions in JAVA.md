- A short block of code which takes in parameters and returns a value.
- They are like methods but do not require any explicit names and can be implemented right in the body of the method.

**For example:**
```java
Comparator<Student> comparator = Comparator.comparing(o -> o.age);
Collections.sort(students, comparator);
```
# Syntax
The simplest lambda expression contains a single parameter and an expression.
`parameter -> expression`

To use more than one parameters, wrap them in parentheses:
`(parameter1, parameter2) -> expression`

Instead of expressions, you can also include an entire block of code for more complex structures.
`(parameter1, parameter2) -> {code block}`

**For example:**
```java
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(5);
    numbers.add(9);
    numbers.add(8);
    numbers.add(1);
    numbers.forEach( (n) -> { System.out.println(n); } );
  }
}
```

>[!Note]
>Lambdas can have zero parameters, single parameter or multiple parameters.
# Use Cases
## Simplifying Runnable / Threads
Instead of creating a full anonymous class, we can use:
```java
Thread t = new Thread(() -> System.out.println("Thread is running"));
t.start();
```
This works because, the Thread class implements the `Runnable` interface and expects us to define the `run()` method implementation. The above lambda expression successfully does that.
## Custom Sorting With Comparator
```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

// Sort in reverse alphabetical order
Collections.sort(names, (a, b) -> b.compareTo(a));
```
## Using Lambdas With Java [[Streams API]]
One of the most powerful use cases. Lambdas let you write readable and concise data processing code.

**For example;**
```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

// Filter and print names that start with "A"
names.stream()
     .filter(name -> name.startsWith("A"))
     .forEach(name -> System.out.println(name));
```
## Event Handling
```java
button.setOnAction(e -> System.out.println("Button clicked"));
```
