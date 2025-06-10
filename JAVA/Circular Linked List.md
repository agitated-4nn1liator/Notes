- The circular linked list is a linked list in which all nodes form a circle. 
- The initial and last nodes in a circular linked list are linked to each other, forming a circle.
- There is no NULL at the end.
## Types of Circular Linked List
1. **Singly Circular Linked List**
- The last node of a circular Singly linked list contains a pointer to the beginning node of the list. 
- We go around the circular singly linked list till we get back to where we started. 
- There is no beginning or finish to the circular singly linked list. 
- There is no null value in the next section of any of the nodes.
![[singly-circular-linked-list.png | center | 450]]

2. **Doubly Circular Linked List**
- Circular Doubly Linked List has properties of both doubly linked list and circular linked list in which two consecutive elements are linked or connected by the previous. 
- Last node points to the first node by the next pointer and the first node points to the last node by the previous pointer
![[doubly-circular-linked-list.png | center | 500]]
## Insertion Operation in Circular Linked List
**Insertion at the start:**
- Store the address of the current first node in the `newNode` (i.e. directing the `newNode` to the current first node).
- Point the last node to the `newNode` (i.e., making `newNode` as head).

**Insertion between two nodes:** Happens in a similar fashion as compared to a normal linked list
- Insert `newNode` after the first node.
- Travel to the supplied node (let this node be p). 
- Direct the next of `newNode` to the node next to p and put the address of `newNode` at next of p

**Insert at the end:**
- Insert the address of the head node to the next of `newNode` (making `newNode` the last node).
- Make `newNode` the final node by pointing the current last node to `newNode`.
## Deletion in a Circular Linked List
**Delete single node:**
- If the node to be destroyed is the sole node, free the node's memory and store NULL in the final node.

**Delete last node:**
- If the last node is to be eliminated, locate the node preceding the last node (let it be temp). 
- Save the address of the node following the last node(Head node) in temp free the memory of the last make temp as the last node.

**Delete any other node:**
- If any additional nodes are to be removed, go to the node to be deleted (in this case, node 2).
- Let the node before node 2 be temp. 
- Store the address of the node next to 2 in temp free the memory of node 2.