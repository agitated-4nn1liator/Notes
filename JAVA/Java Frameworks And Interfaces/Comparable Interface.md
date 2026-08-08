- The `Comparable` interface in java is used to define the natural ordering of objects for a user-defined class. It defines how a class is to be sorted.
- This interface is part of the JAVA [[Collections Framework]] and allow classes to specify how their instances should be sorted.
- It is part of the `java.lang` package.
- It provides a `compareTo()` method to compare instances of the class.
- It is particularly useful for sorting arrays or lists of custom objects.

**Declaration of Comparable Interface and `compareTo()`:**
```java
public interface Comparable<T> {
	int compareTo(T obj);
}
```
- It compares the current object with the specified object.
- It returns :
	- Negative, if the current object < specified object
	- 0, if the current object = specified object
	- Positive, if the current object is > specified object

**Syntax for implementing the comparable interface:**
```java
class MyClass implements Comparable<MyClass> {
  // Class body.
  ...
  @Override public int compareTo(MyClass value)
  {
      // Comparison Logic
      ...
      return result;
  }
}
```
In the overridden method, the comparison logic should be consistent with the equals method  (i.e., if `compareTo` returns `0`, equals should return true).

|Return Value|Meaning|
|---|---|
|`>= 1`|this instance > passed instance|
|`0`|this instance = passed instance|
|`<= -1`|this instance < passed instance|
> The `compareTo()` method determines how items are sorted by methods such as `Arrays.sort()` or `Colections.sort()`.

# Key Features of the Comparable Interface
## `compareTo()` Method
- The interface contains a single method, `compareTo()`, which compares the current object with another object of the same type.
- It returns an integer value.
- If any class is implementing the comparable interface, it must override the `compareTo()` method and provide a comparison logic.
- Instances of the class implementing the comparable interface can be sorted using various methods in java, such as `Collections.sort()` and `Arrays.sort()`.
- The `compareTo()` method enables easy sorting of objects in arrays, lists, and other collections, making it an essential tool in the Java Collections Framework for dealing with custom data types.
## Total Ordering
- The `compareTo()` method must satisfy certain conditions when implementing a total ordering in a class.
- A total ordering means that every pair of objects in a class can be compared to one another, and the comparison results must be consistent in a certain way.

These conditions are as follows:
**Symmetry:**
- This property ensures that the comparison between two objects is "reversible".
- If `x.compareTo(y)` returns a negative value (indicating `x < y`), then `y.compareTo(x)` should return a positive value (indicating `y > x`).
- Similarly, if `x.compareTo(y)` returns a positive value (indicating `x > y`), then `y.compareTo(x)` should return a negative value (indicating `y < x`).
- If the comparison results in zero (`x.compareTo(y) == 0`), then `y.compareTo(x)` should also return zero, indicating that both objects are considered equal.
- This ensures that comparisons are logically consistent, and no contradictory results arise when comparing objects.

**Transitivity:**
- If `x.compareTo(y)` is negative and `y.compareTo(z)` is also negative, then `x.compareTo(z)` must also be negative.
- This ensures that the comparisons follow a consistent and predictable pattern.

**Consistency with equals:**
- If `x.compareTo(y)` returns zero (i.e., `x` is considered equal to `y`), then calling `x.equals(y)` should return `true`.
- This maintains logical consistency between the `compareTo()` and `equals()` methods. However, if `x.compareTo(y)` returns a non-zero value, it does not necessarily imply that `x.equals(y)` will return `false`, but it should indicate that the two objects are not equal.

**Reflexivity:**
A class should ensure that any object `x` should always be "equal" to itself when compared, meaning `x.compareTo(x)` should always return `0`. This enforces a valid self-comparison.
# Advantages
- **Integration with Java's Sorting Algorithms**: Allows seamless use of built-in sorting methods.
- **Intuitive Natural Ordering**: Makes it clear how objects of a class should be ordered by default.
# Limitations
**Single Sorting Criterion**: The `Comparable` interface only supports one natural ordering. For multiple sorting criteria, use the `Comparator` interface instead.
# Example Implementation
```java
import java.lang.Comparable;
import java.util.Arrays;

class Employee implements Comparable<Employee> {
  public String lastName;
  public String firstName;

  Employee(String lastName, String firstName) {
    this.lastName = lastName;
    this.firstName = firstName;
  }
  
  public String toString() {
    return "( " + lastName + ", " + firstName + " )";
  }
  
  @Override
  public int compareTo(Employee value) {
    if((this.lastName.compareTo(value.lastName)) != 0) {
      return this.lastName.compareTo(value.lastName);
    }
    else {
      return this.firstName.compareTo(value.firstName);
    }
  }
}

public class comparableInterfaceExample {
  public static void main(String[] args) {
    Employee[] employee = new Employee[5];
    employee[0] = new Employee("Kirk","Douglas");
    employee[1] = new Employee("Mel","Brooks");
    employee[2] = new Employee("Jane","Fonda");
    employee[3] = new Employee("Henry","Fonda");
    employee[4] = new Employee("Michael","Douglas");
    
    Arrays.sort(employee);
    for(int i = 0; i < 5; i++) {
      System.out.println(employee[i]);
    }
  }
}
```
