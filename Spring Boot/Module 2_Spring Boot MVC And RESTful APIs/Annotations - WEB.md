# `@RestController`
- The `@RestController` annotation in **Spring** is a specialized version of the **`@Controller`** annotation that is used to define **RESTful web services** in Spring applications. 
- It is typically used in **Spring MVC** to handle HTTP requests and responses in a **REST API**.

It is a meta-annotation which combines two annotations:
1. `@Controller` - Marks a class as a Spring MVC controller.
2. `@ResponseBody` - Indicates that the return value of each method in the controller will be automatically converted to the body of the HTTP response (as JSON or XML, depending on the request).
# `@PathVariable`
- It is used to extract values from the URI(Uniform Resource Identifier) path.
- It is typically used when you want to extract dynamic values from the URL, such as an ID, `username`, or any other variable in the URL.
- It used for `RESTful` URLs where the path parameters are passed as part of the URL.

**For example;**
```java
@GetMapping("/users/{userId}")
public User getUserById(@PathVariable Long userId) {
	return userService.findUserById(userId);
}
```
Here, the `userId` value is extracted from the **path** `/users/{userId}` and passed into the method.

**Parameters:**
`name` (optional)
- Used to specify the name of the path variable that corresponds to the method parameter.
- If the name of the method parameter and the path variable match, the `name` attribute is not necessary.
- However, if the names differ you can use the `name` attribute to explicitly map them.

**For example:**
```java
@GetMapping("/users/{id}")
public User getUser(@PathVariable(name = "id") Long userId) {
    return userService.findUserById(userId);
}
```
Here, `id` is the path variable, but the method parameter is named `userId`. We use the `name` attribute to link them.
# `@RequestParam`
- It is used to extract the query parameters or form parameters from the URL.
- It is commonly used in GET requests but can also be used in POST requests with form data.
- It is used to extract data from the query string in a URL or from form submissions in POST requests.

**For example;**
```java
@GetMapping("/users")
public List<User> getUsers(@RequestParam String name, @RequestParam int age) {
	return userService.findUserByNameAndAge(name, age);
}
```
Here, `name` and `age` are query parameters like `/users?name=John&age=30`.

**Parameters:**
`value`
- It allows you to specify the name of the request parameter.
- If the name of the query parameter and the method parameter match, the `value` attribute is optional.

**For example;**
```java
@GetMapping("/users")
public List<User> getUsers(@RequestParam(value = "username") String userName) {
	return userService.findUserByName(userName);
}
```
Here, the query parameter `username` maps to the method parameter `userName`.
****
`name` (alternative to `value`)
- Similar to value, this attribute allows you to specify the name of the query parameter.
- `value` and `name` are interchangeable and either of them can be used. `value` is most commonly used.

**For example'**
```java
@GetMapping("/users")
public List<User> getUsers(@RequestParam(name = "username") String userName) {
    return userService.findUsersByName(userName);
}
```
****
`defaultValue`
- Provides a default value for the parameter if it is not provided in the request.
- The default value is used if the query parameter is missing in the URL.
- The default value is always a string, so you might need to convert for other data types.

**For example;**
```java
@GetMapping("/users")
public List<User> getUsers(@RequestParam(value = "age", defaultValue = "25") int age) {
    return userService.findUsersByAge(age);
}
```
****
`required`
- Specified whether the request parameter is mandatory.
- - If `required` is set to `true` (which is the default), an exception (`MissingServletRequestParameterException`) will be thrown if the parameter is not present in the request.
- If `required` is set to `false`, the parameter is optional. If the parameter is missing, the method will use the `defaultValue` (if provided), or `null` (for objects).

**For example;**
```java
@GetMapping("/users")
public List<User> getUsers(@RequestParam(value = "age", required = false) Integer age) {
    return userService.findUsersByAge(age);
}
```
Here, if `age` is not provided, the parameter will be `null`, and the method can handle it accordingly.