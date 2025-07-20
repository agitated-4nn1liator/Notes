- Use `@RestControllerAdvice` for global API response transformation.
- Implement `@ResponseBodyAdvice<Object>` on your class annotated with `@RestControllerAdvice` to define the custom return type.
- Return appropriate HTTP status codes and error messages.
- You can also return the timestamp of API response.

To transform the API responses, we can return custom `ApiResponse` objects to provide detailed responses to the client.

To transform the API responses, we should follow the following directory structure:
```text
advices
    |---ApiResponse.java
    |---GlobalResponseHandler.java
```

**Why is this useful?**
- **Easier front-end integration:** Frontend apps can expect a predictable response format.
- **Separation of concerns:** 1. Developers don’t need to manually wrap responses in every controller method.
- **Standardizes API responses:** Every controller response will follow a common structure.

# Implementation Example
`ApiResponse.java`

```java
@Data  
public class ApiResponse<T> {  
    @JsonFormat(pattern = "hh:mm:ss dd-MM-yyyy")  
    private LocalDateTime timestamp;  
    private T data;  
    private ApiError error;  
  
    public ApiResponse() {  
        this.timestamp = LocalDateTime.now();  
    }  
  
    public ApiResponse(T data) {  
        this();  
        this.data = data;  
    }  
  
    public ApiResponse(ApiError error) {  
        this();  
        this.error = error;  
    }  
}
```

`GlobalResponseHandler.java`

```java
@RestControllerAdvice  
public class GlobalResponseHandler implements ResponseBodyAdvice<Object> {  
  
    @Override  
    public boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType) {  
        return true;  
    }  
  
    @Override  
    public Object beforeBodyWrite(Object body, MethodParameter returnType, MediaType selectedContentType, Class<? extends HttpMessageConverter<?>> selectedConverterType, ServerHttpRequest request, ServerHttpResponse response) {  
        if(body instanceof ApiResponse) {  
            return body;  
        }  
  
        return new ApiResponse<>(body);  
    }  
}
```

**Purpose:**
- The provided code defines a **global response handler** in a Spring Boot application, using `@RestControllerAdvice` and implementing `ResponseBodyAdvice<Object>`. 
- Its primary purpose is to **wrap every HTTP response** in a consistent response structure (`ApiResponse`) — except when the response is already of type `ApiResponse`.
## Code Breakdown
```java
@RestControllerAdvice
```
- Applies this class globally to all REST controllers.
- It lets you define logic that should apply to all responses (or errors) from controller methods.
****
```java
implements ResponseBodyAdvice<Object>
```
- This interface lets you intercept and customize every response returned by controller methods before it's written to the response body.
****
```java
@Override
public boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType) {
    return true;
}
```
- It always returns true, meaning it will intercept all responses from all controllers.
****
```java
@Override
public Object beforeBodyWrite(Object body, MethodParameter returnType, MediaType selectedContentType,
                              Class<? extends HttpMessageConverter<?>> selectedConverterType,
                              ServerHttpRequest request, ServerHttpResponse response) {
    if(body instanceof ApiResponse) {
        return body;
    }

    return new ApiResponse<>(body);
}
```
- If the response (`body`) is already an instance of the `ApiResponse`, it leaves it unchanged.
- Otherwise, it wraps the original response in an `ApiResponse` object.
