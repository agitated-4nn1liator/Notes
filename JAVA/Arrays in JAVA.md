**0 Based Indexing**
- It is a method of indexing / numbering elements in an array or a list where the first element is indexed at 0, the next is at 1, and so on.
- It contrasts with 1-based indexing, where the first element is indexed at 1. It is used in MATLAB and R.
# Arrays
- It is a data structure that contains a list elements of same type placed in a contiguous memory location.
- It allows you to store multiple values of the same type in a single variable.
- They are indexed, meaning each element in the array can be accessed using its position in the array.
- The size of the array is determined when it is created and can not be changed later in the program.
## Declaring Arrays
To declare an array in JAVA, we use the following syntax:
`dataType arrayName[] = new dataType[size]`

There are multiple ways to declare and initialize arrays in java:

**Declaration and Initialization:**
```JAVA
int[] demoArr;  // Declares an integer array

demoArr = new int[5]; // Creates an integer array that can hold 5 elements
```

**Combined Declaration and Initialization:**
```JAVA
int[] demoArr = {1, 2, 3};
```
## Passing Arrays as Arguments
**Reference Passing:** When an array is passed to a function in java, instead of the copy of the data, the reference to the array is passed. This means that any changes to the array within the function will affect the original array.

**Method Declaration:** While declaring a method which will accept an array as an argument, we specify the array type in the parameter list in the following manner:
```JAVA
void demoFun(int[] demoArr) {
	//Method Body
}
```

**Calling the Method:**
While calling the method, we pass the array variable to the function.
```JAVA
int[] demoArr = {1, 2, 3};
demoFun(demoArr);
```
## Accessing Array Elements
**Using the index:** Elements within the array can be accessed using their respective indices individually.
**For example;** 
```JAVA
int[] numbers = {1, 2, 3, 4, 5}; 
int firstElement = numbers[0]; // Accessing the first element 
int lastElement = numbers[numbers.length - 1]; // Accessing the last element
```

**Using a For Loop:** We can also use for loop to iterate over each element of the array.
**For example;**
```JAVA
for(int i = 0; i < numbers.length; i++) {
	System.out.println(numbers[i]);
}
```

**Using a For-Each loop:** [[For-Each Loop in JAVA]] can be used to iterate over each element of the array without explicitly using the indices.
**For example;**
```JAVA
for(int number : numbers) {
	System.out.println(numbers);
}
```
# Array Manipulation
An array in java is a container object that holds a fixed number of values of a single type.
They can hold primitive types(like `int`, `char`, etc.) or objects(like `String`, custom classes) and are indexed starting from 0.
## Properties of Arrays
`length`:
- It returns the number of element in the array.
- It is a built-in property and doesn't require any method call.
**For example;** 
```java
int[] demoArr = {1, 2, 3};
int length = demoArr.length; // length = 3
```
## Methods of Array
In Java, the 'Arrays' class provides static methods for manipulating arrays. To use these methods within our program, we need to import the Arrays class using:
`import java.util.Arrays;`

It provide following methods to manipulate arrays:

`copyOf()`
**Syntax:** `static <T> T[] copyOf(T[] originalArray, int newLength)`
- It creates a new array with a specified length, copying elements of the original array to the new array up to a minimum of the original array length and the specified new length.
**For example;**
```java
import java.util.Arrays;
public class demo {
  public static void main(String[] args) {
    int[] demoArr = {1, 2, 3, 4, 5};
    int[] copyArr = Arrays.copyOf(demoArr, 3);
    System.out.print("demoArr: ");
    for(int num : demoArr) {
      System.out.print(num + " ");
    }  
    System.out.println();
    System.out.print("copyArr: ");
    for(int num : copyArr) {
      System.out.print(num + " ");
    }
  }
}
// Output
// demoArr: 1 2 3 4 5 
// copyArr: 1 2 3 
```

`copyOfRange()`
**Syntax:** `static <T> T[] copyOfRange(T[] originalArray, int from, int to)`
- It creates a new array with the specified range, copying elements from the original array within that range.
- In the new array, the element at the `from` index of original array will be included. However, the element at the `to` index of the original array will not be included.
**For example;**
```java
int[] demoArr = {1, 2, 3 ,4 ,5};
int[] copyArr = Arrays.copyOfRange(demoArr, 1, 4);
// copyArr = {2, 3, 4}
```

`fill()`
**Syntax:** `static void fill(Object[] a, Object val)`
- Sets all elements of the specified array to the specified value.
**For example;**
```java
int[] array = new int[5]; 
Arrays.fill(array, 10); 
// array will be [10, 10, 10, 10, 10]
```

`sort()`
**Syntax:** `static void sort(Object[] a)`
- Sorts the specified array into ascending order.
- Time complexity: `O(nlogn)`
**For example;**
```java
int[] demoArr = {3, 1, 4, 1, 5};
Arrays.sort(demoArr);
// demoArr = {1, 1, 3, 4, 5}
```
It can also take two more parameters to sort the array. These are starting index and ending index.
**For example:**
```JAVA
int[] demoArr = {3, 1, 4, 1, 5};
Arrays.sort(demoArr, 0, 3);
```
The output of the above code will be:
```Shell
1 3 4 1 5
```
> [!Note]
> In the above code, the ending index in non-inclusive.
> This means that only elements at indices 0, 1, and 2 will be sorted in ascending order.

**Using the in-built `sort()` to sort the array in descending array:** To do so, we have to import the Collections class from the `java.util` package.
```java
import java.util.Collections;
```
After that we can use the `reverrseOrder()` method of the Collections class.
**For example:**
```java
Integer[] demoArr = {5, 1, 4, 1, 3};
Arrays.sort(demoArrr, Collections.reverseOrder());
// or
Arrays.sort(demoArr, Collections.reverrseOrrder(), startIndex, endIndex);
```
>[!Note]
>However, the above method only works with the Object Datatypes and not on primitive data types.
>**For example,** if we have to sort an integer array, then instead of using `int`, we have to use `Integer` object.

`equals()`
**Syntax:** `static boolean equals(Object[] a1, Object[] a2)`
- Returns true if the two specified arrays are equal and false otherwise.
**For example;**
```java
int[] demoArr1 = {1, 2, 3};
int[] demoArr2 = {1, 2, 3};
boolean areEqual = Arrays.equals(demoArr1, demoArr2);
// areEqual = true
```

`deepEquals()`
**Syntax:** `static boolean deepEquals(Object[] a1, Object[] a2)`
- Returns true if the two specified arrays are deeply equal to one another and false otherwise.
**For example;**
```java
int[][] demoArr1 = {{1, 2}, {3, 4}};
int[][] demoArr2 = {{1, 2}, {3, 4}};
boolean areEqual = Arrays.deepEquals(demoArr1, demoArr2);
// areEqual = true
```

`binarySearch()`
**Syntax:** `static int binarySearch(Object[] a, Object key)`
- Searches the specified array for the specified key using the binary search algorithm and returns its index.
- If it fails, it returns a negative value(-(insertion point - 1) to be precise).
**For example;**
```java
int[] sortedArray = {1, 2, 3 ,4, 5};
int index = Arrays.binarySearch(sortedArray, 4);
// index = 3
```

**Some more Arrays methods:**

| **Method**       | **Description**                                                                      |
| ---------------- | ------------------------------------------------------------------------------------ |
| `mismatch()`     | Returns the index of the first mismatch between two arrays, or -1 if they are equal. |
| `asList()`       | Converts an array into a fixed-size list backed by the specified array.              |
| `toString()`     | Returns a string representation of the array elements.                               |
| `deepToString()` | Returns a string representation of a multi-dimensional array.                        |
# Auxiliary Arrays
- Auxiliary arrays are additional data structures that are used to support algorithms, particularly in scenarios where temporary storage is required to facilitate operations on primary data.
- They are not directly involved in the computation but serve as helpers to optimize performance, manage complexities and simplify problem-solving.
## Types and Uses of Auxiliary Arrays
1. **Storage for intermediate results:** They can store intermediate results that are computed during the execution of an algorithm.
2. **Prefix sum arrays:** It is an example of an auxiliary array which stores the cumulative sum of the elements within the array. It enables quick calculations of sums over subarrays without needing to repeatedly iterate through the original array.
3. **Error and uncertainty tracking:** In scientific computing, auxiliary arrays can also hold metadata such as uncertainties or errors associated with measurements. This auxiliary data is crucial in interpreting the results but do not belong in the original dataset.
## Characteristics of Auxiliary Arrays
- **Temporary nature:** They are temporary and exist only for the time an algorithm is being executed. After the algorithm finishes its execution, they may be discarded.
- **Space complexity:** The use of auxiliary arrays contributes to the overall complexity of the algorithm.
- **Performance optimization:** Auxiliary arrays help reduce redundant calculations and simplify data management.
# 2D Arrays
- It allows data to be stored in a tabular / matrix form.
- It is useful for applications where data is naturally organized in rows and columns, such as spreadsheets, games, or image processing.
- It is essentially an arrays of arrays.

**Syntax for declaring and initializing 2D arrays in java:**
```java
datatype[][] varName = new int[rows][columns];
```
2D arrays can also be initialized with pre-defined values at the time of their declaration in the following manner:
```java
int[][] matrix = {
	{1, 2, 3},
	{4, 5, 6},
	{7, 8, 9}
};
```
> To iterate through 2D array, you would a loop to iterate over the columns inside another loop which iterates over the rows (nested loops).
## Types of 2D Arrays
### Rectangular Arrays
- All rows have the same number of columns.
- This means each row and column maintains a consistent length, forming a grid-like structure.
- Memory is allocated contiguously for the entire structure, which can lead to better performance due to locality of reference.

![[rectangularArray.png | center | 400]]

**Use cases:**
- Rectangular arrays are commonly used when the dimensions of the data are fixed and known in advance.
- They are heavily used in representing matrices in mathematical computations.
- They are also helpful in storing data in a tabular format where each entry corresponds to a specific row and column.
### Jagged Arrays
- It is also known as ragged array or irregular array.
- It allows for rows of varying lengths to be stored in the form of a 2D array.
- Each row can contain a different number of elements.
- This makes it suitable for scenarios where data doesn't fit in a regular rectangular format.
- In Jagged array, each row is treated as a separate one-dimensional array, leading to non-contiguous memory allocation for different rows.

![[JAVA/Image Assets/jaggedArray.png | center | 550]]

**Declaration and Initialization:**
- Jagged arrays can be initialized in various ways, such as:

```java
int[][] jaggedArray = new int[3][];
jaggedArray[0] = new int[2];
jaggedArray[1] = new int[3];
jaggedArray[2] = new int[1];
```
Or, it can also be initialized as:
```java
int[][] jaggedArray = {
	{1, 2,},
	{3, 4, 5},
	{6}
};
```
**Use cases:**
- They are useful when dealing with datasets that have irregular structure.
- They are useful in storing variable lengths records or lists.
- They are also useful in implementing data structures such as adjacency lists for graphs.
### Rectangular Arrays Vs Jagged Arrays

| **Rectangular Array**                | **Jagged Array**                        |
| ------------------------------------ | --------------------------------------- |
| Fixed Size (same column per row)     | Variable column size                    |
| Contiguous memory allocation         | Non-contiguous memory allocation        |
| Used to implement matrices and grids | Used to implement variable-length lists |
## 2D Arrays in Memory
In memory, 2D arrays can be stored in following manner:
### Row-major
- In row-major order, the elements in the array are stored in contiguous memory locations, row by row.
- This means all elements of the first row are stored sequentially in the memory first, then the elements of the second row and so on.
- Accessing elements in a row-wise manner will be more efficient and faster in row-major order due to better cache performance, as accessing consecutive memory locations is more efficient.

**For example,** consider an array declared as:
```java
int[][] arr = {
	{1, 2, 3},
	{4, 5, 6},
	{7, 8, 9}
};
```
If it follows the row-major order, it will be stored in the memory as:
```text
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```
### Column-major
- In column-major order, the elements of each column are stored in contiguous memory locations. 
- Accessing elements in the column-wise manner can be more efficient in the column-major order due to better cache locality.

**For example,** the column-major order of the same array will look like:
```text
[1, 4, 7, 2, 5, 8, 3, 6, 9]
```
> C and C++ use row-major order to store elements of the 2D array in the memory.
> Fortran uses column-major.

In java, 2D arrays are not necessarily stored contiguously in the memory. When a 2D array of n rows is created in java, it allocates memory for n number of arrays in random fashion.  It looks something like this:
```text
                                   +---------+
                                   |  int[]  |
                                   +---------+
                         +-------> | 0 : int |
+-----------+            |         | 1 : int |
|  int[][]  |            |         | 2 : int |
+-----------+            |         +---------+
| 0 : int[] | -----------+
| 1 : int[] | -----------+
| 2 : null  |			 |		   +---------+
| 3 : int[] | ------+    |         |  int[]  |
+-----------+       |    |         +---------+
                    |    |         | 0 : int |
                    |    +-------> | 1 : int |
                    |              | 2 : int |
                    |              | 3 : int |
                    |              +---------+
                    |
                    |
                    |
					|    	       +---------+
                    |              |  int[]  |
                    |              +---------+
                    + -----------> | 0 : int |
                                   | 1 : int |
                                   | 2 : int |
                                   | 3 : int |
                                   | 4 : int |
                                   | 5 : int |
                                   +---------+
```
