- JAVA Collections Framework(JCF) is a comprehensive set of classes and interfaces that provide a unified architecture for representing and manipulating collections in java.
- In java, collection refers to any group of objects that are represented as a single unit.
- In java, the Collection interface (`java.util.Collection`) and the Map interface (`java.util.Map`) are the 2 main root interfaces of java collection classes.

**Framework:**
- In java, a framework is a set of classes and interfaces which provide a ready-made architecture.

**Need for Collections Framework in java:**
- Before the Collections framework, the standard method to group objects or collections in java was to use Arrays, Vectors, or `Hashtables`.
- There was no common interface for all these collections.
- Though the main aim of the collection remained same, their implementation was defined independently and had no correlation among them.
- Another drawback was that most of the vector methods are final, meaning we can not extend the vector class to implement a similar kind of collection.
- Hence, Collections framework was introduced in JDK 1.2, after which both legacy vectors and `Hashtables` were modified to conform to the Collections Framework.

**Advantages of Collections Framework:**
- *Consistent API:* The API has a basic set of interfaces like `Collection`, `Set`, `List`, or `Map`. All the classes(`ArrayList`, `LinkedList`, `Vector`, etc.) that implement these interfaces have some common set of methods maintaining consistency.
- *Reduces Programming effort:* The programmer doesn't need to worry about the design of the Collection but rather he can focus on their use in the program, successfully implementing abstraction, a basic concept of Object-oriented programming.
- *Increases program speed and quality:* It improves the performance of the program by providing the best implementation of the data structures and algorithms.
- *Extensibility:* Developers can easily extend or adapt the existing collections to meet specific needs.
- *Generics:* The framework supports the use of generics which prevents runtime errors related to incorrect types.

**Hierarchy of Collection Framework in java:**
![[Collection Framework.png | center]]
# Key Components of JAVA Collections Framework
**Interfaces:** 
The JAVA Collections framework includes several key interfaces that define the behavior of different types of collections.
- `Collection`: It is the root interface for all collections. providing methods like `add()`, `remove()` and `size()`.
- `List`: An ordered collection that allows for duplicates, with implementations like `ArrayList` and `LinkedList`.
- `Set`: An unordered collection that does not allow duplicates, with implementations like `HashSet` and `TreeSet`.
- `Queue`: A collection that follows the FIFO(First-in-first-out) principle, with implementation like `PriorityQueue`.
- `Map`: Stores the key-value pairs. Though, it does not extend the `Collection` interface; examples include `HashMap` and `TreeMap`.

**Implementations (Classes):**
These are the concrete classes that implement the interfaces within the Collection Framework.
- `ArrayList`: A resizable-array implementation of the `List` interface.
- `LinkedList`: A doubly-linked list implementation of the `List` interface.
- `HashSet`: A set implementation that uses a hash table for storage.
- `TreeSet`: A set implementation that uses a tree for storage.

>The JCF provides various algorithms for performing operations on collections such as sorting, searching and shuffling.
# Methods of Collection Interface
| **Method**                  | **Description**                                                                                      |
| --------------------------- | ---------------------------------------------------------------------------------------------------- |
| `add(Object o)`             | Adds an object to the collection                                                                     |
| `addAll(Collection c)`      | Adds all the elements of the collection `c` to the current collection                                |
| `clear()`                   | Removes all the elements from the current collection                                                 |
| `contains(Object o)`        | returns true if the collection contains the specified element, false otherwise                       |
| `containsAll(Collection c)` | returns true if the collection contains all elements of collection `c`, false otherwise              |
| `equals(Object o)`          | compares the specified object with the collection for equality                                       |
| `hashCode()`                | returns the hash code value of the current collection                                                |
| `isEmpty()`                 | returns true if the collection contains no elements, false otherwise                                 |
| `iterator()`                | returns an iterator over the elements in the current collection                                      |
| `remove(Object o)`          | removes the first occurrence of the specified object from the collection                             |
| `removeAll(Collection c)`   | removes all the objects from the current collection that are present in the specified collection `c` |
| `retainAll(Collection c)`   | retains only the elements in the current collection that are present in the specified collection `c` |
| `size()`                    | returns the number of elements in the collection                                                     |
| `toArray()`                 | returns an array containing all the elements in the current collection                               |
# Difference between List, [[Set]] and [[Map]]
| **List**                                            | **Set**                                                                                         | **Map**                                                                                           |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| It allows duplicate elements.                       | It does not allow duplicate elements.                                                           | It doesn't allow duplicate keys. However, duplicate values are allowed.                           |
| Insertion order is maintained.                      | No guarantee of insertion order. Different implementations are there if the order is important. | No guarantee of insertion order. Different implementations are there if the order is important.   |
| Null elements are allowed in the list.              | Only one null value can exist in the set.                                                       | Only one key can be null                                                                          |
| **Implementing classes:** `ArrayList`, `LinkedList` | **Implementing classes:** `HashSet`, `LinkedHashSet`, `TreeSet`                                 | **Implementing classes:** `HashMap`, `HashTable`, `TreeMap`, `ConcurrentHashMap`, `LinkedHashMap` |
| Indexed based operations are possible.              | Indexed based operations are not possible.                                                      | Indexed based operations are not possible.                                                        |

