- Linked list is a linear data structure which consists of a sequence of nodes, each connected via a link.
- Each node contain its data and a reference to the next node in the list.
- Unlike arrays, which store data in a contiguous memory location, linked lists store data non-contiguously allowing insertion and deletion of the elements without shifting the entire structure.
# Key Components of the Linked Lists
**Nodes:** Each node in a linked list contains 2 primary fields:
- **Data:** It stores the actual data of the field.
- **Pointer:** It stores the reference (memory address) of the next node in the list.

**Head:** It is the very first node in the list.

**Tail:** It is the last node in the list which is typically set to null.
# Types of Linked List
**Singly Linked List:** the most common type of linked list. Each node within the list contains data and a reference to the next node.

**Doubly Linked List:** Each node within the list contains its data and two reference variables, one pointing to the next node and the other pointing to the previous one. It allows for traversal in both forward and backward directions.

**Circular Linked List:** The last node points back to the first node forming a circular structure.

# Disadvantages
1. **No random access:** Accessing a node in the middle off the list requires the traversal of the list in a linear fashion. This makes the operations like finding a specific node inefficient.
2. **Higher memory usage:** Each node requires extra memory to store the reference variable.

> **Use Cases:** Linked lists are useful in cases where frequent insertions or deletions are required, such as implementing stacks or queues, or dynamic memory allocation systems.

