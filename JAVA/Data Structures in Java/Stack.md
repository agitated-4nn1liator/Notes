```java
public class Stack<E>
	extends Vector<E>
```

It is present inside `java.util` packages.

**All implemented interfaces:**
- `Serializable`
- `Cloneable`
- `Iterable<E>`
- `Collection<E>`
- `List<E>`
- `RandomAccess`

The `Stack` class represents a last-in-first-out (LIFO) stack of objects. It extends class [`Vector`](https://docs.oracle.com/javase/8/docs/api/java/util/Vector.html#elementCount) with five operations that allow a vector to be treated as a stack.
When a stack is first created, it contains no items.

A more complete and consistent set of LIFO stack operations is provided by the [`Deque`](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html "interface in java.util") interface and its implementations, which should be used in preference to this class. For example:
`Dequeue<Integer> stack = new ArrayDequeue<Integer>();`
## Method Summary
`boolean empty()`
Tests if the stack is empty.
****
`E peek()`
Looks at the object at the top of this stack without removing it from the stack.
****
`E pop()`
Removes the object at the top of this stack and returns that object as the value of this function.
****
`E push(E item)`
Pushes an item onto the top of this stack.
****
`int search(Object o)`
Returns the 1-based position where an object is on this stack.
