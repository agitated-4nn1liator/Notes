`public interface Map<K,V>`
**Type Parameters:**
	K - type of keys maintained by the map
	V - type of mapped values

> `SortedMap<K,V>` is a sub-interface of the Map interface.
> `AbstractMap`, `HashMap`, `HashTable`, `IdentityHashMap`, `LinkedHashMap`, `TreeMap` are some of the classes that implement the `Map` interface.

- It is present in the `java.util` package.
- It is used to represent mapping between keys and values.
- It is not a subtype of the Collection interface and therefore, it behaves a little different from other collections.
- The `Map` interface provides three `collection` views, which allows a map's contents to be viewed as *a set of keys*, *a collection of values*, and *a set of key-value mappings*.
- The order of a map is defined as the order in which the iterators on the map's collection views return the elements.
- Some map implementations, like the `TreeMap` class, make specific guarantees as to their order, others such as `HashMap` don't.

**No duplicates in keys:**
No duplicate keys are allowed in the map. However, values can be duplicate.

**Null Handling:**
Implementations like `HashMap` and `LinkedHashMap` allow only one null key. However, null values are allowed in most of the `Map` implementations.

**Thread-Safe alternatives:**
For thread-safe operations, use `ConcurrentHashMap`. Also, wrap an existing map using `Collections.synchronizedMap()` for synchronized access.

**For example:**
```java
// Java Program Implementing HashMap
import java.util.HashMap;
import java.util.Map;

public class MapCreationExample {
    
      public static void main(String[] args) 
    {
        // Create a Map using HashMap
        Map<String, Integer> map = new HashMap<>();
                
        // Displaying the Map
        System.out.println("Map elements: " + map);
    }
}
// Output:
// Map elements: {}
```
>Since `Map` is an interface, we can not create objects of `Map` directly. 
>We need a class that implements the `Map` interface to create an object.

**When to use maps:** They are made for key-value association mappings making accessing and storing entries more efficient through the use of keys.
![[Map-interface.png | center | 450]]

**Characteristics of `Map` interface:**
1. A map cannot contain duplicate keys and each key can map to at most one value.
2. Some implementations, like `HashMap` and `LinkedHashMap` allow null keys, however, `TreeMap` does not allow for `null` keys .
3. The order of entries in the map depends on the specific implementations. For example, `LinkedHashMap` and `TreeMap` has predictable order, however, `HashMao` does not.
## Methods in the Map interface
`void clear()`
Removes all of the mappings from this map (optional operation).
****
`boolean containsKey(Object key)`
Returns true if this map contains a mapping for the specified key.
****
`boolean containsValue(Object value)`
Returns true if this map maps one or more keys to the specified value.
****
`Set<Map, Entry<K,V>> entrySet()`
Returns a set view of the mappings contained in this map.
****
`boolean equals(Object o)`
Compares the specified object with this map for equality.
****
`default void forEach(BitConsumer<? super K, ? suuper V> action)`
Performs the given action on this map until all entries have been processed or the action throws an exception.

**For example,**
```java
import java.util.HashMap;
import java.util.Map;

public class ForEachExample {
    public static void main(String[] args) {
        // Create a HashMap
        Map<String, String> capitalCities = new HashMap<>();
        capitalCities.put("England", "London");
        capitalCities.put("Germany", "Berlin");
        capitalCities.put("Norway", "Oslo");
        capitalCities.put("USA", "Washington DC");

        // Use forEach to iterate over the map
        capitalCities.forEach((country, city) -> {
            System.out.println(country + " -> " + city);
        });
    }
}
```
****
`V get(Object key)`
Returns the value to which the specified key is mapped, or null if the map contains no mapping for the key.
****
`default V getOrDefault(Object key, V defaultValue)`
Returns the value to which the specified key is mapped, or `defaultValue` if there is no mapping of the key.
****
`int hashCode()`
Returns the hash code value for this map.
****
`boolean isEmpty()`
Returns true, if the map doesn't contain any key-value mapping.
****
`Set<K> keySet()`
Returns a set view of the keys contained in this map.
****
`default V merge(K key, V value, BitFuunction<? super V, ? super V, ? extends V> remappingFunction)`
If the specified key is not associated with any value or is associated with null, then, associates with the given non-null value.

**For example,**
```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        // Example 1: Counting occurrences of characters in a string
        Map<Character, Integer> charCounts = new HashMap<>();
        String text = "hello";

        for (char c : text.toCharArray()) {
            charCounts.merge(c, 1, Integer::sum); // Increment count if key exists, else set to 1
        }

        System.out.println("Character Counts: " + charCounts);

        // Example 2: Merging two maps with conflict resolution
        Map<String, Integer> map1 = new HashMap<>();
        map1.put("a", 1);
        map1.put("b", 2);

        Map<String, Integer> map2 = new HashMap<>();
        map2.put("b", 3);
        map2.put("c", 4);

        map2.forEach((key, value) -> 
            map1.merge(key, value, Integer::sum) // Combine values if key exists
        );

        System.out.println("Merged Map: " + map1);
    }
}
```
****
`V put(K key, V value)`
Associates the specified value with the specified key in the map.
****
`void putAll(Map<? extends K, ? extends V> m)`
Copies all of the mappings from the specified map to this map.
****
`default V puutIfAbsent(K key, V value)`
If the specified key is not already associated with a value, or is associated with null, then, associates it with the current value and returns null. Otherwise, returns the current value.
****
`V remove(Object key)`
Removes the mapping for a key if it is present in the map.
****
`default boolean remove(Object key, Objevt value)`
Removes the mapping of the specified key only if it is associated with the specified value in this map.
****
`default V replace(K key, V value)`
Replaces the entry of the specified key with the specified value only if it is mapped to some value.
****
`default boolean replace(K key, V oldValue, V newValue)`
Replaces the entry of the specified key with the `newValue`, only if it is associated with the `oldValue`.
****
`int size()`
Returns the number of key-value mappings in this map.
****
`Collection<V> values()`
Returns a collection view of the values contained in this map.
# Hash Map
```java
public class HashMap<K,V>
	extends AbstractMap<K,V>
	implements Map<K,V>, Cloneable, Serializable

// Found in
java.util.HashMap<K,V>
```
**Type parameters:**
- K - the type of keys maintained by this map
- V - type of mapped values

>`LinkedHashMap` is a direct sub-class of `HashMap`.

- It is hash table based implementation of the map interface.
- 
## Key Characteristics of Hash Map
- **Key-Value pairs:** Hash Map stores elements as key-value pairs where each key is unique. These keys are used to retrieve values which are mapped to them.
- **Efficient retrieval:** Retrieving values from the hash map is efficient as the hash code is calculated based on the key and the element is fetched directly.
- **Null keys and values:** Hash Map allows for only a single to be null and multiple values to be null. However, multiple keys can not be same. They must be unique.
- **Hashing Mechanism:** Internally, java calculates the hash value of the keys by using `hashCode()` method which returns an integer value which is treated as the index where the key is supposed to be present / inserted.
- **Iteration:** Iterating over a hash map is possible with the help of an iterator or using enhanced for loop (for-each loop).
- **Resizable**: It maintains performance even with an increasing number of elements by automatically resizing itself when the number of elements exceeds a certain threshold (the load factor). This ensures effective memory utilization.
- **No order guarantee**: The sequence in which entries in a hash map are iterated is not fixed and can vary over time, particularly if the structure is altered by adding or deleting members. If order is important, consider using `LinkedHashMap` or `TreeMap`.
- **Concurrency**: Although Java does not offer thread-safe versions of the HashMap implementation `(java.util.HashMap)`, it does offer synchronized variants such as `java.util.concurrent.ConcurrentHashMap` that allow for concurrent access in [multithreaded](https://builtin.com/data-science/multithreading-multiprocessing) situations.
## Constructors
`HashMap()`: Constructs an empty `HashMap` with the default initial capacity (16) and the default load factor (0.75).
****
`HashMap(int initialCapacity)`: Constructs an empty `HashMap` with the specified initial capacity and the default load factor (0.75).
****
`HashMap(int initialCapacity, float loadFactor)`: Constructs an empty `HashMap` with the specified initial capacity and load factor.
****
`HashMap(Map<? extends K, ? extends V> m)`: Constructs a new `HashMap` with the same mappings as the specified `Map`.
# Hash Table
```java
public class HashTable<K,V>
	extends Dictionary<K,V>
	implements Map<K,V>, Cloneable, Serializable

// Found in
java.util.HashTable
```
- This class implements a hash table, which maps keys to values.
- Any non-null object can be used as a key or as a value.
- To successfully store and retrieve the objects from the hash table, the objects used as keys must implement the `hashCode()` and `equals()`.
## Difference between Hash Map and Hash Table
| Parameter                      | HashMap                                                                                                                                                 | HashTable                                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Synchronization                | Non-synchronized. Multiple threads can access simultaneously, but synchronization must be externally handled for safe concurrent modification.          | Synchronized. Only one thread can access at a time, ensuring thread safety.                                                   |
| Null Values and Keys           | Allows one null key and multiple null values.                                                                                                           | Does not permit null keys or values. Inserting null can lead to a NullPointerException.                                       |
| Ordering                       | Does not maintain any order. But can be used to implement `LinkedHashMap` (maintains insertion order) and `TreeMap` (sorted order).                     | Does not guarantee any specific order for its entries.                                                                        |
| Framework Membership           | Part of the collection framework from its introduction. Implements the **Map** interface.                                                               | Initially not part of the collection framework. Later integrated after implementing the **Map** interface.                    |
| Iterator Behavior              | The iterator is fail-fast. Throws `ConcurrentModificationException` if modified by another thread during iteration.                                     | Enumerator is not fail-fast. Due to internal synchronization, concurrent modification risks are minimized during enumeration. |
| Thread Waiting and Performance | Multiple threads can operate without waiting. Generally offers better performance in single-threaded scenarios due to lack of synchronization overhead. | Threads may need to wait due to synchronization. This can lead to performance overhead in multi-threaded scenarios.           |
| Version Introduced             | Introduced in version 1.2.                                                                                                                              | Introduced in version 1.0.                                                                                                    |
| Legacy Status                  | Non-legacy.                                                                                                                                             | Considered legacy; newer implementations like HashMap are generally recommended.                                              |
## Additional Methods in Hash Table
`boolean containsValue(Object value)`: Returns true if this `hashTable` maps one or more keys to this value.
****
`Enumeration<V> elements()`: Returns an enumeration of the values in this hash table.
****
`Enumeration<K> keys()`: Returns an enumeration of the keys in this hash table.
****
`Set<Map, Entry<K,V>> entrySet()`: Returns a [`Set`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html "interface in java.util") view of the mappings contained in this map.
****
`Set<K> keySet()`: Returns a [`Set`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html "interface in java.util") view of the keys contained in this map.
****
`String toString()`: Returns a string representation of this Hash table object in the form of a set of entries, enclosed in braces and separated by the ASCII characters ", " (comma and space).
# Linked Hash Map
```java
public class LinkedHashMap<K,V>
	extends HashMap<K,V>
	implements Map<K,V>

// Found in
java.uutil.LinkedHashMapp
```
- It stores key-value pairs while maintaining the insertion order of the entries.
- It allows one null key and multiple null values.
- In this class, data is stored in the form of nodes.
- The implementation of the `LinkedHashMap` is very similar to a doubly linked list.

**Synchronization:**
The `LinkedHashMap` class is not synchronized. If it is used in a multi-threaded environment where structural modifications like adding or removing elements are made concurrently then external synchronization is needed. This can be done by wrapping the map using [`Collections.synchronizedMap()`](https://www.geeksforgeeks.org/collections-synchronizedmap-method-in-java-with-examples/) method.
`Map<K, V> synchronizedMap = Collections.synchronizedMap(new LinkedHashMap<>());`

## Constructors
There is one additional constructor in the `LinkedHashMap` apart from usual constructors of the `HashMap()` class.

`LinkedHashMap(int initialCapacity, float loadFactor, boolean accessOrderr)`: Constructs an empty `LinkedHashMap` instance with the specified initial capacity, load factor and ordering mode.

**For example,**
```java
import java.util.LinkedHashMap;

public class LinkedHashMapExample {
    public static void main(String[] args) {
        // Create a LinkedHashMap with an initial capacity of 16, load factor of 0.75, and access order set to true
        LinkedHashMap<String, Integer> map = new LinkedHashMap<>(16, 0.75f, true);

        // Adding elements to the LinkedHashMap
        map.put("One", 1);
        map.put("Two", 2);
        map.put("Three", 3);

        // Accessing an element to change the order
        map.get("Two");

        // Adding another element
        map.put("Four", 4);

        // Displaying the elements in the LinkedHashMap
        System.out.println("LinkedHashMap elements in access order: " + map);
    }
}

```
The output of the above code will be:
```shell
LinkedHashMap elements in access order: {One=1, Three=3, Two=2, Four=4}
```
**Explanation:**
- *Access Order*: If set to `true`, the order of iteration will be based on the most recently accessed entries (access-order). If set to `false`, it will maintain insertion order.
- When you access an entry (like `map.get("Two")`), that entry becomes the most recently accessed, which affects the iteration order when you later print or iterate through the map
- This code will output the elements in access order, reflecting that "Two" was accessed last before adding "Four".
## Methods
`void clear()`: Removes all of the mappings from this map.
****
`boolean containsValue(Object value)`: Returns `true` if this map maps one or more keys to the specified value.
****
`Set<Map, Entry<K,V>> entrySet()`: Returns a [`Set`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Set.html "interface in java.util") view of the mappings contained in this map.
****
`V get(Object key)`: Returns the value to which the specified key is mapped, or `null` if this map contains no mapping for the key.
****
`Set<K> keySet()`: Returns a [`Set`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Set.html "interface in java.util") view of the keys contained in this map.
****
`Collection<V> values()`: Returns a [`Collection`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "interface in java.util") view of the values contained in this map.
****
`protected boolean removeEldestEntry(Map.Entry<K,V> eldest)`: Returns `true` if this map should remove its eldest entry.

The `removeEldestEntry(Map.Entry<K,V> eldest)` method in Java's `LinkedHashMap` is designed to allow developers to define a policy for automatically removing the eldest entry when a new entry is added. This is particularly useful for implementing cache-like behavior, where you want to limit the size of the map.

**For example:**
```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapExample {
    private static final int MAX_ENTRIES = 3; // Maximum number of entries allowed

    public static void main(String[] args) {
        // Creating a LinkedHashMap with a custom removeEldestEntry method
        LinkedHashMap<Integer, String> map = new LinkedHashMap<Integer, String>() {
            @Override
            protected boolean removeEldestEntry(Map.Entry<Integer, String> eldest) {
                return size() > MAX_ENTRIES; // Remove the eldest entry if size exceeds MAX_ENTRIES
            }
        };

        // Adding entries to the map
        map.put(1, "One");
        map.put(2, "Two");
        map.put(3, "Three");

        System.out.println("Initial map: " + map);

        // Adding more entries
        map.put(4, "Four"); // This will trigger removal of the eldest entry (1, "One")
        System.out.println("After adding 4: " + map);

        map.put(5, "Five"); // This will trigger removal of the next eldest entry (2, "Two")
        System.out.println("After adding 5: " + map);
    }
}

```
The output of the above code will be:
```shell
Initial map: {1=One, 2=Two, 3=Three}
After adding 4: {2=Two, 3=Three, 4=Four}
After adding 5: {3=Three, 4=Four, 5=Five}
```
## Difference Between Hash Map and Linked Hash Map
| Feature          | HashMap                                                                          | LinkedHashMap                                                                      |
| ---------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Ordering**     | Does not maintain any order of entries.                                          | Maintains insertion order of elements.                                             |
| **Performance**  | Generally faster for large datasets due to no overhead from maintaining order.   | Slightly slower due to maintaining order with a doubly-linked list.                |
| **Memory Usage** | More memory efficient; uses only an array and linked lists/trees for collisions. | More memory-intensive; requires additional space for linked list pointers.         |
| **Iteration**    | Iterating through elements does not guarantee any specific order.                | Iteration occurs in insertion order, which can be useful for certain applications. |
| **Use Cases**    | Best used when order does not matter and speed is critical.                      | Ideal when you need predictable iteration order while maintaining efficiency.      |
# Tree Map
```java
public class TreeMap<K,V>
	extends AbstractMap<K,V>
	implements NavigableMap<K,V>, Cloneable, Serializable
```
**All implemented interfaces:**
- `Serializable`
- `Cloneable`
- `Map<K,V>`
- `NavigableMap<K,V>`
- `SortedMap<K,V>`

![[Map-Hierarchy.png | center | 500]]

- This class is a member of the Java Collections Framework.
- It stores the key-value pairs in sorted order based on natural ordering or a custom comparator.
- It uses a Red-Black Tree for efficient operations(add, remove, retrieve) with a time complexity of O(log n).
- The keys in the tree map are always sorted.
- It doesn't allow null as a key. However, null values are allowed.
- It is not synchronized. For thread safe operations, we need to use `Collections.synchronizedSortedMap`.

**For example:**
```java
SortedMap m = Collections.synchronizedSortedMap(new TreeMap(…));
```
This ensures thread-safe access to the TreeMap. However always keep one thing in mind that the map itself is synchronized, we may still need to handle synchronization when iterating over the map, as the iterator is not thread-safe.

**Internal Working of the tree map:**
Tree Map is based upon the red-black tree data structure.

Each node in the tree has: 
- 3 Variables (K key=Key, V value=Value, `boolean` color=Color)
- 3 References (Entry left = Left, Entry right = Right, Entry parent = Parent)
## Constructors
`TreeMap()`: Constructs a new, empty tree map, using the natural ordering of its keys.
****
`TreeMap(Comparator<? super K> comparator)`: Constructs a new, empty tree map, ordered according to the given comparator.
****
`TreeMap(Map<? extends K, ? extends V> m)`: Constructs a new tree map containing the same mappings as the given map, ordered according to the _natural ordering_ of its keys.
****
`TreeMap(SortedMap<K, ? extends V> m)`: Constructs a new tree map containing the same mappings and using the same ordering as the specified sorted map.
## Additional Methods
`Map.Entry<K,V> cielingEntry(K key)`: Returns a key-value mapping associated with the least key greater than or equal to the given key, or `null` if there is no such key.

**For example,**
```java
import java.util.TreeMap;
import java.util.Map;

public class TreeMapCeilingEntryExample {
    public static void main(String[] args) {
        // Creating a TreeMap
        TreeMap<Integer, String> treeMap = new TreeMap<>();

        // Populating the TreeMap
        treeMap.put(1, "One");
        treeMap.put(3, "Three");
        treeMap.put(5, "Five");
        treeMap.put(7, "Seven");

        // Displaying the TreeMap
        System.out.println("TreeMap: " + treeMap);

        // Using ceilingEntry method
        Map.Entry<Integer, String> entry1 = treeMap.ceilingEntry(4);
        System.out.println("Ceiling Entry for 4: " + (entry1 != null ? entry1 : "No ceiling entry found"));

        Map.Entry<Integer, String> entry2 = treeMap.ceilingEntry(5);
        System.out.println("Ceiling Entry for 5: " + (entry2 != null ? entry2 : "No ceiling entry found"));

        Map.Entry<Integer, String> entry3 = treeMap.ceilingEntry(8);
        System.out.println("Ceiling Entry for 8: " + (entry3 != null ? entry3 : "No ceiling entry found"));
    }
}

```
The output of the above code will be:
```shell
TreeMap: {1=One, 3=Three, 5=Five, 7=Seven}
Ceiling Entry for 4: 5=Five
Ceiling Entry for 5: 5=Five
Ceiling Entry for 8: No ceiling entry found
```
****
`K ceilingKey(K key)`: Returns the least key greater than or equal to the given key, or `null` if there is no such key.
****
`Comparator<? super K> comparator()`: Returns the comparator used to order the keys in this map, or `null` if this map uses the [natural ordering](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html "interface in java.lang") of its keys.
****
`NavigableSet<K> descendingKeySet()`: Returns a reverse order [`NavigableSet`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/NavigableSet.html "interface in java.util") view of the keys contained in this map.
****
`NavigableMap<K,V> descendingMap()`: Returns a reverse order view of the mappings contained in this map.
****
`K firstKey()`: Returns the first (lowest) key currently in this map.
****
`Map.Entry<K,V> floorEntry(K key)`: Returns a key-value mapping associated with the greatest key less than or equal to the given key, or `null` if there is no such key.
****
`K floorKey(K key)`: Returns the greatest key less than or equal to the given key, or `null` if there is no such key.
****
`SortedMap<K,V> headMap(K tokey)`: Returns a view of the portion of this map whose keys are strictly less than `toKey`.
****
`NavigableMap<K,V> headMap(K toKey, boolean inclusive)`: Returns a view of the portion of this map whose keys are less than (or equal to, if `inclusive` is true) `toKey`.
****
`Map.Entry<K,V> pollFirstEntry()`: Removes and returns a key-value mapping associated with the least key in this map, or `null` if the map is empty.
****
`Map.Entry<K,V> pollLastEntry()`: Removes and returns a key-value mapping associated with the greatest key in this map, or `null` if the map is empty.
****
`SortedMap<K,V> subMap(K fromKey, K toKey)`: Returns a view of the portion of this map whose keys range from `fromKey`, inclusive, to `toKey`, exclusive.
****
`NavigableMap<K,V> subMap(K fromKey, boolean fromInclusive, K toKey, boolean to Inclusive)`: 
Returns a view of the portion of this map whose keys range from `fromKey` to `toKey`.
****
`SortedMap<K,V> tailMap(K fromKey)`: Returns a view of the portion of this map whose keys are greater than or equal to `fromKey`.
****
`NavigableMap<K,V> tailMap(K fromKey, boolean inclusive)`: Returns a view of the portion of this map whose keys are greater than (or equal to, if `inclusive` is true) `fromKey`.
