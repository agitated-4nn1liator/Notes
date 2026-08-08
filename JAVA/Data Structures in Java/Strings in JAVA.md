- In JAVA, a `String` is an object that represents a sequence of characters.
- It acts as an array of characters.
- The implementation of the `String` is provided in the `lava.lang.String` class.
# Characteristics of String in Java
**Immutable:** 
- `String` objects after their creation can not be modified. For creating a mutable string we have to use [[String Builder]] class in java.
- Any operation that seems to modify the string actually creates a new `String` instance.
- It helps in thread safety and optimizing memory usage.

**Storage:** 
- In java, String literals are stored in a special memory are known as a [[String Constant Pool]].
- When a string is created using the string literal, the JVM checks for the string in the String Constant Pool. If the string already exists, it returns the reference to the pool, otherwise, it creates a new String object.

**Encoding:** Java uses UTF-16 encoding for strings. This means each character is represented using 16-bits.
# String Creation
**String Literals:**
- In java, strings can be created by including the characters within double quotes.

**For example:**
```java
String str1 = "hello";
```
**Using `new` keyword:**
- This method explicitly creates a new string object in the heap memory.

**For example:**
```java
String str1 = new String("hello");
```
## Key differences between string literals and `new String()`
| **Characteristics**     | **String Literals**                                                                       | `new String()`                                                                                                  |
| ----------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **String Pool**         | Always checks against the String Constant Pool.                                           | Doesn't check in the Pool, instead creates a new object.                                                        |
| **Memory**              | Stored in the String Constant Pool.                                                       | Stored in the heap memory.                                                                                      |
| **Equality Check (==)** | Two string literals with the same value will be equal as they refer to the same instance. | Even if two strings have the same value, they will not evaluate to `true` as they point to different instances. |
# String Methods
`length()`
Used to get the length of the string.
**For example:**
```java
String str1 = "hello";
System.out.println(str1.length());
// Output: 5
```
****
`concat()`
- It is used to combine two strings.
- We can also use the `+` operator to achieve the same result.

**For example:**
```java
String str1 = "hello";
String str2 = "world";
String str3 = "demo";

System.out.println(str1.concat(str2) + str3);
// Output: helloworlddemo
```
****
`substring()`
- It is used to extract a portion of the string.

**For example:**
```java
String str1 = "hello";
System.out.println(str1.substring(1,3));

//Output: el
```
****
`toUpperCase()` and `toLowerCase()`
- It is used to convert strings to upper and lower case.

**For example:**
```java
String str1 = "upper";
String str2 = "LOWER";

System.out.println(str1.toUpperCase());
System.out.println(str2.toLowerCase());

// Outut: 
// UPPER
// lower
```
****
`indexOf()`
- It is used to find the index of a character or a substring.
- It finds the first occurrence of the character or a substring within the given string. 
- It performs a left to right search.
- This method is case sensitive.

The syntax of the method is as follows:

1. **For finding the index of a character:**
```java
int indexOf(int ch)
```
Where,
- `ch`: the character to search for or a UNICODE value.
- It returns the index of the first occurrence of the character in the string if the character is found, otherwise, it returns -1.
- It is called with a single character.
- It starts at the beginning of the string and applies a linear search to find the first occurrence of the character within the string.
- If found, the index of that character is returned.
- If not found, -1 is returned.
**For example:**
```java
String str = "Demo String";
System.out.println(str.indexOf("r"));

// Output: 7
```

2. **For finding the index of a character, starting from a specified index:**
```java
int indexOf(int ch, int fromIndex)
```
Where, 
- `ch`: the character to search for or the UNICODFE value.
- `fromIndex`: The index from which the search should begin (inclusive).
- Returns the index of the first occurrence of the specified character relative to the start of the string, starting the search from the given index. If the search doesn't find a match, returns -1.

**For example:**
```java
String str = "Demo String";
System.out.println(str.indexOf("r", 8));

// Output: -1
```
3. **For finding the index of a substring:**
```java
int indexOf(String str)
```
- `str` is the substring to search for.
- Returns the index of the first occurrence of the substring, or -1 if the substring is not found.

**For example:**
```java
String str = "Demo String";
System.out.println(str.indexOf("mo"));

// Output: 2
```
4. **For finding the index of the substring, starting from a specified index:**
```java
int indexOf(String str, int fromIndex)
```
- `str` is the substring to search for.
- `fromIndex` is the index from which the search should begin (inclusive).
- Returns the index of the first occurrence of the specified substring, otherwise, it returns -1 if the search doesn't find a match.

**For example:**
```java
String str = "Demo String";
System.out.println(str.indexOf("mo", 2));

// Output: 2
```
****
`equals()`
To compare the value of 2 strings, we can not use `==` operator as it checks if both strings  are the same object which may or may not be correct depending upon how the strings were created. For more see the creation of strings in java and [[String Constant Pool]].
**For example:**
```java
String str1 = "demo";
String str2 = "demo";
String str3 = new String("demo");

System.out.println(str1 == str2);
System.out.println(str1 == str3);
```
The output of the above code will be:
```shell
true
false
```
Even though the values of all three strings are same, the third will return false when compared to the first two strings.
To compare the values of 2 strings, we use `equals()` method.
- It determines if the strings are identical in terms of character sequence.
- It returns true if both strings contain the same sequence of characters and false otherwise.
- Syntax: `string1.equals(string2)`

**Characteristics:**
- **Case sensitivity:** The comparison is case sensitive. This means that "demo" and "DEMO" will return false.

**Difference from `==` operator:**
The `==` operator checks for the reference equality, meaning whether both references point to the same object. However, `equals()` checks for the value equality.

**Implementation:** 
The `equals()` method is defined in the Object class and is overridden in String class to provide specific functionality for string comparison.
****
`compareTo()`
- It does a [[Lexicographical Comparison of Strings]], meaning it determines the order based on the UNICODE value of their characters.
- It is used to compare 2 strings and determine their relative ordering in dictionary order.
- It returns an integer indicating whether the calling string is greater than, equal to or less than the specified string.
- Its syntax is `int compareTo(String str)`

**Return value:**
- **0:** If both strings are equal.
- **Negative Integer:** If the calling string comes before the specified string in lexicographical order.
- **Positive Integer:** If the calling string comes after the specified string.

**Lexicographical Comparison:** The comparison is based on the Unicode values of each character in the strings. The method compares characters one by one until it finds a difference or reaches the end of one of the strings.

**Case Sensitivity:** The comparison is case-sensitive. For example, uppercase letters have lower Unicode values than lowercase letters, so `"Apple"` would be considered less than `"apple"`.

> **Handling Null values:** If you pass a null reference to `compareTo()`, it will throw a `NullPointerException()`.
> **Empty Strings:** If one string is empty, it is always considered less than any non-empty string.
> **Ignoring Cases:** To compare strings without considering the case differences, use `compareToIgnoreCases()`.

****
`replace()`
- It is used to replace characters or substrings within a string with a new value.
1. **Replace all occurrences of the specified character:**
`String replace(char oldChar, char newChar)`
This method replaces all occurrences of the specified character with the new character in the string.
2. **Replace all occurrences of the specified substring:**
`String replace(CharSequence target, CharSequence replacement)`
This method is used to replace all the occurrences of the specified substring with the new substring.
Both `target` and the `replacement` are of type `CharSequence`, meaning they can be instances of String, `StringBuilder`, or other types implementing the `CharSequence` interface.

> - The `replace()` method does not modify the original string, since strings in java are immutable. It returns a new string with the replacement.
> - It works globally, meaning it replaces all occurrences of the target within the string with the replacement.
> - If the target character or substring is not found, it remains unchanged.
> - If the target is an empty string or the replacement is an empty string, the method will handle it accordingly.

**For example,** consider the following code:
```java
String target = "Hello";
String replaced = target.replace("", "I ");
System.out.println(replaced);
```
The output will be:
```shell
I HI eI lI lI oI
```
> [!Note]
> In Java, when you use `replace` with an empty string as the first argument, it effectively inserts the second argument between every character of the original string (including before the first character and after the last character).

****
`toCharArray()`
- It is a method of `String` class in java that converts a string into an array of characters.
- It is useful in cases where you have to manipulate individual characters of the string.
- **Syntax:** `public char[] toCharArray()`
- It returns an array of characters containing all the original characters in the string.
- The length of this array is similar to that of the original string.
- This method does not take any parameters.

**For example:**
```java
String str = "Hello";
char[] charArr = str.toCharArray();

for(int i = 0; i < charArr.length(); i++) {
	System.out.print(charArr[i] + " ");
}
```
The output of the above code will be:
```shell
H e l l o
```
