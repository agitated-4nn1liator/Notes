- Java reflection API provides classes and interfaces in `java.lang.reflect` package that allow java programs to examine and manipulate java classes, interfaces, fields and methods at runtime.
- It enables introspection and modification of an application's structure and behavior during execution.

> Java Reflection is a powerful feature in Java that enables a program to inspect and manipulate its own structure and behavior at runtime. 
> This means you can dynamically examine and interact with classes, interfaces, fields, and methods during program execution, rather than only at compile time.

**Key Features of Reflection API:**
- **Inspecting classes and objects:** Information about classes (such as name, modifiers, `superclass`, interfaces, etc.) and their members can be obtained at runtime.
- **Accessing fields and methods:** Reflection allows you to read and modify fields, and to invoke methods, regardless of their access modifiers.
- **Working with annotations:** Reflection lets you examine annotations present on classes, methods, fields, and other elements at runtime.
- **Working with `Arrays` and `Enums`:** The API also provides tools to inspect and manipulate arrays and enumerations dynamically.

**Common use cases of reflection:**
- **Frameworks and Libraries (such as Spring, `JUnit`):** Automatically discovering and invoking methods annotated in a certain way.
- **Dependency Injection:** Creating and wiring up objects at runtime.
- **Serialization/deserialization:** Mapping between Java objects and other representations (like JSON).
# `Field`
[Official Documentation](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Field.html)

**Package:** `java.lang.reflect.Field`

**Declaration:**
```java
public final class Field
extends AccessibleObject
implements Member
```
- Field class is a core part of the Reflection API.
- The Field class in java represents (stores) a single field (member variable) of a class or interface.
- It allows you to retrieve information about a field, such as its name, type, modifiers, and annotations.
- Using a field object, you can read or modify the value if a field on a given object at runtime, regardless of its access modifier.
## Common Methods
| **Methods**                     | **Description**                                     |
| ------------------------------- | --------------------------------------------------- |
| `getName()`                     | Returns the name of the field                       |
| `getType()`                     | Returns the type (class) of the field               |
| `getModifiers()`                | Returns the java language modifiers for the field   |
| `get(Object obj)`               | Gets the value of the field on the specified object |
| `set(Object obj, Object value)` | Sets the value of the field on the specified object |
| `setAccessible(true)`           | Allows access to private or protected fields        |
**Example usage:**
```java
Field field = Person.class.getDeclaredField("firstName");
field.setAccessible(true); // allows access if the field is private
String value = (String) field.get(person); // read value
field.set(person, "John"); // set value
```

**How to retrieve fields?**
- `Class.getDeclaredFields()` - to get the fields declared in the class regardless of their visibility.
- `Class.getFields()` - to get only the public fields, including those inherited from the super-classes.
# `ReflectionUtils`
[Official Documentation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/util/ReflectionUtils.html)
- `ReflectionUtils` is a utility class provided by several frameworks to simplify common tasks when working with JAVA's reflection API.
- It is designed to make it easier to find, access and manipulate fields and methods of classes at runtime.
- It abstracts away much of the boilerplate code required when using Java's reflection API directly.
- It provides a consistent way to deal with checked exceptions thrown during reflection.
## Key Methods
`findField<?> clazz, String name`
- Finds a field with the given name in the given class or its super-classes.
****
`makeAccessible(Field field)`
- Makes a field accessible, bypassing Java language access checking.
****
`setField(Field field, Object target, Object value)`
- Sets the value of the field on the given target object.
****
`getField(Field field, Object target)`
- Gets the value of the field from the given object.
****
`findMethod(Class<?> clazz, String name, Class<?>...paramTypes)`
- Finds a method with the specified name and parameters in the given class or its super-classes.
****
`invokeMethod(Method method, Object target, Object...args)`
- Invokes a method on the given object with the specified arguments.

**Example usage:**
```java
Field field = ReflectionUtils.findField(Entity.class, "name");
ReflectionUtils.makeAccessible(field);
ReflectionUtils.setField(field, entity, "newValue");
```
### `ReflectionUtils.findField()`
- It is used to find a field with the specified name (and optionally type) in a given class or its super-classes.
- It searches the class and its super-classes for the field matching the provided name (and optionally type).
- Returns the Field object if found, or `null` if not found.

**Signature:**
```java
@Nullable
public static Field findField(Class<?> clazz, @Nullable String name)
```
**OR,**
```java
public static Field findField(Class<?> clazz, @Nullable String name, @Nullable Class<?> type)
```

**For example;**
```java
Field field = ReflectionUtils.findField(MyClass.class, "name");
```
### `ReflectionUtils.setField()`
- It sets the value of the filed on a given object, even if the field is private or protected.
- It sets the value of the field represented by the `Field` object on the target object to the specified value.
- If the field is not accessible, you should first call `ReflectionUtils.makeAccessible(field)` method.
- It handles primitive types and wraps/unpacks values as needed.
- It does not support setting `static final` fields.

**Signature:**
```java
public static void setField(Field field, @Nullable Object target, @Nullable Object value)
```

**Example usage:**
```java
Field field = ReflectionUtils.findField(MyClass.class, "name");
ReflectionUtils.makeAccessible(field);
ReflectionUtils.setField(field, myObject, "Alice");
```
## Nested Interfaces
- `FieldCallback`: Allows you to define an action to perform on each field in a class hierarchy.
- `FieldFilter`: Lets you filter which fields should be operated on.
- `MethodCallback`/`MethodFilter`: Similar to the above, but for methods.
