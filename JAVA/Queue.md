```java
public interface Queue<E>
	extends Collection<E>

// found in
java.util.Queue
```
**All Super-interfaces:**
- `Collection<E>`
- `Iterable<E>`

**All known sub-interfaces:**
- `Deque<E>`
- `TransferQueue<E>`
- `BlockingQueue<E>`
- `BlockingDeque<E>`

**All known implementing classes:**
- `AbstractQueue`
- `ArrayBlockingQueue`
- [[JAVA/ArrayDeque]]
- `ConcurrentLinkedDeque`
- `ConcurrentLinkedQueue`
- `DelayQueue`
- `LinkedBlockingDeque`
- `LinkedBlockingQueue`
- `LinkedList`
- `LinkedTransferQueue`
- `PriorityBlockingQueue`
- `PriorityQueue`
- `SynchronousQueue`

A collection designed for holding elements prior to processing. Besides basic [`Collection`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html "interface in java.util") operations, queues provide additional insertion, extraction, and inspection operations. Each of these methods exists in two forms: one throws an exception if the operation fails, the other returns a special value (either `null` or `false`, depending on the operation). The latter form of the insert operation is designed specifically for use with capacity-restricted `Queue` implementations; in most implementations, insert operations cannot fail.

>[!Note]
>Since `Queue` is an interface and not a class in JCF, to create an object that behaves like a queue you have to create an object of one of the classes that implement it.
>**For example,**
>`Queue<T> queue = new LinkedList<>();`

|             | *Throws Exception* | *Returns special value* |
| ----------- | ------------------ | ----------------------- |
| **Insert**  | `add(e)`           | `offer(e)`              |
| **Remove**  | `remove()`         | `poll()`                |
| **Examine** | `element()`        | `peek()`                |
- Queue typically, but do not necessarily, order elements in a FIFO manner.
- Among the exceptions are priority queues which order the elements based on the supplied comparator, or the element's natural ordering.
- Stack can also be implemented using queues, hence following a LIFO principle.
- Regardless of the order, the head of the queue is the element that will be removed first from the queue by a call to `remove()` or `poll()`.
- In a *FIFO* queue, all elements are added at the tail, however, other kinds of queues may use different placement rules.

**Add and offer methods:**
- The `offer()` method adds an element if possible, otherwise returning false.
- It differs from `Collections.add()` method which will throw an unchecked exception if it fails.
- The `offer()` method is designed for cases when failure is a normal rather than an exceptional occurrence. For example, in fixed-capacity queues.

**Remove and poll methods:**
- Both methods remove and return the element from the queue. Which element will be removed depends upon the ordering rule of the queue.
- They differ in how they handle an empty queue.
- `remove()` will throw an exception while accessing an empty queue.
- `poll()` will return null if the queue is empty.

**Null values in Queue:**
- Generally, insertion of null values are not allowed in a queue. This is because methods like `poll()` and `peek()` use null to indicate that the queue is empty.
- However, implementations like `LinkedList` do not prohibit the insertion of null.
- It should be noted that even in an implementation that permits it, null should not be added to the queue.

## `Equals` and `HashCode` in queue
When it comes to `equals()` and `hashCode()` methods, queue implementations inherit the identity-based versions from the `Object` class instead of defining their own element-based versions. 
This design choice is rooted in the complexities of defining equality for queues with potentially different ordering properties.

**Identity-based equality and hashing:**
By default, queue implementations use identity-based versions of `equals()` and `hashCode()` from the `Object` class. This means that two queues are considered equal only if they refer to the same memory location (i.e., if they are the same object).

**Element-based equality challenges:**
Element based equality would mean comparing two queues based on their contents. However, this is challenging because:
- *Order matters:* The order of elements in the queue is significant and different queues may have different ordering rules.
- *Performance concerns:* For certain implementations like `PriorityQueue`, determining equality would require sorting or reordering elements temporarily, which can be computationally expensive (`O(nlog⁡n)`).
## Method Summary
`boolean add(E e)`
Inserts the specified element into this queue if it is possible to do so immediately without violating capacity restrictions, returning `true` upon success and throwing an `IllegalStateException` if no space is currently available.
****
`E remove()`
Retrieves and removes the head of this queue.
****
`E element()`
Retrieves, but does not remove, the head of this queue.
****
`boolean offer(E e)`
Inserts the specified element into this queue if it is possible to do so immediately without violating capacity restrictions, returning false otherwise.
****
`E poll()`
Retrieves and removes the head of this queue, or returns `null` if this queue is empty.
****
`E peek()`
Retrieves, but does not remove, the head of this queue, or returns `null` if this queue is empty.
