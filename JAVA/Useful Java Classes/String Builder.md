- `StringBuilder` is a class that represents a mutable sequence of characters.
- In java, strings are immutable. `StringBuilder` allows for modifications without creating new objects, making it suitable for cases where string manipulation is frequent.
- The `StringBuilder` is not a String object. However, it can be converted into a String object by using the `toString()` method.
- **Syntax:** 
```java
public final class StringBuilder
	extends Object
		implements Serializable, CharSequence
```

**Key Features of String Builder:**
1. **Mutability:** Since `StringBuilder` is mutable, you can modify its content without creating a new instance every time a change is made.
# Constructors
**Default constructor:**
`StringBuilder sb = new StringBuilder();`
This creates an empty string builder with an initial capacity of 16 characters.

**Capacity constructor:**
`StringBuilder sb = new StringBuilder(int capacity);`
This initialize a string builder with the specified capacity.

**String constructor:**
`StringBuilder sb = new StringBuilder(String str);`
This initializes a string builder with the contents of the specified string.
# Methods
The `StringBuilder` class provides various methods for string manipulation.

`append()`
- Adds a string or other data types at the end of the sequence.
- **For example:** `sb.append("demo");`
****
`insert()`
- Inserts a character or a string at the specified index.
- `sb.insert(index, "string");`
****
`delete()`
- Removes character from the specified start and end indices.
- `sb.delete(startIndex, endIndex);`
****
`deleteCharAt()`
- Removes the character at the specified index.
- `sb.deleteCharAt(index);`
****
`reverse()`
- Reverses the sequence of characters in the `StringBuilder`.
- `sb.reverse()`
****
`length()`
- Returns the current length of the string builder.
****
`capacity()`
- Returns the current capacity or the amount of space allocated for the characters in the string builder.
# Capacity
1. **Default Capacity:** When a `StringBuilder` is created without specifying the capacity, it starts with a default capacity off 16 characters.
2. **Dynamic Resizing:** As the size of the string builder grows, its capacity increases if the number oof characters exceeds its capacity. The new capacity is calculated using the formula: *New Capacity = (Old Capacity + 1) X 2*. This implies that if the current capacity is exhausted, it will double its size plus one additional characters space.
3. **Using `ensureCapacity()`:** You can explicitly set a minimum capacity using the `ensureCapacity(int minimumCapacity)` method. If the current capacity is less than `minimumCapacity`, the internal buffer will be resized accordingly.

