Time and space complexity help evaluate the efficiency of the algorithm.
# Notations
**Big O Notation:**
- Big O notation gives an **upper bound** on the growth rate of an algorithm's runtime or space requirements, representing the worst-case scenario.
- Formally, f(n) is O(g(n)) if there exist constants c and N₀ such that f(N) ≤ cg(N) for all N > N₀.
- Big O provides an inclusive upper bound.

> Big O Notation gives an inclusive upper bound whereas small o notation gives a more strict upper bound.

**Big Omega Notation:**
- Big Omega notation describes the **lower bound** of an algorithm's complexity, indicating the best-case scenario.
- Formally, f(n) is Ω(g(n)) if there exist constants c and N₀ such that f(N) ≥ cg(N) for all N > N₀.
- It specifies the asymptotic lower bound for a function f(n).

**Big Theta Notation:**
- Big Theta notation provides a **tight bound** on an algorithm's complexity, as it covers both the upper and lower bounds, representing the average-case performance.
- Formally, f(n) is Θ(g(n)) if f(n) is O(g(n)) and f(n) is Ω(g(n)).
- It describes the exact asymptotic behavior.

**Key Differences:**

| **Notation** | **Bound Represented** | **Case Represented** |
| ------------ | --------------------- | -------------------- |
| Big O        | Upper bound           | Worst-case           |
| Big Theta    | Tight bound           | Avergae-case         |
| Big Omega    | Lower bound           | Best-case            |
# Time Complexity
- It describes how the execution time of an algorithm scales with the input size.
- Time complexity typically refers to the worst-case scenario, which guarantees the maximum time taken for any input.

**Big O Notation:**
- It provides an upper limit on the time needed for an algorithm in worst-case scenario.

**Types of Time Complexity:**
- *Constant time`O(1)`:* The execution time remains constant, irrespective of the input size.
- *Logarithmic time `O(log n)`:* The execution time increases logarithmically with the input size, as seen in binary search.
- *Linear time `O(n)`:* The execution time increases linearly with the input size, such as finding an item in an unsorted list.
- *Quadratic time `O(n^2)`:* The time increases quadratically with the input size, common in algorithms with nested loops.
- *Exponential time `O(2^n)`:*  The execution time doubles with each addition to the input data set, typical for algorithms computing all possible combinations.
# Space Complexity
- Space complexity refers to the amount of auxiliary memory space an algorithm requires to run as a function of the input size.

**Big O Notation:** 
- Similar to time complexity, space complexity uses Big O notation to provide an upper bound on space requirements in the worst-case scenario.
# Differences Between Time And Space Complexity
|                      | **Time Complexity**                                      | **Space Complexity**                                                   |
| -------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------- |
| **What it measures** | Execution time for an algorithm relative to input size   | Memory usage of an algorithm relative to input size                    |
| **Focus**            | Amount of time an algorithm takes to complete            | Amount of memory (RAM) an algorithm requires for execution             |
| **Efficiency**       | Efficiency in terms off time                             | Efficiency in terms of memory usgae                                    |
| **Determination**    | Primarily determined by the size of the input data       | Primarily determined by the auxiliary variable size                    |
| **Optimization**     | Reducing the number of computational operations or steps | Minimizing the amount of memory needed for data storage and processing |
# Time Space Trade-off
- There is often a trade-off between space and time complexities.
- Using extra space or caching can reduce the time it takes to retrieve data.
- Examples of algorithms that illustrate this trade-off include merge sort, quick sort, and bubble sort.
- Merge sort has higher space complexity but similar time complexity compared to quick sort, while bubble sort has lower space complexity but higher time complexity

