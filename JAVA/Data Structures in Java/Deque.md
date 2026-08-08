- A deque refers to a double-ended queue.
- It is a type of queue in which insertions and deletion can happen from either end of the queue, unlike a normal queue where insertions happen at the end of the queue and deletions happen from the front.
- It combines the properties of both stacks and queues allowing for a more versatile data structure.
- It is often implemented using a circular linked list or a circular array.
- Deque is heavily used in sliding window problems, BFS traversal, or maintaining history buffers.

**Types of Deque:**
1. *Input-restricted deque:* Allows insertion only at one end but deletion can be performed at both ends.
2. *Output-restricted deque:* Allows deletion to be performed at only one end but insertion can be done at both ends.
## Deque in Java [[Collections Framework]]
```java
public interface Deque<E>
	extends Queue<E>
```

**All super interfaces:** `Collection<E>`, `Iterable<E>`, `Queue<E>`

**All known sub-interfaces:** `BlockingDeque<E>`

**All known implementing classes:** `ArrayDeque`, `ConcurrentLinkedDeque`, `LinkedBlockingDeque`, `LinkedList`

- A linear collection that supports element insertion and removal at both ends. 
- The name _deque_ is short for "double ended queue" and is usually pronounced "deck". 
- Most `Deque` implementations place no fixed limits on the number of elements they may contain, but this interface supports capacity-restricted deques as well as those with no fixed size limit.
- `Deque` implementations generally do not define element-based versions of the `equals` and `hashCode` methods, but instead inherit the identity-based versions from class `Object`.
- This means that two deques are considered equal if they are referencing the same memory location.

**Deque Methods:**

|             | **Throws exception** | **Returns special value** |
| ----------- | -------------------- | ------------------------- |
| **Insert**  | `addFirst(e)`        | `offerFirst(e)`           |
| **Insert**  | `addLast(e)`         | `offerLast(e)`            |
| **Remove**  | `removeFirst(e)`     | `pollFirst(e)`            |
| **Remove**  | `removeLast(e)`      | `pollLast(e)`             |
| **Examine** | `getFirst()`         | `peekFirst()`             |
| **Examine** | `getLast()`          | `peekLast()`              |
