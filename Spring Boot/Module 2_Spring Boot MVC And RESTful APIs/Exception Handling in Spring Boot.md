**Benefits Of Exception Handling**
- Prevent application crashes.
- Provide user friendly error responses.
- Facilitate debugging and maintenance.
- Ensure constant error handling across the application.
# Handling Exceptions
- Use `@ExceptionHandler` to handle specific exceptions in controllers.
- Use `@RestControllerAdvice` for global exception handling.
- Return appropriate HTTP status codes and error messages.
- Use custom error response class to provide structured error details.

In Spring Boot, there are multiple ways we can handle exceptions.
1. **Handling exception inside the controller:**
Let's say we have controller named `EmployeeController`. Inside the `EmployeeController` class, we can define an `@ExceptionHandler` to handle exceptions that occur within that specific controller.
**For example;**
```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {
	@ExceptionHandler(NoSuchElementException.class)  
	public ResponseEntity<String> handleEmployeeNotFound(NoSuchElementException ex) {  
	    return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);  
	}
}
```
This approach will handle all the `NoSuchElementException` that are thrown my methods of `EmployeeController`. However, using this approach will lead to redundant code in the application.
****
2. **Handling Exceptions Globally:**
To reduce code redundancy, we can use global exception handlers.
To create your own global exception handlers, create a new package named `advices`. In the `advices` package, create a `GlobalExceptionHandler` class.
This class will act as the global exception handler and will contain all the methods to handle exception throughout the application.
**Example:**
```java
@RestControllerAdvice  
public class GlobalExceptionHandler {  
    @ExceptionHandler(NoSuchElementException.class)  
    public ResponseEntity<String> handleResourceNotFound(NoSuchElementException ex) {  
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);  
    }  
}
```
## Exception Handling - Annotations
### `@ExceptionHandler(ExceptionType.class)`
- This annotation is used to define custom exception handling logic for specific exceptions thrown in your application - especially in controller layers.
- It marks a method as one that will handle a specific type of exception thrown during the processing of a web request.

**Basic Syntax:**
```java
@ExceptionHandler(ExceptionType.class)
public ResponseEntity<?> handleException(ExceptionType ex) {
    // Handle the exception and return a response
}
```

**Parameters:**
```java
@ExceptionHandler(value = { ExceptionType1.class, ExceptionType2.class })
```
- It only takes a single list of parameters (`value`).
- It defines the type(s) of exceptions the method should handle.
- You can handle one or more exception types in a single method.
- If no exception class is specified, Spring tries to infer it from the method parameter.

**Handling implicit exception type:**
```java
@ExceptionHandler
public ResponseEntity<String> handleGeneric(Exception ex) {
    return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("Something went wrong.");
}
```
### `@RestControllerAdvice`
It is a specialized annotation type that in Spring combines the following annotations:
- `@ControllerAdvice` - for global exception handling, data binding, and model enhancements across multiple controllers.
- `@ResponseBody` - which ensures that returned values are serialized to JSON (or other formats) as the response body.

Together, they make `@RestControllerAdvice` ideal for REST APIs, where you want centralized exception handling and the responses should be returned as JSON or XML.

**Example usage:**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleAllExceptions(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                             .body("Something went wrong!");
    }
}
```

**Key Benefits:**

| **Feature**             | **Description**                                            |
| ----------------------- | ---------------------------------------------------------- |
| **Global Handling**     | Applies to all controllers by default (can be scoped)      |
| **JSON Responses**      | Automatically returns JSON without needing `@ResponseBody` |
| **Cleaner Controllers** | Remove repetitive `try-catch` blocks from the controllers  |
| **Custom Error Format** | Enables consistent error structure across the app          |
# Creating Custom Error Messages
We can handle exceptions and return a message along with the response code. However, it is a good practice to return a custom error message to give more details about the kind of error occurred at the server.
To do so, we can create an `ApiError` class inside the `advices` package. This class can contain the details of the error message to be sent back to client.
**For example;**
```java
@Data  
@Builder  
public class ApiError {  
    HttpStatus status;  
    String message;  
}
```
Now, instead of return a Response entity containing only the message string, we can return the `ApiError` object instead.
**For example,**
```java
@RestControllerAdvice  
public class GlobalExceptionHandler {
	@ExceptionHandler(NoSuchElementException.class)
	public ResponseEntity<ApiError> handleResourceNotFound(NoSuchElementException ex) {
		ApiError error = ApiError.builder().status(HttpStatus.NOT_FOUND).message(ex.getMessage()).build();
		return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
	}
}
```
# Implementing A Custom Exception Handler
```java
@ExceptionHandler(MethodArgumentNotValidException.class)  
public ResponseEntity<ApiResponse<?>> handleInputValidationErrors(MethodArgumentNotValidException ex) {  
    List<String> errors = ex.getBindingResult()  
            .getAllErrors()  
            .stream()  
            .map(error -> error.getDefaultMessage())  
            .collect(Collectors.toList());  
  
    ApiError apiError = ApiError.builder()  
            .status(HttpStatus.BAD_REQUEST)  
            .message("Input validation failed")  
            .errors(errors)  
            .build();  
  
    return buildErrorResponseEntity(apiError);  
}
```

**Context**
- The above exception handler is triggered when a `MethodArgumentNotValidException` is thrown - which happens automatically when Spring fails to validate request body parameters.
## Method Breakdown
`@ExceptionHandler(MethodArgumentNotValidException.class)`
- It tells Spring to invoke this method whenever a `MethodArgumentNotValidException` occurs.
****
`public ResponseEntity<ApiResponse<?>> handleInputValidationErrors(MethodArgumentNotValidException ex)`
- The method takes the exception as parameter and returns a structured HTTP response with validation error details.
****
```java
List<String> errors = ex.getBindingResult()
    .getAllErrors()
    .stream()
    .map(error -> error.getDefaultMessage())
    .collect(Collectors.toList());
```
- `ex.getBindingResult()` - Retrieves the `BindingResult` object that holds all validation errors.
- `.getAllErrors()` - Gets a list of all validation errors (both field-specific and object-level).
- `.stream() ... .map(...).collect(...)` - Converts the list into a simple list of error messages as Strings (e.g., `"Name must not be empty"`).
****
```java
ApiError apiError = ApiError.builder()
        .status(HttpStatus.BAD_REQUEST)
        .message("Input validation failed")
        .errors(errors)
        .build();
```
- Creates a custom `ApiError` object (likely a custom class) with fields `status`, `message` and `errors`.
****
```java
return buildErrorResponseEntity(apiError);
```
- Calls a helper method (`buildResponseEntity()`) to create a standard `ResponseEntity<ApiResponse<?>>` object.
- Returns the structured error response to the client.
