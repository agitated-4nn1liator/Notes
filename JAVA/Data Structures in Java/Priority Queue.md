```java
public class PriorityQueue<E>
	extends AbstractQueue<E>
	implements Serializable

// found in - java.util package
```

**All implemented interfaces:** `Serializable`, `Iterable<E>`, `Collection<E>`, `Queue<E>`

- It is type of queue that orders its elements based on priority, rather than the order in which they were added.
- Each element in the queue is associated with a priority and elements with higher priority are dequeued before elements with lower priority.
- In java, the `PrioirtyQueue` class is backed by a binary heap. The heap property ensures that the element with the highest priority is always at the front of the queue.
- The `PriorityQueue` class uses the natural ordering or a comparator to determine the priority of the elements.
- It does not permit null elements.
- The head of the queue is the element with the least priority in the queue. And upon removal, the element at the head (least priority) will be removed first.
- This implementation is not synchronized, meaning it is not thread-safe.
- For thread-safe operations, use `PriorityBlockingQueue` class.

**Basic operations:**
- **Offer (enqueue):** Adds an element to the queue.
- **Poll (dequeue):** Removes and return the highest priority element.
- **Peek:** Retrieves, but does not remove the highest priority element.
- **Remove:** Removes a specific element from the queue.

**For example:**
```java
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        // Create a priority queue of integers
        PriorityQueue<Integer> pq = new PriorityQueue<>();

        // Adding elements to the priority queue
        pq.offer(10);
        pq.offer(20);
        pq.offer(15);
        pq.offer(5);

        // Printing and removing elements in order of their priority (smallest first)
        while (!pq.isEmpty()) {
            System.out.println(pq.poll()); // The order will be 5, 10, 15, 20
        }
    }
}
```

> [!Note]
> In the above code, if we want the largest element to be removed first, we just have to pass the `Collections.reverseOrder()` method to the class's constructor.
> 
> **For example,** `PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());`

**Time Complexities:**
- Enqueue and Dequeue methods: `O(log n)`
- `remove()` and `contains()`: `O(n)`
- Retrieval methods (peek, element, size): `O(1)`
## Constructor Summary
`PriorityQueue()`
Creates a priority queue with the default initial capacity (11) that orders its elements according to natural ordering.
****
`PriorityQueue(Collection<? extends E> c)`
Creates a `PriorityQueue` containing the elements in the specified collection.
****
`PriorityQueue(Comparator<? super E> comparator)`
Creates a `PriorityQueue` with the default initial capacity and whose elements are ordered according to the specified comparator.
****
`PriorityQueue(int initialCapacity)`
Creates a `PriorityQueue` with the specified initial capacity that orders its elements according to their natural ordering.
****
`PriorityQueue(int initialCapacity, Comparator<? super E> comparator)`
Creates a `PriorityQueue` with the specified initial capacity that orders its elements according to the specified comparator.
****
`PriorityQueue(PriorityQueue<? extends E> c)`
Creates a `PriorityQueue` containing the elements in the specified priority queue.
****
`PriorityQueue(SortedSet<? extends E> c)`
Creates a `PriorityQueue` containing the elements in the specified sorted set.
