[Official Documentation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html)
**Package:** `org.springframework.http`

**Definition:** `Class ResponseEntity<T>`, where `T` is the body type.
```java
public class ResponseEntity<T>
extends HttpEntity<T>
```
- It is a flexible class in Spring Boot used to represent the entire HTTP response, including [[HTTP Status Codes]], headers, and body.
- It allows you to fully control what is sent back to the client from the REST controller methods.

**Key features:**
- **Generic response body:** The `<T>` parameter means the response body can be of any type - String, custom DTO, list, map, or even null.
- **Status code control:** You can set any status code, making the REST API response more expressive.
- **Custom headers:** You can also add custom HTTP headers to the response, such as authentication tokens, pagination info, or custom metadata.

**Example usage:**
```java
@GetMapping("/employee/{id}")
public ResponseEntity<Object> getEmployee(@PathVariable Long id) {
    Optional<Employee> employee = employeeRepository.findById(id);
    if (employee.isPresent()) {
        return ResponseEntity.ok(employee.get()); // 200 OK with employee data
    } else {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                             .body("Employee not found"); // 404 Not Found with error message
    }
}
```
# Nested Classes And Interfaces
`static interface ResponseEntity.BodyBuilder`
- Defines a builder that adds a body tot he response entity.
****
`static interface RespponseEntity.HeadersBuilder<B extends ResponseEntity.HeadersBuilder<B>>`
- Defines a builder that adds headers to the response entity.
# Constructor Summary
`ResponseEntity(HttpStatusCode status)`
- Create a Response entity with only a status code.
****
`ResponseEntity(MultiValueMap<String, String> headers, HttpStatusCode status)`
- Creates a response entity with headers and a status code.
****
`ResponseEntity(T body, HttpStatusCode status)`
- Creates a response entity with a body and status code.
****
`ResponseEntity(T body, MutiValueMap<String, String> headers, int rawStatus)`
- Creates a response entity with a body, headers and a raw status code.
****
`ResponseEntity(T body, MultiValueMap<String, String> headers, HttpStatusCode status)`
- Creates a response entity with a body, headers and a status code.

**For example;**
```java
return new ResponseEntity<>(DTO, HttpStatus.CREATED);
```
**Or,** you can also use the factory methods:
```java
return ResponseEntity.status(HttpStatus.CREATED).body(DTO);
```
# Common Methods

| **Modifier and Type**                     | **Method**              | **Description**                                                                         |
| ----------------------------------------- | ----------------------- | --------------------------------------------------------------------------------------- |
| `HttpStatusCode`                          | `getStatusCode()`       | Return the HTTP status code of the response.                                            |
| `static ResponseEntity.BodyBuilder`       | `accepted()`            | Cerates a builder with an ACCEPTED status.                                              |
| `static ResponseEntity.BodyBuilder`       | `badRequest()`          | Creates a builder with a BAD_REQUEST status.                                            |
| `static ResponseEntity.BodyBuilder`       | `created(URI location)` | Creates a new builder with a CREATED status and a location header set to the given URI. |
| `static ResponseEntity.BodyBuilder`       | `internalServerError()` | Create a builder with an INTERNAL_SERVER_ERROR status.                                  |
| `static ResponseEntity.HeadersBuilder<?>` | `noContent()`           | Create a builder with a NO_CONTENT status.                                              |
| `static ResponseEntity.HeadersBuilder<?>` | `notFound()`            | Creates a builder with NOT_FOUND status.                                                |
| `static ResponseEntity.BodyBuilder`       | `ok()`                  | Creates a builder with the status set to OK.                                            |
| `static <T> ResponseEntity<T>`            | `ok(T body)`            | A shortcut for creating a response entity with the given body and  status set to OK.    |
# `ResponseEntity.notFound().build()`
- It is a concise way, in Spring Boot, to create an HTTP response with status code 404 (Not Found) and no response body.
- `ResponseEntity.notFound()` creates a builder with status code 404 (Not Found).
- `.body()` finalizes the response, producing a response entity with status 404 and an empty body.
- This method is commonly used in REST controllers to indicate that a requested resource does not exist in the system.

**For example;**
```java
@GetMapping("/users/{id}")
public ResponseEntity<User> getUser(@PathVariable Long id) {
    Optional<User> user = userRepository.findById(id);
    if (user.isPresent()) {
        return ResponseEntity.ok(user.get());
    } else {
        return ResponseEntity.notFound().build();
    }
}
```
