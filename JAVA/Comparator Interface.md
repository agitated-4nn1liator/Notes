- Used to order objects of user-defined classes.

`Interface Comparator<T>`
T - the type of objects that may be compared by this comparator
It is a [[Functional Interface]] and can therefore be used as the assignment target for a lambda expression or a method reference.
**Definition:**
```java
@FunctionalInterface
public interface Comparator<T>
```
- Used to order objects of an arbitrary class.
- Not to be confused with [[Comparable Interface in JAVA]] which is implemented by the class to be sorted.
- It is implemented in a separate class.

**Syntax:**
``` java
class MyComparator implements Comparator<MyClass> {
  @Override public int compare(MyClass a, MyClass b)
  {
    // Compare logic
    ...
    return result;
  }
}
```
It has a `.compare()` method which returns an `int` value based on whether two instances of `MyClass` can be sorted.
- *positive value:* first object instance > second object instance
- *zero:* first object instance = second object instance
- *negative value:* first object instance < second object instance

>A `Comparator` class can be passed as an argument to methods such as `Arrays.sort()` and `Collections.sort()` to specify the sort order, potentially overriding the natural sort order defined by the class’s own `.compareTo()` method.
# Example Implementation
```java
import java.util.Arrays;
import java.util.Comparator;

class Employee {
  public String firstName;
  public String lastName;

  Employee(String firstName, String lastName) {
    this.firstName = firstName;
    this.lastName = lastName;
  }

  public String toString() {
    return "( " + lastName + ", " + firstName + " )";
  }
}

class EmployeeSort implements Comparator<Employee> {
  @Override
  public int compare(Employee e1, Employee e2) {
    if(e1.lastName.compareTo(e2.lastName) != 0) {
      return e1.lastName.compareTo(e2.lastName);
    }
    else {
      return e1.firstName.compareTo(e2.firstName);
    }
  }
}

public class comparatorInterfaceExample {
  public static void main(String[] args) {
    Employee[] employee = new Employee[5];

    employee[0] = new Employee("Kirk","Douglas");
    employee[1] = new Employee("Mel","Brooks");
    employee[2] = new Employee("Jane","Fonda");
    employee[3] = new Employee("Henry","Fonda");
    employee[4] = new Employee("Michael","Douglas");

    Arrays.sort(employee, new EmployeeSort());

    for(int i = 0; i < 5; i++) {
      System.out.println(employee[i]);
    }
  }
}
```
# Differences between Comparable and Comparator Interfaces

| **Feature**                | **Comparable**                                             | **Comparator**                                                                        |
| -------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Sorting Sequence**       | Provides a single sorting sequence.                        | Provides multiple sorting sequences.                                                  |
| **Modification of Class**  | Modifies the original class by implementing the interface. | Does not modify the original class; sorting logic is separate.                        |
| **Sorting Method**         | Uses the `compareTo()` method.                             | Uses the `compare()` method.                                                          |
| **Sorting Order**          | Sorts data according to the natural or default ordering.   | Sorts data according to a customized ordering (total ordering).                       |
| **Package**                | Part of the `java.lang` package.                           | Part of the `java.util` package.                                                      |
| **Sorting Flexibility**    | Limited to a fixed sorting logic tied to the class.        | Offers flexible sorting logic that can be changed or reused across different classes. |
| **Multi-Criteria Sorting** | Not supported; only single-field comparisons are possible. | Supports sorting by multiple fields.                                                  |
**Comparable** is used when you want to define a natural order for objects of a class, such as sorting students by age. It requires the class to implement the `compareTo()` method, which means the sorting logic is embedded within the class itself.

**Comparator**, on the other hand, allows for custom sorting without modifying the original class. It is useful for sorting objects based on multiple criteria or different fields, such as sorting students by name and then by age.
## Total and natural ordering:
- **Total Ordering** is a mathematical concept that ensures every pair of elements in a set can be compared. It is a requirement for sorting algorithms and is not limited to any specific data type.
- **Natural Ordering** is a specific type of total ordering that is commonly accepted or intuitive for certain data types. It is often used when implementing the `Comparable` interface in Java to define how objects of a class should be sorted by default.
### Example Use Cases
- **Total Ordering Example**: Sorting a list of `BigDecimal` objects. Even though there isn't a "natural" order for `BigDecimal` in the same way as integers, you can still define a total order for them (e.g., based on their numerical value).
- **Natural Ordering Example**: Sorting a list of `String` objects alphabetically. This is considered the natural ordering for strings because it is the most intuitive and commonly used order.

**Example for multiple sorting order using `Comparator`:**
```java
import java.util.*;

class Employee {
    String name;
    int age;

    // Constructor
    public Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
      return name;
    }

    public int getAge() {
      return age;
    }

    @Override
    public String toString() {
        return "Employee{name='" + name + "', age=" + age + "}";
    }
}

public class multiLevelComparator {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("Alice", 30));
        employees.add(new Employee("Bob", 25));
        employees.add(new Employee("Alice", 25));
        employees.add(new Employee("Charlie", 35));

        // Multi-level Comparator: Sort by name, then by age
        Comparator<Employee> multiLevelComparator = Comparator
                .comparing(Employee::getName)
                .thenComparing(Employee::getAge);

        // Sort the list using the comparator
        employees.sort(multiLevelComparator);

        // Print the sorted list
        for (Employee employee : employees) {
            System.out.println(employee);
        }
    }
}
```
# Methods in Comparator Interface
`int compare(T o1, T o2)`
- Compares 2 objects for order
- `o1, o2` -> first and second objects for comparison respectively
- Returns a negative integer if `o1` is less than `o2`
- Returns 0 if both `o1` and `o2` are equal
- Returns a positive integer if `o1` is greater than `o2`
- It is the abstract method that must be implemented when using the comparator interface

**For example,**
```java
Comparator<Integer> comparator = (a, b) -> a - b;
System.out.println(comparator.compare(5, 3)); // Output: 2
System.out.println(comparator.compare(3, 3)); // Output: 0
System.out.println(comparator.compare(2, 5)); // Output: -3

```
****
`Comparator<T> comparing(Function<? super T, ? extends U> keyExtractor)`
- Creates a comparator that compare objects based on a key extracted by the provided function.
- `keyExtractor`: Parameter - a function that extracts a comparable sort key from an object.
- It returns `Comparator<T>`.
- It simplifies creating comparators based on specific fields of an object.

**For example,**
```java
List<String> names = Arrays.asList("John", "Alice", "Bob");
names.sort(Comparator.comparing(String::length));
System.out.println(names); // Output: [Bob, John, Alice
```
****
`Comparator<T> comparingInt(ToIntFunction<? super T> keyExtractor)`
- Creates a comparator that compares objects based on an integer key extracted by the provided function.
- **Parameter:** `keyExtractor` -> a function that extracts an integer sort key from an object.
- It returns a `Comparator<T>`.
- It is an optimized method for comparing integer fields.

**For example,**
```java
List<String> names = Arrays.asList("John", "Alice", "Bob");
names.sort(Comparator.comparingInt(String::length));
System.out.println(names); // Output: [Bob, John, Alice]
```
****
`boolean equals(Object obj)`
- Checks if this comparator is equal to another object.
- **Parameter:** `obj` -> the reference object to compare with.
- Returns true if the specified is also a comparator and imposes the same ordering as this comparator.
- It is used to verify equality between the comparators.

**For example,**
```java
Comparator<Integer> c1 = Comparator.naturalOrder();
Comparator<Integer> c2 = Comparator.naturalOrder();
System.out.println(c1.equals(c2)); // Output: true
```
****
`Comparator<T> naturalOrder()`
- Returns a comparator that uses the natural ordering of objects.
- It requires objects to implement `Comparable`.
- It is useful for sorting objects in their default order.

**For example,**
```java
List<Integer> numbers = Arrays.asList(3, 1, 4);
numbers.sort(Comparator.naturalOrder());
System.out.println(numbers); // Output: [1, 3, 4]
```
****
`Comparator<T> nullsFirst(Comparator<? super T> comparator)`
- Returns a comparator that considers null values less than non-null values.
- **Parameter:** `comparator` -> a comparator for non-null values (can be null).
- It handles null values gracefully while sorting.

**For example,**
```java
List<String> names = Arrays.asList("Alice", null, "Bob");
names.sort(Comparator.nullsFirst(Comparator.naturalOrder()));
System.out.println(names); // Output: [null, Alice, Bob]
```
****
`Comparator<T> nullsLast(Comparator<? super T> comparator)`
- Returns a comparator that considers null values greater than non-null values.
- **Parameter:** `comparator` -> a comparator for non-null values (can be null).
- It is similar to `nullsFirst()`, but places nulls at the end.

**For example,**
```java
List<String> names = Arrays.asList("Alice", null, "Bob");
names.sort(Comparator.nullsLast(Comparator.naturalOrder()));
System.out.println(names); // Output: [Alice, Bob, null]
```
****
`Comparator<T> reveresed()`
- Returns a comparator that reverses the order imposed by the current comparator.
- It is used to invert the sorting order of an existing comparator.

**For example,**
```java
List<Integer> numbers = Arrays.asList(3, 1, 4);
numbers.sort(Comparator.naturalOrder().reversed());
System.out.println(numbers); // Output: [4, 3, 1]
```
****
`Comparator<T> reverseOrder()`
- Returns a comparator that imposes the reverse of natural ordering.
- It is used to reverse the natural ordering without requiring an existing comparator.

**For example,**
```java
List<Integer> numbers = Arrays.asList(3, 1, 4);
numbers.sort(Comparator.reverseOrder());
System.out.println(numbers); // Output: [4, 3, 1]
```
****
`Comparator<T> thenComparing(Comparator<? super T> other)`
- Combines this comparator with another to create a lexicographic-order comparison.
- **Parameter:** `other` -> The secondary comparator to be used when this comparator considers two elements to be equal.
- It enables multi-level sorting by chaining comparators.

**For example,**
```java
class Employee {
    String name;
    int age;

    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return name + " (" + age + ")";
    }
}

List<Employee> employees = Arrays.asList(
    new Employee("Alice", 30),
    new Employee("Bob", 25),
    new Employee("Alice", 25)
);

employees.sort(
    Comparator.comparing(Employee::name)
              .thenComparing(Employee::age)
);

System.out.println(employees);
// Output: [Alice (25), Alice (30), Bob (25)]
```
****
`Comparator<T> thenComparingInt(ToIntFunction<? super T> keyExtractor)`
- Combines this comparator with another based on an integer key extractor for secondary comparison.
- **Parameter:** `keyExtractor` -> a function to extract an integer sort key from an object.
- It is an optimized method for multi-level sorting with integer keys.

**For example,**
```java
employees.sort(
    Comparator.comparing(Employee::name)
              .thenComparingInt(Employee::age)
);
System.out.println(employees);
// Output: [Alice (25), Alice (30), Bob (25)]
```

>[!Note]
>**Sorting a 2D array:**
>`Arrays.sort(arr, Comparator.comparingDouble(o -> o[colToBeSorted]);`

