# What is Recursion
- Recursion is a method of solving a computational problem where the solution depends on the solutions to smaller instances of the same problem.
- It is similar to the [[Principle of Mathematical Induction]].
- We need to know the base case at which we have to stop the recursion for the problem.
- It is a programming technique where a function calls itself to solve a problem by breaking it down smaller more manageable problems.

**Example to demonstrate recursion:**
![[Recursion-example.jpg | center | 550]]
**Example to demonstrate the function calls in recursion:**
![[recursion-flow.jpg | center | 550]]
## Key Concepts of Recursion
1. **Recursive Function:** It is a function that includes a call to itself directly or indirectly (calls another function which ultimately calls the original function).
2. **Base Case:** Every recursive function must include a base case under which the recursion stops. This prevents the method from calling itself indefinitely which would have led to a stack overflow error.
3. **Recursive Case:** It includes the logic for calling the function again with modified parameters. This part of the problem defines how the problem can be broken down into smaller instances of itself.
4. **[[Call Stack]]:** Each time a recursive function calls itself, a new layer in the call stack is added. After the function reaches the base case, the value is returned and the layers are removed from the stack in reverse order.

**Example to demonstrate recursion:**
```java
int factorial(int n) {
    if (n == 0) {
        return 1; // Base case
    } else {
        return n * factorial(n - 1); // Recursive case
    }
}
```
## Advantages and Disadvantages
**Advantages:**
- **Simplicity:** Recursive solutions can be simpler to understand than their iterative counterparts.
- **Natural fit for certain problems:** Problems like tree traversals, combinational problems, and certain algorithms(like quicksort and merge sort) are naturally recursive.

**Disadvantages:**
- **Performance:** Recursive functions can be less memory efficient due to overhead from multiple function calls and increased memory usage on the call stack.
- **Risk of infinite recursion:** Without a proper base case, recursive functions can lead to stack overflow error.
# Understanding Iteration
Iteration is a programing technique that involves repeated execution of as block of code until a specific condition is met.
**Types of iteration:**
- **Count-controlled iteration:** This type of iteration is used when the number of iterations are known beforehand. For example a `for` loop iterates a specific number of times.
- **Conditional iteration:** This type continues executing until a certain condition becomes false. The classic example is a `while` loop.

**Control Structures:**
Iteration is typically implemented using control structures such as loops:- 
- **For Loop**: Executes a block of code a predetermined number of times.
- **While Loop**: Continues executing as long as a specified condition holds true.
- **Do-While Loop**: Similar to the while loop but guarantees at least one execution of the loop body before checking the condition.

**Termination condition:** Every iterative process must have a termination condition to prevent infinite loops. This condition specifies when the iteration should stop, ensuring that the program can proceed beyond the loop.

**State Change:** Typically, each iteration involves changing the state of variables or conditions. This change helps in making progress towards meeting the termination criteria.
