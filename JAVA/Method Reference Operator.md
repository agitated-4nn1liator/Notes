`::` is the methods reference operator in java.
- It is used to create a reference to a method or a constructor making the code more concise.
- They are not used to directly invoke the method, rather they are used to pass the method as a reference, for example, in functional programming with lambdas.

### Benefits of using method references:
- **Improved Readability:** Method references simplify code by removing boilerplate syntaxes.
- **Reusability:** Existing methods can be directly reused, enhancing modularity.
- **Functional Programming Support:** They work seamlessly with functional interfaces and lambdas.
### Function as a Variable
- In JAVA 8, we can use methods as if they were objects or primitive values, and we can treat them as a variable.

**For example:**
```java
import java.util.function.*;;

public class functionAsAVariable {
  public static void main(String[] args) {
    Function<Integer, Integer> getSquare = i -> i * i;
    System.out.println(getSquare.apply(5));
  }
}

// output: 25
```
### Generic Syntax for Method References
| **Syntax**                                  | **Aspect**                                |
| ------------------------------------------- | ----------------------------------------- |
| `Object::methodName`                        | Refer to a method in an object            |
| `list.forEach(s -> System.out.println(s));` | Prints all element in a list              |
| `list.forEach(System.out::println);`        | Shorthand to print each element in a list |
# Types of Method References
## 1. Static Method Reference
**Syntax:**
```java
//Lambda expression
(args) -> Class.staticMethod(args);

// Method reference
Class::staticMethod;
```
## 2. Instance Method Reference of a Particular Object
**Syntax:**
```java
// Lambda expression
(args) -> obj.instanceMethod(args);

// Method reference
obj::instanceMethod;
```
## 3. Instance Method Reference of an Arbitrary Object of a Particular Type
```java
// Lambda expression 
(obj, args) -> obj.instanceMethod(args);

// Method reference
ObjectType::insatnceMethod;
```
## 4. Constructor Reference
```java
// Lambda expression
(args) -> new ClassName(args);

// Method reference
ClassName::new;
```
# Common Use Cases
- **Iterating over collections:** Simplifying operations like printing or processing elements.
- **Stream API operations:** Enhancing readability in filtering, mapping and reducing operations.
- **Custom Utilities:** Using pre-defined methods for frequently used tasks like sorting and comparisons.