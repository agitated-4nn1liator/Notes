- In java, memory allocation is primarily divided into 2 categories - Stack and Heap memory.
- Stack memory in java is used to store local variables, method calls and reference data during program execution.
- Heap memory is used to store objects and dynamic data allocated at runtime.
# Stack Memory
- Used for storing local variables, method calls, and object references during program execution.
- Follows a LIFO (last-in-first-out) order for allocation and deallocation.
- Each thread in java gets its own stack memory.
- Memory is automatically allocated and deallocated when methods are called and returned, programmers do not manage this process.
- Stack memory is limited in size and is cleared when the method execution completes.
- If the stack is exceeded, a `StackOverflowError` occurs (such as, due to deep recursion).
# Heap Memory
- Used for storing objects created at runtime.
- Objects within the heap memory are accessible globally within the application as long as the references exist in the memory.
- Memory allocation is dynamic and can grow or shrink as needed during the program execution.
- In java, memory management for the heap memory is handled by the JVM through automatic garbage collection, which reclaims memory from objects that are no longer referenced by the application.
- Heap memory is larger than the stack memory and persists for the lifetime of the application unless objects are explicitly dereferenced or collected.
# Differences Between Stack And Heap Memory In Java
| **Stack**                                                                       | **Heap**                                                        |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Memory is allocated in a contiguous block.                                      | Memory is allocated in any random order.                        |
| Allocation and deallocation are automatic(handled by the compiler).             | Allocation and deallocation are dynamic.                        |
| Faster access time.                                                             | Slower access time.                                             |
| Limited memory size may lead to shortage issues (such as, `StackOverflowError`) | Can suffer from memory fragmentation due to dynamic allocation. |
| Thread safe, data stored can only be accessed by the owner.                     | Not thread safe, data stored is visible to all threads.         |
| Fixed in size and smaller.                                                      | Size can grow as needed.                                        |
| Uses linear data structure (LIFO).                                              | Uses a hierarchical data structure.                             |
# Programmer's Control Over Memory Allocation In JAVA
- In java, programmers do not have direct control over stack or heap memory allocation and deallocation.
- Stack memory is directly managed by the JVM, programmers can not manually allocate or free stack frames.
- Heap memory allocation is initiated by the programmer (using the `new`) keyword.
- However, deallocation of the heap memory is handled by the garbage collector.
- Unlike, C or C++, java does not provide explicit mechanisms, like `free()` or `delete`, for the programmer to release heap memory.

