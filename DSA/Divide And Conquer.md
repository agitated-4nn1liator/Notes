- It is a fundamental algorithm design paradigm used to solve complex problems by breaking them down into simple subproblems.
- This approach involve three major steps: divide, conquer and combine.

**Steps of the divide and conquer algorithms:**
1. **Divide:** The original problem is divide into simpler subproblems. This division keeps on going recursively until the subproblems are simple enough to be solved directly.
2. **Conquer:** Each of the subproblem is solved independently, often using recursion. If a subproblem is small enough, it can be solved directly without any further divisions.
3. **Combine:** The solutions form the subproblems are then combined to form a solution to the original problem.

**Characteristics:**
- **Recursion:** The divide and conquer technique relies heavily on [[Recursion]], where a function calls itself again and again until the base case is hit to solve smaller instances of the original problem.
- **Independence of subproblems:** Each subproblem should be independent, meaning solving one should not affect the others.
- **Base Case:** The process continues until it reaches a base case, where the subproblem can be solved directly without any further divisions.

**Examples of Divide and Conquer:**
Following algorithms utilize the divide and conquer technique:
- **Merge Sort:** This sorting algorithm divides the array into 2 halves, recursively sorts each half and then merges the sorted halves. (see [[Sorting Algorithms]])
- **Quick Sort:** Similar to merge sort but decides a pivot element and partitions the array around that pivot.
- **Binary Search:** A search algorithm that divides a sorted array n half to locate the target value efficiently.
- **Strassen's algorithm:** An efficient method of matrix multiplication that reduces the number of necessary multiplications.