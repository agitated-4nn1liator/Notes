`Nullables` allow value types to support null values in addition to their normal range of values.
# Nullable Value Types
- By default, C# value types (like `int`, `bool`, `double`, `DateTime`, etc.) cannot be assigned null. 
- Nullable value types, introduced in C# 2.0, allow them to hold their usual values or null.

**Syntax:**
```C#
int? nullableInt = null;
double? temperature = 20.5;
bool? isAvailable = null;
```
**Properties and Methods:**
- `HasValue`: A read-only boolean property that is true if the variable contains a non-null value, and false otherwise.
- `Value`: A read-only property that returns the assigned value. If `HasValue` is false, accessing Value throws an `InvalidOperationException`.
- `GetValueOrDefault()`: Returns the assigned value if it has one, otherwise it returns the default value of the underlying type (e.g., 0 for `int?`, false for `bool?`).

