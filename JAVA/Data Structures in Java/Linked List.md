- It is a linear data structure that allows efficient insertion and deletion operations as compared to arrays.
- It is also used to implement other data structures like stacks, queues and dequeue.
- It contains elements in form of nodes that have their own data and a reference to the next node in the list.
### Linked List Vs Arrays
|                          | **Linked List**                                       | **Array**                                      |
| ------------------------ | ----------------------------------------------------- | ---------------------------------------------- |
| **Data Structure**       | Non-contiguous                                        | Contiguous                                     |
| **Memory Allocation**    | Typically allocated one by one to individual elements | Typically allocated to the whole array at once |
| **Insertion / Deletion** | Efficient                                             | Inefficient                                    |
| **Access**               | Sequential                                            | Random                                         |
## Types of Linked Lists
1. **Singly Linked List:** Each node points to the next node and the last node points to null.
2. **Doubly Linked List:** Each node points to both its previous and next node, making backwards traversal of the list easier.
3. **[[Circular Linked List]]:** The last node points back to the first node forming a loop.
# Linked List in JCF (Java Collection Framework)
The `LinkedList` class is contained within the `java.util` package.

**All implemented interfaces:**
- `Serializable`
- `Cloneable`
- `Iterable<E>`
- `Collection<E>`
- `Dequeue<E>`
- `List<E>`
- `Queue<E>`

**Syntax:**
```java
public class LinkedList<E>
	extends AbstractSequentialList<E>
	implements List<E>, Deque<E>, Cloneable, Serializable

// Type parameters
// E -> the type of elements held in this collection
```

>The `LinkedList` class in Java is **not synchronized**. This means that it is not thread-safe for concurrent access. If multiple threads access a `LinkedList` and at least one modifies it structurally (e.g., adding or removing elements), external synchronization is required to avoid issues like data inconsistency or `ConcurrentModificationException`.
>
>**For example,**
>`List list = Collections.synchronizedList(new LinkedList(...))`
## Constructors
1. `LinkedList()`: Constructs an empty list.
2. `LinkedList(Collection c)`: Constructs a list containing the elements of the specified collection, in the order they are returned by the collection's iterator.
## Methods
`void add(int index, E element)`
Inserts the specified element at the specified index in the list.
****
`boolean add(E element)`
Appends the specified element to the end of the list.
****
`void addFirst(E element)`
Inserts the specified element at the beginning of the list.
****
`void addLast(E element)`
Appends the specified element to the end of the list.
****
`boolean addAll(int index, Collection c)`
Inserts all the elements within the collection into the list starting at the specified position.
****
`void clear()`
Removes all of the elements from the list.
****
`Object clone()`
Returns a shallow copy of this linked list. (Changes in the copied list will be reflected back in the original list).
****
`boolean contains(Object o)`
Returns true if the list contains the specified element.
****
`Iterator<E> descendingIterator()`
Returns the iterator over the list in reverse sequential order.
**For example,**
```java
import java.util.Iterator;
import java.util.LinkedList;

public class linkedListExample {
  public static void main(String[] args) {
    LinkedList<Integer> list = new LinkedList<>();
    for(int i = 0; i < 5; i++) {
      list.add(i);
    }

    Iterator itr = list.descendingIterator();
    while(itr.hasNext()) {
      System.out.println(itr.next());
    }
  }
}
```
****
`E element()`
Retrieves but does not removes the head of this list.
****
`E get(int index)`
Returns the element at the specified position in the list.
****
`E getFirst()`
Returns the first element in the list.
****
`E getLast()`
Returns the last element in the list.
****
`int indexOf(Object o)`
Returns the index of the first occurrence of the specified element in this list, or -1 if this list does not contain the element.
****
`int lastIndexOf(Object o)`
Returns the index of the last occurrence of the specified element in this list, or -1 if this list does not contain the element.
****
`boolean offer(E element)`
Adds the specified element as the tail of this list.
****
`E poll()`
Retrieves and removes the head of the list.
****
`E remove()`
Retrieves and removes the head of the list.
****
`E remove(int index)`
Removes the element at the specified position in the list.
****
`boolean remove(Object o)`
Removes the first occurrence of the specified element from this list, if it is present.
****
`E set(int index, E element)`
Replaces the element at the specified position in this list with the specified element.
****
`int size()`
Returns the size of this list.
