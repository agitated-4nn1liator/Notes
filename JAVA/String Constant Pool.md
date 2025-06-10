- It is also known as String Intern Pool.
- It is a special memory area in the heap in the JVM(Java Virtual Machine) that stores string literals.

**Definition:** It is a part of the Java heap memory where java stores string literals for reuse.

**String literals:** A sequence of 0 or more characters enclosed within quotation marks.
- When a string literal is created, java checks the String Constant Pool to check if an identical string already exists.
- If the string already exists, the reference to the string is returned instead of creating a new string.

**Memory Efficiency:** It helps in better memory utilization and saves memory by avoiding the creation of multiple copies of identical string objects.

**Interning Strings:** 
- Strings can be explicitly interned using the `intern()` method.
- When `intern()` method is called, it checks to String Constant Pool for the string.
- If it exists, it returns the reference from the pool, if it does not, it adds the string to the pool.
# String Creation
In java, there are 2 major ways of creating strings.
- **String literals:** Stored in the String Constant Pool.
When a new string is created using the string literal, java checks if the string already exists in the pool. If the string exists, a reference to the string is returned. Otherwise, the string is added to the pool.
**For example:**
```JAVA
String str1 = "hello";
String str2 = "hello";
```
Here, both `str1` and `str2` point to the same string object.
- **Using the `new` keyword:** Creates a new object in the heap not in the pool. When a string is created using the `new` keyword, a new string object is created in the heap memory. The existence of the string in the pool is not checked.
**For example:**
```java
String str1 = "hello";
String str2 = new String("hello");
```
Here, both instances of String `str1` and `str2` refer to different String objects.
# Garbage Collection
- As long as the class that created them is loaded, strings in the String Constant Pool are not eligible for garbage creation.
- However, strings created using the `new` keyword are eligible for garbage collection if there are no references to them.
# Performance
Using the String Constant Pool improves performance when multiple identical strings are frequently being used because:
- it reduces memory usage
- it improves cache locality.
# Intern Method
- `intern()` method is provided by `String` class. (Refer [[Strings in JAVA]])
- It is used to ensure that only one instance of each distinct string is stored in the JVM string pool or String Constant Pool.
- When `intern()` is called on a string, it checks whether the string with the same value already exists in the string pool.
- If it exists, the method returns the reference to the pooled string.
- If it doesn't exists in the pool, the string is added to the pool and the reference to this new string is returned.
- We can also say that it returns the interned string or the canonical representation of the string(reference to that string).

>Using `intern()` is helpful in cases where multiple strings with the same values are being used\.
>However, using `intern()` introduces additional performance overhead due to the internal checks and constant modifications of the string pool.

**Signature:**
`public String intern()`
**Returns:**
Interned string

We know that if a string is created using the `new` keyword and another is created directly on the heap using the string constant pool, they won't be equal when compared with `==` operator. 
**Consider the following example:**
``` java
String str1 = new String("Hello");
String str2 = str1.intern();

System.out.println("str1: " + str1);
System.out.println("str2: " + str2);

System.out.println(str1 == str2);
```
The output of the above code will be:
```shell
str1: Hello
str2: Hello
false
```
This is because, the first string, `str1`, is not interned and its copy doesn't exist in the string constant pool.
**Now, consider the following example:**
```java
String str1 = new String("Hello").intern();
String str2 = str1.intern();

System.out.println("str1: " + str1);
System.out.println("str2: " + str2);

System.out.println(str1 == str2);
```
The output of the above code will be: 
```shell
str1: Hello
str2: Hello
true
```
This is because `str1` is interned and its copy is added to the string pool and `str2` uses that same instance of "Hello" that `str1` is using. Therefore, upon comparison with `==` operator, they evaluate to `true`.
## Working of `intern()` method
- The method is called to put the string into the String Constant Pool(SCP) explicitly.
- Before creating a new object in the SCP, JVM checks whether the already exists in the SCP.
- If the string already exists in the SCP, the reference to that string is returned.

> - A string literal always invokes `intern()` method irrespective of whether it is mentioned at the time of declaration or not.
> - Whenever we create a string object using the `new` keyword, one object is created on the heap outside of the SCP. Another object is created in the SCP if the string literal provide to the `new` keyword doesn't already exist in the SCP.

