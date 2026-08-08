```java
public class ArrayDeque<E>
	extends AbstractCollection<E>
	implements Deque<E>, Cloneable, Serializable
```

**All implemented interfaces:** `Serializable`, `Cloneable`, `Iterable<E>`, `Collection<E>`, `Deque<E>`, `Queue<E>`

- It is a concrete implementation of the `Deque` interface, backed by a resizable circular array.
- It is generally faster than the `LinkedList` for queue operations because it avoids the overhead of node management.
- Adding and removing elements from either ends are performed in constant time.
- It dynamically grows as needed but it can't shrink manually.
- It is not thread-safe. This means external synchronization is needed for concurrent access.
- It doesn't accept null elements.
- Iterator returned by the class is fail-fast. This means it will throw `ConcurrentModificationException` if the deque is modified during iteration.

**Performance:** This class is generally faster than `Stack` when used as a stack and faster than `LinkedList` when used as a queue.

> Most of the `ArrayDeque` operations take linear time.
> Exception to this include: `remove()`, `removeFirstOccurrence()`, `removeLastOccurrence()`, `contains()`, `iterator.remove()`, and the bulk operations, all of which take linear time.
## Constructors
- `ArrayDeque()`: Constructs an empty array deque with an initial capacity sufficient to hold 16 elements.
- `ArrayDeque(Collection<? extends E> c)`: Constructs a deque containing the elements of the specified collection, in the order they are returned by the collection's iterator.
- `ArrayDeque(int numElements)`: Constructs an empty array deque with an initial capacity sufficient to hold the specified number of elements.
## Differences Between `LinkedList` and `ArrayDeque`
Both classes in the Java Collections Framework implement the `Deque` interface but they differ significantly in their underlying data structure and performance characteristics.

| **Feature**                   | `LinkedList`                | `ArrayDeque`                           |
| ----------------------------- | --------------------------- | -------------------------------------- |
| *Data structure*              | Doubly linked list          | Resizable array                        |
| *Null elements*               | Allows null elements        | Doesn't allow null elements            |
| *Memory usage*                | Higher due to node overhead | Lower due to contiguous memory         |
| *Performance - add or remove* | `O(1)`                      | [[Amortized Time Complexity]] - `O(1)` |
| *Performance (random access)* | `O(n)`                      | `O(1)`                                 |
| *Thread safety*               | Not thread safe             | Not thread safe                        |
| *Implements*                  | `Deque` and `List`          | `Deque`                                |
| *Initial capacity*            | No initial capacity         | Default is 16                          |
| *Resizing*                    | No resizing required        | Doubles capacity when full             |
- `ArrayDeque` is generally more efficient for queue operations (add/remove at both ends) due to its array-based implementation and better locality of reference.
- `LinkedList` is more flexible due to its linked list structure, allowing for efficient insertion and deletion at any position but with slower random access.
- If null elements are needed, `LinkedList` must be used as `ArrayDeque` does not allow them.
- `ArrayDeque` typically consumes less memory than `LinkedList` because it doesn't store pointers for each element.

