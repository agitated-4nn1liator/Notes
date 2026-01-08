# Synchronous Programming 
- It is a type of programming in which code execution occurs in a single, sequential order.
- When a synchronous method is called, program waits for method to complete before continuing to execute the next line of code.
- This is why it is also known as blocking architecture.
- This means that the program will block, or pause, until the method completes.
# [[Asynchronous Programming]]
- It is an efficient approach towards activities that are blocked or whose access is delayed.
- If an activity is blocked like this in a synchronous process, then the complete application waits and it takes more time.
- The application stops responding.
- Using the asynchronous approach, the applications continue with other tasks as well.
![[Synchronous VS Asynchronous Programming.png | center | 650]]

| **Synchronous**                             | **Asynchronous**                                            |
| ------------------------------------------- | ----------------------------------------------------------- |
| Blocking                                    | Non-blocking                                                |
| Single threaded                             | Can be multi-threaded                                       |
| Simple to understand                        | Complex                                                     |
| May result in UI freezes                    | Can improve UI responsiveness                               |
| Limited to the capabilities of a single CPU | Can take advantage of multiple CPU cores                    |
| Exceptions are raised immediately           | Exceptions can be wrapped in a task and can be raised later |
| Does not use tasks                          | Uses tasks to represent `async` unit of work                |
## Asynchronous Programming Patterns
There are 3 patterns for implementing asynchronous programming in .NET:
- Asynchronous Programming Model (APM)
- Event-Based Asynchronous Pattern (EAP)
- Task-Based Asynchronous Pattern (TAP)

All of these patterns are used in .NET to provide asynchronous programming support.
Task-Based Asynchronous Pattern (TAP) is the most widely used pattern in .NET applications.
### Asynchronous Programming Model (APM)
- Input/Output operations are normally slower than other processing applications.
- Synchronous programming is when threads need to wait until an I/O operation has completed.
- When threads can continue to execute without waiting for an operation to complete, we say that threads can perform asynchronous I/O.
- Asynchronous programming allows some portions of code to be executed on separate threads.
- This is referred to as Asynchronous Programming Model (APM).
- APM uses the `IAsyncResult` interface as its design pattern.
- It's also called `IAsyncResult` pattern.

Below is the APM version of `ImportEmployeeData` method signature:
```C#
public class EmployeeImport
{
	public IASyncResult BeginImportEmployeeData(Employee employee, AsyncCallback callback, object state);
	public int EndImportEmployeeData(IAsyncResult asyncResult);
}
```
### Event-Based Asynchronous Programming (EAP)
- The class that supports EAP will have Asynchronous version of method.
- Class will have one or more methods named `<em>MethodName</em>Async`.
- It may also have `MethodNameCompleted` event which will be raised when the asynchronous method completes processing.
- There is a corresponding cancel method `<em>MethodName</em>` to cancel process in the middle.
- This is a standard pattern which hides the complexity of asynchronous execution of any method.

Using a class that supports this pattern can allow you to:
- perform time-consuming tasks, such as downloads and database operations without interrupting your application.
- execute multiple operations simultaneously, receiving notifications when each completes.
- wait for resources to become available without stopping ("blocking") your application.
- communicate with pending asynchronous operations using events and delegates model.

Below is the EAP version of `ImportEmployeeData` method signature:
```C#
public class EmployeeImport
{
	public void ImportEmployeeDataAsync(Employee employee);
	public event ImportEmployeDataCompletedEventHandler ImportCompleted;
}
```
### Task-Based Asynchronous Programming (TAP)
- This is the recommended model of asynchronous programming introduced in .NET 4.5.
- It uses newly introduced keywords `async` and `await` in C# 5.0.
- This pattern provides a non-blocking framework.
- In this approach, long running requests don't block the current thread, which can continue doing next set of tasks till the time `async` request completes.
- Async methods by convention use Async as suffix, meanwhile `await` keyword pauses the execution and asynchronously waits for the awaited task to complete.
**For example:** `<MethodName>Async` will be the asynchronous version of `<MethodName>` method.
- .NET Framework 4.5 has incorporated a lot of existing classes with Async version.
- For example, `CopyToAsync`, `ReadAsync` and `WriteAsync` methods in `System.IO.Stream` class.

Below id the TAP version of `ImportEmployeeData` method signature:
```C#
public class EmployeeImport
{
	public Task<int> ImportEmployeeDataAsync(Employee employee);
}
```