# Scalar Functions
- Scalar functions in MySQL are built-in functions that operate on individual values and always return a single value as output, unlike aggregate functions which work on groups of rows. 
- They are applied to each row independently and are commonly used in queries for string manipulation, numeric calculations, date/time handling, and formatting.

**Characteristics of scalar functions**
- *Input:* Accepts one or more arguments (values, columns, or expressions).
- *Output:* Always returns a single value.
- *Row-wise operation:* Each row is processed independently.
- *Usage:* Can be used in SELECT, WHERE, ORDER BY, and other clauses.
## Common Categories Of Scalar Functions
### [[String Functions]]
- `UCASE()` / `UPPER()` - Converts text to uppercase.
- `LCASE()` / `LOWER()` → Converts text to lowercase.
- `LENGTH()` → Returns the length of a string.
- `CONCAT()` → Joins two or more strings.
- `SUBSTRING()` / `MID()` → Extracts part of a string.
### Numeric Functions
- `ROUND()` - Rounds a number to a specified decimal place.
- `ABS()` → Returns the absolute value.
- `CEIL()` / `FLOOR()` → Rounds up or down to the nearest integer.
- `MOD()` → Returns the remainder of division.
### Date And Time Functions
- `NOW()` → Returns the current date and time.
- `CURDATE()` → Returns the current date.
- `CURTIME()` → Returns the current time.
- `DATE_ADD()` / `DATE_SUB()` → Adds or subtracts intervals from a date.
- `DAY()`, `MONTH()`, `YEAR()` → Extracts parts of a date.
### Formatting And Conversion Functions
- `FORMAT()` → Formats a number with commas and decimal places.
- `CAST()` / `CONVERT()` → Converts a value from one data type to another.
## Comparison Between Scalar And Aggregate Functions

| **Feature** | **Scalar Functions** | **Aggregate Functions** |
| -- | -- | -- |
| **Output** | Single value per row | Single value per group |
| **Scope** | Operates on individual values | Operates on sets of rows |
| **Use Case** | Data transformation | Data summarization |
