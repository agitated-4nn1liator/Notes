- It is a mutable sequence of characters that allows for an efficient manipulation of strings in java.
- The initial capacity of the `StringBuffer` can be specified when it is created, or it can be set later by `ensureCapacity()` method.

**Key features:**
- **Mutability:** `StringBuffer` objects can be altered after they are created, without creating a new object. You can append, insert, delete, and modify characters within the buffer.
- **Thread Safety:** The methods of `StringBuffer` are synchronized, making them thread safe. This means multiple threads can safely access a `StringBuffer` object without causing data inconsistencies.
- **Dynamic Capacity:** It has the default initial capacity of 16 characters. When the characters exceed the initial capacity, the capacity can increase as needed using the formula:
`new capacity = (old capacity * 2) + 2`

**Important Notes:**
- In java, `StringBuffer` class inherits from `Object` class.
- `Serializable`, `Appendapble`, and `CharSequence` are all the interfaces that are implemented by the `StringBuffer` class.
- `StringBuffer` are safe for use by multiple threads since the methods of the `StringBuffer` can be synchronized.
- 
# Constructors of `StringBuffer`
| **Constructor**            | **Description**                                                                                                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `StringBuffer()`           | It reserves room for 16 characters without reallocation.                                                                                                                     |
| `StringBuffer(int size)`   | It takes the integer argument for explicitly setting the initial capacity of the `StringBuffer`.                                                                             |
| `StringBuffer(String str)` | It accepts the string as an argument and sets the initial content of the `StringBuffer` as that of the string and reserves room for 16 more characters without reallocation. |
# Methods of `StringBuffer`
| **Methods**                               | **Actions**                                                                        |
| ----------------------------------------- | ---------------------------------------------------------------------------------- |
| `append(String str)`                      | Used to add text at the end of the existing text.                                  |
| `length()`                                | Returns the length of the `StringBuilder`.                                         |
| `capacity()`                              | Returns the total capacity of the `StringBuilder`.                                 |
| `charAt()`                                | It returns the character value at the specified index in the sequence.             |
| `delete(int start, int end)`              | Removes character from the sequence between the specified start and end indices.   |
| `deleteCharAt(int index)`                 | Deletes the character specified by the index.                                      |
| `ensureCapacity(int minimumCapacity)`     | Ensures the capacity of the `StringBuffer` is at least equal to the given minimum. |
| `insert(int offset, String str)`          | Inserts string at the specified index.                                             |
| `reverse()`                               | Reverses the character sequence in the `StringBuffer`.                             |
| `replace(int start, int end, String str)` | Replaces the substring from start index to end index with the specified string.    |
# String, String Builder and String Buffer
| **String**                             | **StringBuilder**                                              | **StringBuffer**                                    |
| -------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------- |
| Immutable                              | Mutable                                                        | Mutable                                             |
| Thread safe, since they are immutable  | Not thread safe, not synchronized                              | Thread safe, synchronization                        |
| High memory efficiency                 | Efficient memory efficiency                                    | Low memory efficiency                               |
| High performance, No synchronization   | High performance, No synchronization                           | Low performance, due to sunchronization             |
| Used when we want immutability         | Used when we want mutability but thread safety is not required | Used when we want both mutability and thread safety |
| Stored in the [[String Constant Pool]] | Stored on the heap memory                                      | Stored on the heap memory                           |
```java
StringBuffer sb = new StringBuffer("Hello");
sb.append(" world!");
System.out.println(sb);

sb.reverse();
System.out.println(sb);
```
The output of the above code will be:
```shell
Hello world!
!dlrow olleH
```
