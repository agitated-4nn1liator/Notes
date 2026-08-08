```java
public interface Set<E>
	extends COllection<E>

// Found in:
java.util
```
**All super-interfaces:**
`Collection<E>`, `Iterable<E>`

**All known sub-interfaces:**
`NavigableSet<E>`, `SortedSet<E>`

**All known implementing classes:**
- `AbstractSet`
- `ConcurrentHashMap.KeySetView`
- `ConcurrentSkipListSet`
- `EnumSet`
- `CopyOnWriteArraySet`
- `HashSet`
- `JobStateReasons`
- `LinkedHashSet`
- `TreeSet`
## Key characteristics
- This interface is a member of Java [[Collections Framework]].
- Set is a collection that contains no duplicate elements.
- Formally, sets contain no pair of elements `e1` and `e2`, such that `e1.equals(e2)`.
- It can contain at most one null element.
- This interface is used to implement the mathematical *set* abstraction.
## Restrictions
- Some set implementations have restrictions on the elements that they may contain. 
- **For example,** some implementations prohibit null elements, and some have restrictions on the types of their elements. 
- Attempting to add an ineligible element throws an unchecked exception, typically `NullPointerException` or `ClassCastException`. 
- Attempting to query the presence of an ineligible element may throw an exception, or it may simply return false; some implementations will exhibit the former behavior and some will exhibit the latter. 
- More generally, attempting an operation on an ineligible element whose completion would not result in the insertion of an ineligible element into the set may throw an exception or it may succeed, at the option of the implementation. 
- Such exceptions are marked as "optional" in the specification for this interface.

**Optional Operations:**
In java set interface, optional operations refer to the methods that are not required to be implemented by all concrete implementations of the interface.
Instead, these methods may throw an `UnsupportedOperationException`, if they are not supported by that particular implementation.

Key methods that are marked as optional operations are as follows:
- `boolean add(E e)`: Adds a specified element to the set if it is not already present.
- `boolean addAll(Collection<? extends E> c)`: Adds all elements from the specified collection to the set, if they are not already present.
- `boolean remove(Object o)`: Removes the specified element from the set if it is present.
- `boolean removeAll(Collection<?> c)`: Removes all elements in the specified collection from the set.
- `boolean retianAll(Collection<?> c)`: Retains only the elements that are also present in the specified collection.
- `void clear()`: Removes all the elements from the set.

*Why optional operations?*
1. **Flexibility for immutable sets:** For implementations like `Collections.unmodifiableSet` or `ImmutableSet`, mutating operations (e.g., `add`, `remove`) do not make sense. These methods throw an `UnsupportedOperationException`.
2. **Interface Design Philosophy**: The Java Collections Framework uses a single interface (`Set`) to represent both mutable and immutable sets. Optional operations provide a way to support both use cases without creating separate interfaces for mutable and immutable sets.

**How It Works**
If a method is optional:
- Implementations can either provide full functionality or throw an `UnsupportedOperationException`.
- Developers using these methods must handle this exception if working with unknown implementations.

For example, calling `add()` on an unmodifiable set will result in an exception, as such sets are designed to be immutable.
## Hash Set
```java
public class HashSet<E>
	extends AbstractSet<E>
	implements Set<E>, Cloneable, Serializable
```
- This class is a part of the Java Collections Framework.
- It implements the Set interface backed by a hash table (See [[Map]]), actually a hash map instance.
- It doesn't guarantee the order of the elements in the set. Meaning the order won't remain constant over time.
- This implementation of Set is not synchronized. 
- If multiple threads access the `HashSet` concurrently, and at least one of the threads modifies the set, it must be synchronized externally.
- To do so, the set can be wrapped using the `Collections.synchronizedSet()` method at the time of creation to prevent any unsynchronized access to the set.
`Set s = Collections.synchronizedSet(new HashSet(...));`
- Iterators returned by this class's `iterator()` are also fail-fast. 
- If the set is modified at any time after the iterator is created except through the iterator's own `remove()` method, the iterator throws a `ConcurrentModificationException`.
## Linked Hash Set
```java
public class LinkedHashSet<E>
	extends HashSet<E>
	implements Set<E>, Cloneable, Serializable

// found in
java.util.LinkedHashSet
```

**All implemented interfaces:** `Serializable`, `Cloneable`, `Iterable<E>`, `Collection<E>`, `Set<E>`

- It is the linked list implementation of the Set interface that uses a hash table.
- It maintains a doubly linked list through all of its entries.
- Hence, it maintains the order in which the elements were inserted into the Set.
- The insertion order is not affected if the element is re-inserted into the set.
- It permits null elements and provides all of the optional set operations.
- It is also not synchronized. To synchronize the set, it should be wrapped within `Collections.synchronized` method.
## Tree Set
```java
public class TreeSet<E>
	extends AbstractSet<E>
	implements NavigableSet<E>, Cloneable, Serializable
```

- It is a `NavigableSet` implementation on a `TreeMap`.
- The elements are ordered using their natural ordering or the comparator passed to the set in the constructor.
- Time complexity for basic operations is O(log n).
- This implementation is also not synchronized. To synchronize, the set must be wrapped within the `Collections.synchronizedSortedSet` method.

