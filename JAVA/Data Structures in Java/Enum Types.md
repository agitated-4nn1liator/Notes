- Enums (short for Enumerations) are a special data type in java used to define a collection of named constants.
- They are ideal when you need to have a set of fixed possible values, such as days of the week, directions, or menu options.
## Key Features
**Declaration**
- Enums are declared using the `enum` keyword.
- Enum constants are typically written in upper case and are separated by commas, because they are constants.

**For example;**
```java
enum Level {
	LOW, MEDIUM, HIGH
}
```
****
**Usage**
- You can assign an `enum` constant to a variable of the `enum` type which can be then used in control flow statements, such as `switch` or `if-else`.

**For example;**
```java
Level myLevel = Level.MEDIUM;
System.out.println(myLevel); 
// output: MEDIUM
```
****
**Iteration**
- The static `values()` method returns an array of all `enum` constants, allowing you to loop through them.

**For example;**
```java
for(Level level : Level.values()) {
	System.out.println(level);
}
//Output:
// EASY
// MEDIUM
// HARD
```
****
**Enums as Classes**
- Enums in java can have fields, constructors and methods, similar to classes.
- Each `enum` constant can even have its own data and behavior.

**For example;**
```java
enum Size {
    SMALL, MEDIUM, LARGE;

    public String getSize() {
        switch (this) {
            case SMALL: return "Small Size";
            case MEDIUM: return "Medium Size";
            case LARGE: return "Large Size";
            default: return "Unknown Size";
        }
    }
}
```
- In the above code, `getSize()` is a method defined inside of the `enum`.
- `this` refers to the current `enum` constant on which the method is called.
****
**Type Safety**
- Enums provide compile-time type safety.
- A variable of an `enum` type can only be assigned one of its pre-defined constants.
****
**Can not extend other classes**
- All `enums` implicitly extend `java.lang.Enum` and can not extend anu other class.
# Enum Class
**Package:** `java.lang.Enum`
**Declaration:**
```java
public abstract class Enum<E extends Enum<E>>
extends Object
implements Comparable<E>, Serializable
```
- It is the common base class for all java enumeration types.
- Every `enum` you define in java implicitly extends this abstract class.
- Since `Enum` is an abstract class, it can not be directly instantiated.
## Constructor Summary
Enum class only has a single constructor:
```java
protected Enum(String name, int ordinal)
```
However, it is only used internally by the compiler to create `enum` constants.
## Method Summary
| **Modifier And Type**        | **Method**                                | **Description**                                                                                                                                     |
| ---------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `int`                        | `compareTo(E o)`                          | Compares this `enum` with the specified object for order.                                                                                           |
| `boolean`                    | `equals(Object other)`                    | Returns true if the specified object is equal to this `enum` constant.                                                                              |
| `Class<E>`                   | `getDeclaringClass()`                     | Returns the Class object corresponding to this `enum` constant's `enum` type.                                                                       |
| `int`                        | `hashCode()`                              | Returns a hash code for this `enum` constant.                                                                                                       |
| `String`                     | `name()`                                  | Returns the name of this `enum` constant, exactly as declared in its `enum` declaration.                                                            |
| `int`                        | `ordinal()`                               | Returns the enumeration of this enumeration constant (its position in the `enum` declaration, where the initial constant is assigned an ordinal 0). |
| `String`                     | `toString()`                              | Returns the name of this `enum` constant, as contained in the declaration.                                                                          |
| `static <T extends Enum<T>>` | `valueOf(Class<T> enumType, String name)` | Returns the `enum` constant of the specified `enum`  type with the specified name.                                                                  |
