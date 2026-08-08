# Some Pre-defined Constants
## Minimum and Maximum Values
In Java, `Integer.MIN_VALUE` and `Integer.MAX_VALUE` are constants defined in the Integer class. They represent the minimum and maximum values that can be stored in a 32-bit signed integer.

`Integer.MIN_VALUE`:
- It is the smallest value that an `int` variable can hold.
- It is defined as (-2)^31, which is equivalent to -2147483648.
- It is useful in cases when you need to initialize a variable to ensure that any integer value will be larger. **For example,** when finding the largest number.

`Integer.MAX_VALUE`: 
- It is the largest value that an `int` variable can hold.
- It is defined as 2^31, which equals 2147483647.
- It is useful in cases when you need to initialize a variable to ensure that any integer value will be smaller. **For example,** when finding the smallest number.
# Methods Provided by the Integer Class in JAVA
## `Integer.parseInt()`
- It is a static method in java used to convert the String representation of a numeric data into a primitive integer type (int).

The `Integer.parseInt()` has 2 different variants:
- `public static int parseInt(String s)`: It parses the string as a signed decimal integer (base 10).
- `public static int parseInt(String s, int radix)`: It parses the string according to the specified `radix` (base). The `radix` must be between 2 and 36.

**Important Considerations:**
- A `NumberFormatException` is thrown if the string does not contain a parsable integer or the value is outside of the standard 32-bit integer. It is recommended to use a try-catch block to handle such cases.
- The string can include an optional sign (+ or -) for positive or negative values.
- `Integer.parseInt()` returns a primitive `int`, whereas `Integer.valueOf()` returns an `Integer` object.