- The call stack is a fundamental data structures in java which is used to keep track of method calls during the execution of a program.
- It operates on the principle of **Last In, First Out (LIFO)**. This means that the most recently called method will be the first to complete execution and removed from stack.

**Structure of the call stack:**
The call stack is composed of stack frames where each frame corresponds to a method call. When a method is invoked, a new stack frame is created and pushed onto the call stack. 
This stack frame contains several key components:
- **Local Variables:** Variables defined within the method.
- **Method Arguments:** Parameters passed to the method.
- **Return Address:** The point in the code where control should return after the method execution is complete.
- **Caller's Stack Frame Information:** Details about the previous method call that led to this invocation.

**Functionality of the call stack:**
When a method is called:
- A new stack frame is pushed onto the call stack.
- The program executes the method's code.
- Upon completion, the stack frame is popped off, and control returns to the previous frame using the return address stored in it.

**Visual representation of the call stack:**
```text
Initial State:
|   |
|   |
|   |

After calling Method A:
|   |
|   |
| A |
|___|

After Method A calls Method B:
|   |
| B |
| A |
|___|

After Method B completes:
|   |
|   |
| A |
|___|

After Method A completes:
|   |
|   |
|   |
|___|

```
# Implications of Call Stack
- With [[Recursion]], the depth of the call stack can lead to specific issues.
- If too many methods are called without returning (i.e., too many frames are added), it can result in a stack overflow error.
- This occurs when the limit of stack frames exceeds what is allocated for that thread.
## Stack Overflow Error
- Stack overflow is a runtime error which happens when the call stack exceeds the allocated memory limit.
- This typically occurs due to excessive or indefinite recursive calls.
- Declaring large local variables, such as large arrays or objects within methods can also consume significant stack space. If the total size of these variables exceed the stack limit, it can also cause stack overflow error.
