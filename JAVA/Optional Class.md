**Package:** `java.util.Optional`
**Declaration:**
```java
public final class Optional<T>
extends Object
```
- An optional object in java is a container object that may or may not contain a non-null value.
- Its primary purpose is to provide a better alternative to handle null references, helping to avoid `NullPointerException`.

>[!Quote]
>Optional is a container object which may or may not contain a non-null value… it is introduced to avoid too many null checks and to make facts about value presence explicit to developers.
# Method Summary
| **Method**                   | **Description**                                                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `Optional.empty()`           | Returns an empty optional object.                                                                                                  |
| `Optional.of(value)`         | Creates an optional object containing the specified non-null value. If the specified value is null, throws `NullPointerException`. |
| `Optional.ofNullable(value)` | Creates an optional that can be empty if the value is null, or contains the specified non-null value.                              |
| `isPresent()`                | Returns `true` if the optional contains a value, `false` otherwise.                                                                |
| `get()`                      | Retrieves the value if present, throws `NoSuchElementException` otherwise.                                                         |
| `ifPresent(Consumer)`        | If a value is present, invokes the specified consumer with the value, otherwise do nothing.                                        |
| `orElse(other)`              | Returns the value if present, otherwise returns `other`.                                                                           |
| `orElseGet(Supplier)`        | Returns the value if present. otherwise computes/returns a value from a Supplier.                                                  |
| `orElseThrow(Supplier)`      | Throws a custom exception, if the value is absent.                                                                                 |
| `map(Function)`              | Transforms the contained value if present and wraps it back in an Optional.                                                        |
| `flatMap(Function)`          | Flattens nested `Optionals` by applying a function returning Optional.                                                             |
**Example Usage:**
```java
Optional<String> name = Optional.ofNullable(getUserName());
name.ifPresent(n -> System.out.println(n));
String safeName = name.orElse("Default Name");
```
