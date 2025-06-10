It is the ability of different parts or units of program, algorithm, or problem to be executed out-of-order or in partial order, without affecting the outcome.
* It is the ability of the program to perform multiple tasks simultaneously, but not necessarily in parallel.
* It allows for efficient execution of tasks by  managing task dependencies and communication between tasks.

**Key concepts:**
1. **Concurrency vs Parallelism:** Concurrency focusses on managing tasks and dependencies while parallelism focusses on actual parallel execution of tasks.
2. **Shared memory and message passing:** These are two common models of concurrent programming. In shared memory, multiple processes or threads share a common memory space, while in message passing,  processes communicate through messages.
3. **Synchronization:** Synchronization in concurrent programming helps prevent data inconsistency and race conditions. It is achieved using synchronization primitives such as locks, semaphores and monitors.
>[!Race Condition]
>A race condition is an undesirable situation that occurs when a device or system attempts to perform two or more operations at the same time, but because of the nature of the device or system, the operations must be done in the proper sequence to be done correctly.

4. **Immutability:** Using immutable data structures and objects (a piece of data in the database that can't be deleted or modified) can help reduce the likelihood of data race and other concurrency related issues.
5. **Testing and Debugging:** Concurrency can be challenging to test and debug due to non-determinism, where program may produce different results in different runs. It is essential to test with a variety of scenarios and inputs to catch issues like data races, deadlocks or livelocks.

**Benefits:**
* Improved performance by distributing tasks across multiple processing units.
* Enhanced responsiveness as long-running or blocked tasks run in the background while others continue.
* Effective resource utilization, leading to improved system performance.

**Challenges:**
* Increased complexity in design, writing, debugging and maintaining programs.
* Resource contention as threads or processes compete for scarce resources.
* Platform dependency, where concurrent programs may require modifications or optimization to run efficiently on various platforms.

