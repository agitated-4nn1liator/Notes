- A short block of code which takes in parameters and returns a value.
- They are like methods but do not require any explicit names and can be implemented right in the body of the method.
- **Syntax:** `Comparator<ClassName> comparator = Comparator.comparing(o -> o.property)`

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

> Instead of expressions, you can also include an entire block of code for more complex structures.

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
