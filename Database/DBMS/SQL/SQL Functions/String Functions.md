# `CONCAT()`
- It is used to concatenate (combine) two or more strings into one string. 
- It is useful when we want to merge fields like first and last names into a full name.

**For example,**
```sql
SELECT CONCAT('John', ' ', 'Doe') AS FullName;
-- Output: John Doe
```
# `CHAR_LENGTH() / CHARACTER_LENGTH()`
- It returns the length of a string in characters

**For example,**
```sql
SELECT CHAR_LENGTH('Hello') AS StringLength;
-- Output: 5
```
# `UPPER()` And `LOWER()`
- They convert the text to uppercase or lowercase, respectively. 
- They are useful for normalizing the case of text in a database.

**For example,**
```sql
SELECT UPPER('hello') AS UpperCase;  
SELECT LOWER('HELLO') AS LowerCase;
-- Output:
-- HELLO
-- hello
```
# `LENGTH()`
- It returns the length of a string in bytes. 
- This can be useful for working with multi-byte character sets.

**For example,**
```sql
SELECT LENGTH('Hello') AS LengthInBytes;
-- Output: 5
```
# `REPLACE()`
- It replaces occurrences of a substring within a string with another substring. 
- This is useful for cleaning up data, such as replacing invalid characters or formatting errors.

**For example,**
```sql
SELECT REPLACE('Hello World', 'World', 'SQL') AS UpdatedString;
-- Output: Hello SQL
```
# `SUBSTRING() / SUBSTR()`
- It is used to extract a substring from a string, starting from a specified position.

**For example,**
```sql
SELECT SUBSTRING('Hello World', 1, 5) AS SubStringExample;
-- Output: Hello
-- start index is 1 and both start and end indices are inclusive
```
# `LEFT()` And `RIGHT()`
- They allow you to extract a specified number of characters from the left or right side of a string, respectively. 
- It is used for truncating strings for display.

**For example,**
```sql
SELECT LEFT('Hello_World', 5) AS LeftString;  
SELECT RIGHT('Hello_World', 6) AS RightString;
-- Output:
-- Hello
-- _World
```
# `INSTR()`
- It is used to find the position of the first occurrence of a substring within a string. 
- It returns the position (1-based index) of the substring. 
- If the substring is not found, it returns 0.

**For example,**
```sql
SELECT INSTR('Hello World', 'World') AS SubstringPosition;
-- Output: 7
```
# `TRIM()`
- It removes leading and trailing spaces (or other specified characters) from a string. 
- By default, it trims spaces but can also remove specific characters using `TRIM(character FROM string)`.

**For example,**
```sql
SELECT TRIM(' ' FROM '  Hello World  ') AS TrimmedString;
-- Output: Hello World
```
# `REVERSE()`
- It reverses the characters in a string.

**For example,**
```sql
SELECT REVERSE('Hello') AS ReversedString;
-- Output: olleH
```
# `SUBSTRING_INDEX()`
- It’s one of the most useful string functions when you need to split or extract parts of a string based on a delimiter.
- It returns a substring from a string before a specified number of occurrences of a delimiter.

**Syntax**
```sql
SUBSTRING_INDEX(str, delimiter, count)
```
where,
- `str`: The original string.
- `delimiter`: The character or substring used to split.
- `count`: Determines how many times to search for the delimiter. Positive count returns everything before the delimiter and a negative count returns everything after the delimiter.
## Examples
**Extract username from email**
```sql
SELECT SUBSTRING_INDEX('someone@hotmail.com', '@', 1) AS username;
-- Output
-- someone
```
- Because `count = 1`, it returns everything before the first `@`.

**Extract domain from email**
```sql
SELECT SUBSTRING_INDEX('someone@hotmail.com', '@', -1) AS domain;
-- Output
-- hotmail.com
```
- Negative count means it returns everything after the last `@`.

**Extract first two parts of a string**
```sql
SELECT SUBSTRING_INDEX('apple,banana,cherry,date', ',', 2) AS result;
-- Output
-- apple,banana
```
- It returns everything before the second comma.

**Extract last two parts of the string**
```sql
SELECT SUBSTRING_INDEX('apple,banana,cherry,date', ',', -2) AS result;
-- Output
-- cherry,date
```
- Negative count returns everything after the second comma from the end.
# `ASCII()`
- It returns the ASCII value of a single character.

**For example,**
```sql
SELECT ASCII('t');
-- Output: 116
```
# `CONCAT_WS()`
- It stands for "Concatenate With Separator." 
- It allows us to join multiple strings with a specific separator between them.

**For example,**
```sql
SELECT CONCAT_WS('_', 'Hello', 'World');
-- Output: Hello_World
```
# `FIND_IN_SET()`
- It returns the position of a value within a comma-separated list.
- It follows 1-based indexing.
- It returns 0 if the value is not found in the list.

**For example,**
```sql
SELECT FIND_IN_SET('b', 'a, b, c, d, e, f');
```
# `FORMAT()`
- It is used to format a number as a string in a specific way, often with commas for thousands or with a specific number of decimal places.

**For example,**
```sql
SELECT FORMAT(0.981 * 100, 'N2') + '%' AS PercentageOutput;
-- Output: ‘98.10%’
```
# `POSITION()`
- It finds the position of the first occurrence of a specified character in a string.

**For example,**
```sql
SELECT POSITION('e' IN 'Hello World');
-- Output: 2
```
# `REPEAT()`
- It repeats a string a specified number of times.

**For example,**
```sql
SELECT REPEAT('Hello', 2);
-- Output: HelloHello
```
# `RPAD()`
- pads the right side of a string with specified characters to a fixed length.

**For example,**
```sql
SELECT RPAD('Hello', 8, '0');
-- Output: Hello000
```
# `RTRIM()`
- It removes trailing spaces from the right side of a string. 

**For example,**
```sql
SELECT RTRIM('Hello    ');
-- Output: Hello
```
# `SPACE()`
- It generates a string consisting of a specified number of spaces.

**For example,**
```sql
SELECT SPACE(7);
-- Output: '       '
```
# `STRCMP()`
- It compares two strings and returns an integer value based on their lexicographical comparison.
- 0 if both strings are equal.
- A negative value if `string1` is less than `string2`.
- A positive value if `string1` is greater than `string2`.

**For example,**
```sql
SELECT STRCMP('google.com', 'geeksforgeeks.com');
-- Output: 1
```