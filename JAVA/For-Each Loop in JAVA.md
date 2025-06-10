- It is an enhanced for-loop.
- It provides a simplified approach to iterate over elements of the array or a collection (like an `ArrayList`).
- It was introduced in JAVA 5 and provides a clean and more readable syntax compared to the traditional for loop.

**Syntax:**
```java
for(dataType item : arrayOrCollection) {
	// code block to be executed for each item
}
```
In the above syntax;
- `dataType` is the type of elements in the array or collection.
- `item` is the variable that holds the current element during each iteration.
- `arrayOrCollection` is the name of the array or collection you are iterating over.
# Limitations
1. **No index access:** The index of the current element can not be accessed directly which can be a drawback if you wish to know the current position of the element in the array.
2. **Modification restrictions:** You can not directly modify the values of the array within a for-each loop. For any modifications in the value, you would need to use a for-loop instead. For-each loop is only used to iterate over the array.
3. **Forward-iteration only:** For-each loop only allows forward iteration. You can not access elements in reverse or skip any elements while iterating through the array or collection.