**All implemented interfaces:**
- `Serializable`
- `Cloneable`
- `Iterable<E>`
- `Collection<E>`
- `List<E>`
- `RandomAccess`

**Syntax:**
```java
public class ArrayList<E> 
	extends AbstractList<E>
	implements List<E>, RandomAccess, Cloneable, Serializable
```
**Introduction:**
- `ArrayList` is part of Java's [[Collections Framework]] designed to implement dynamic arrays.
- It is a class found in the `java.util` package.
- It resizes itself as the elements get added or removed. It is a resizable implementation of the `List` interface.
- We do not need to specify the size of the list while creating it.
- It is a little slower than original arrays but it proves to be more useful when the size is not known in advance.
- Since `ArrayList` is part of collections framework, it has better interoperability with other collections. For example, conversion of a list to a `HashSet` is straight-forward.
- With generics, `ArrayList<T>` ensures type safety at compile time.

```text
ArrayList(Class) ---implements---> List(Interface) ---extends---> Collection
```

**Key features of `ArrayList`:**
- **Resizable:** Unlike traditional arrays, `ArrayList` do not require a fixed size to be specified at the time of its creation. They automatically adjust their size as needed.
- **Dynamic Growth:** When the current capacity is reached, the `ArrayList` increases its size by 50% of its old capacity to accommodate new elements.
- **Wrapper Classes:** `ArrayList` can not use primitive data types directly; instead, they require the use of wrapper classes like `Integer`, `Character`, `Douuble`, etc.

**Creating an `ArrayList`:**
To use `ArrayList` in our program, we have to import the `ArrayList` class from `java.util` package.
```java
import java.util.ArrayList;
ArrayList<Type> arrayList = new ArrayList<>();
```
**Additional Features of `ArrayList`:**
- `ArrayList` inherits `AbstractList` class and implements the List interface.
- `ArrayList` in java can be seen as vectors in C++.
- `ArrayList` is not Synchronized. Its equivalent synchronized class in java is Vector.
# Constructors of `ArrayList`
| **Constructor**           | **Description**                                                             |
| ------------------------- | --------------------------------------------------------------------------- |
| `ArrayList()`             | It is used to build an empty array list                                     |
| `ArrayList(Collection c)` | It is used to build an array with the elements from the collection `c`      |
| `ArrayList(int capacity)` | It is used to build an array list with the initial capacity being specified |
# Methods of `ArrayList`
| Method                           | Description                                                                  | Return Type |
| -------------------------------- | ---------------------------------------------------------------------------- | ----------- |
| `add(Object element)`            | Adds an element to the end of the list.                                      | boolean     |
| `add(int index, Object element)` | Adds an element to the specified index of the list                           | boolean     |
| `addAll(Collection c)`           | Adds all elements from a collection to the list.                             | boolean     |
| `clear()`                        | Removes all elements from the list.                                          | void        |
| `clone()`                        | Returns a shallow copy of the list                                           |             |
| `contains(Object element)`       | Checks if an element is present in the list.                                 | boolean     |
| `get(int index)`                 | Returns the element at a specified position.                                 | T           |
| `indexOf(Object element)`        | Returns the index of the first occurrence of an element.                     | int         |
| `isEmpty()`                      | Checks if the list is empty.                                                 | boolean     |
| `remove(Object element)`         | Removes the first occurrence of an element.                                  | boolean/T   |
| `remove(int index)`              | Removes the element at the specified index from the list                     | boolean     |
| `size()`                         | Returns the number of elements in the list.                                  | int         |
| `sort()`                         | Sorts the elements in the list.                                              | void        |
| `toArray()`                      | Returns an array containing all of the elements in the list in correct order |             |
# Operations in `ArrayList`
**Adding elements in `ArrayList`:**
- Creates a bigger-sized memory on heap memory (for example memory of double sized), if the current size of list in insufficient.
- Copies the current memory elements to the new memory.
- The new element is added to the list in the memory.
- Deletes the old memory.

**Some Key Points of `ArrayList` in Java:**
1. `ArrayList` is Underlined data Structure Resizable Array or Growable Array.
2. `ArrayList` Duplicates Are Allowed.
3. Insertion Order is Preserved.
4. Heterogeneous objects are allowed.
5. Null insertion is possible.

**Complexity of java `ArrayList`:**

| Operation                              | Time Complexity | Space Complexity |
| -------------------------------------- | --------------- | ---------------- |
| **Inserting Element in `ArrayList`**   | O(1)            | O(N)             |
| **Removing Element from `ArrayList`**  | O(N)            | O(1)             |
| **Traversing elements in `ArrayList`** | O(N)            | O(N)             |
| **Replacing elements in `ArrayList`**  | O(1)            | O(1)             |
# Advantages of `ArrayList`
- **Dynamic size:** `ArrayList` can dynamically grow and shrink in size, making it easy to add or remove elements as needed.
- **Easy to use:** `ArrayList` is simple to use, making it a popular choice for many Java developers.
- **Fast Access:** `ArrayList` provides fast access to elements, as it is implemented as an array under the hood.
- **Ordered Collection:** `ArrayList` preserves the order of elements, allowing you to access elements in the order they were added.
- **Supports null values:** `ArrayList` can store null values, making it useful in cases where the absence of a value needs to be represented.
# Disadvantages of `ArrayList`
- **Slower than arrays:** `ArrayList` is slower than arras for certain operations such as inserting elements in the middle of the list.
- **Increased memory usage:** `ArrayList` needs more memory than arrays as it needs to maintain its dynamic size and handle resizing.
- **Not thread-safe:** `ArrayList` is not thread safe, meaning multiple threads can access the and modify the list concurrently, leading to potential race conditions and data corruption.
- **Performance degradation:** `ArrayList` performance may degrade as the number of elements in the list increases, especially for operations such as searching for elements or inserting elements in the middle of the list.
# Arrays Vs `ArrayList`
| **Arrays**                                                                                                       | **Array List**                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Once created, the size of the array can not be changed. The size must be specified at the time of instantiation. | These are dynamically resizable. `ArrayList` can grow or shrink as elements are added or removed.                       |
| Arrays can store both primitive as well as object data types.                                                    | `ArrayList` can only store object datatypes. To store primitive types, we need to use their respective wrapper classes. |
| Have limited built-in methods. Operations such as adding or removing require manual implementation.              | Provides a variety of built-in methods from JAVA Collections Framework, such as `add()`, `remove()`, and `clear()`.     |
| Generally provides better performance due to their fixed size.                                                   | Introduces an overhead as they need to be resized which involves creating a new array and copying all the elements.     |
| Can hold null values for object arrays but primitive arrays can not be null. For example, `int` defaults to 0.   | Can contain and identify null elements.                                                                                 |
| Not inherently thread safe.                                                                                      | They are also not synchronized by default. However, synchronization can be added using `Collection.synchronizedList()`. |
**Use arrays when:**
- The size of the data is fixed and known beforehand.
- You need to store primitive types directly.
- Performance is critical.

**Use `ArrayList` when:**
- The size of the data may change dynamically.
- You need built-in methods for adding and removing elements.
- You are working with object types exclusively.
# Multi-Dimensional `ArrayList`
To create a multi-dimensional `ArrayList`, use the following syntax:
```java
ArrayList<ArrayList<T>> list = new ArrayList<>();
```
**For example:**
```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        // Create a 2D ArrayList
        ArrayList<ArrayList<String>> twoDArrayList = new ArrayList<>();

        // Add rows to the 2D ArrayList
        ArrayList<String> row1 = new ArrayList<>();
        row1.add("Value1");
        row1.add("Value2");
        
        ArrayList<String> row2 = new ArrayList<>();
        row2.add("Value3");
        row2.add("Value4");

        // Add rows to the main ArrayList
        twoDArrayList.add(row1);
        twoDArrayList.add(row2);

        // Accessing elements
        System.out.println(twoDArrayList.get(0).get(0)); // Outputs: Value1
    }
}
```
**Looping through multi-dimensional `ArrayList`:**
We can use `for-each` loop to loop through the list.
**For example:**
```java
for (ArrayList<String> row : twoDArrayList) {
    for (String value : row) {
        System.out.println(value);
    }
}
```
# Converting `ArrayList` to `Array`
### Converting 1D `ArrayList` to 1D `Array`
To convert a 1D `ArrayList` to an array, we can use `toArray()` method.
**For example:**
```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> list = new ArrayList<>();
        list.add(10);
        list.add(20);
        list.add(30);

        Integer[] array = list.toArray(new Integer[0]);

        for (int num : array) {
            System.out.print(num + " "); // Output: 10 20 30
        }
    }
}
```
In the above example, the `ArrayList` will be converted to an `Integer[]` array. If we wish to convert the `Integer[]` to `int[]`, we can do so in 2 ways:
1. **Manually copying the elements from `Integer[]` to `int[]`:**
```java
// Convert Integer[] to int[] 
int[] intArray = new int[integerArray.length]; 
for (int i = 0; i < integerArray.length; i++) { 
	intArray[i] = integerArray[i]; // Unboxing from Integer to int 
}
```
2. **Using Stream API:**
You can use `stream()` method to convert the `ArrayList<Integer>` to a stream, then use `mapToInt(Integer::intValue)` to convert the elements to primitive `int`, and finally call `toArray()` to get an `int[]`.
```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        // Create and populate an ArrayList
        ArrayList<Integer> list = new ArrayList<>();
        list.add(10);
        list.add(20);
        list.add(30);

        // Convert ArrayList<Integer> directly to int[]
        int[] intArray = list.stream()
                             .mapToInt(Integer::intValue)
                             .toArray();

        // Print the int array
        for (int num : intArray) {
            System.out.print(num + " "); // Output: 10 20 30
        }
    }
}
```
**Explanation:**
- `stream()`: Converts the `ArrayList` into a stream.
- `mapToInt(Integer::intValue)`: Maps each `Integer` object in the stream to its primitive `int` value.
- `toArray()`: Collects the `IntStream` into an `int[]`.
### Converting 2D `ArrayList` to 2D `Array`
A 2D array requires manual conversion using nested loops.
**For example,**
```java
public class Main {
    public static void main(String[] args) {
        // Create a 2D ArrayList
        ArrayList<ArrayList<Integer>> multiDimList = new ArrayList<>();
        
        ArrayList<Integer> row1 = new ArrayList<>();
        row1.add(1);
        row1.add(2);
        
        ArrayList<Integer> row2 = new ArrayList<>();
        row2.add(3);
        row2.add(4);
        
        multiDimList.add(row1);
        multiDimList.add(row2);

        // Convert to a 2D array
        int[][] array = new int[multiDimList.size()][];
        
        for (int i = 0; i < multiDimList.size(); i++) {
            ArrayList<Integer> row = multiDimList.get(i);
            array[i] = new int[row.size()];
            for (int j = 0; j < row.size(); j++) {
                array[i][j] = row.get(j);
            }
        }

        // Print the array
        for (int[] arr : array) {
            for (int num : arr) {
                System.out.print(num + " ");
            }
            System.out.println();
        }
    }
}
// Output:
// 1 2 
// 3 4
```
**Using Stream API for conversion:**
To convert a 2D `ArrayList` into `int[][]` using the Stream API, use the following steps:
1. Use the `stream()` method on the outer `ArrayList` to create a stream of its elements.
2. Map each inner `ArrayList<Integer>` to an `int[]` using `map` and `mapToInt`.
3. Convert the resulting stream of `int[]` into an array using the `toArray()` method.

**For example,**
```java
import java.util.ArrayList;
import java.util.List;

public class Convert2DArrayList {
    public static void main(String[] args) {
        // Example 2D ArrayList
        List<List<Integer>> arrayList2D = new ArrayList<>();
        arrayList2D.add(List.of(1, 2, 3));
        arrayList2D.add(List.of(4, 5, 6));
        arrayList2D.add(List.of(7, 8, 9));

        // Conversion to int[][]
        int[][] intArray = arrayList2D.stream()
                .map(innerList -> innerList.stream().mapToInt(Integer::intValue).toArray())
                .toArray(int[][]::new);

        // Printing the result
        for (int[] row : intArray) {
            for (int num : row) {
                System.out.print(num + " ");
            }
            System.out.println();
        }
    }
}
```
**Explanation:**
1. **Outer stream:** The outer `stream()` processes each inner list in the 2D `ArrayList`
2. **Inner Mapping:** For each inner list, `mapToInt(Integer::intValue)` converts the list of Integers into a primitive `int[]`.
3. **Final Conversion:** The `toArray(int[][]::new)` collects all `int[]` arrays into a 2D primitive array(`int[][]`).