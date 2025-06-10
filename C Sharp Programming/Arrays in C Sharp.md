# Understanding the Array class
* The Array class is defined in the `System` namespace.
* It is the base class for arrays in C#.
* It is an abstract base class which can't be inherited.
* However, it provides `CreateInstance` method to construct an array.
* `Systme.Array` class provides methods for creating, manipulating, searching, and sorting arrays, thereby serving as the base class for all the arrays in the common language runtime.
## Array class properties
* `IsFixedSize`: Returns a value if an array has a fixed size or not.
* `Length`: Returns the total number of items in all the dimensions of the array.
* `Rank`: Returns the number of dimensions of the array.
* `SyncRoot`: Returns an object that can be used to synchronize access to the array.
## Array class methods
### `BinarySearch` 
Searches a one-dimensional sorted array for a value, using the binary search algorithm.
### `Clear`
Removes all items of an array and sets a range of items in the array to 0.
**For example;**
```C#
int[] arr = new int[10];
for (int i = 0; i < arr.Length; i++)
{
    arr[i] = i;
}

Console.WriteLine("Before clear op:");
foreach (int i in arr)
{
    Console.Write(i + " ");
}
Console.WriteLine();

Console.WriteLine("After clear op:");
Array.Clear(arr, 4, 4);

foreach (int i in arr)
{
    Console.Write(i + " ");
}
Console.WriteLine();
```
The output of the above code is:
```bash
Before clear op:
0 1 2 3 4 5 6 7 8 9
After clear op:
0 1 2 3 0 0 0 0 8 9
```
**Code Explanation:**
The syntax for the `Clear` method is `void Array.Clear(Array array, int index, int Length)`.
* `Array array` is the array to be cleared.
* `int index` is the starting index of the range to be cleared.
* `int Length` is the number of elements to clear.
### `Clone`
* Creates a shallow copy of the array.
* It duplicates the array's elements and returns a new object that contains those elements.
* It copies the references of the objects in the array rather than the objects themselves.
* Therefore, if the array contains reference types, changes to the objects of the cloned array will reflect in the original array and vice versa.
* The method returns an object type `System.Object`, which needs to be cast to the appropriate array type. 
* The syntax for using the `Clone` method is `(datatype[])array.Clone();`.
**For example;**
```C#
int[] arr1 = new int[2] { 1, 2 };

int[] arr2 = (int[])arr1.Clone();

foreach (int i in arr2)
{
    Console.WriteLine(i); 
}

//Output
//1
//2
```
### `Copy`
Copies a section of one array to another array and performs type casting and boxing as required.
### `CopyTo`
Copies all the elements of the current one-dimensional array to the specified one-dimensional array starting at the specified destination array index.
### `CreateInstance`
Initializes a new instance of the Array class.
### `GetEnumerator`
Returns an `IEnumerator` of the Array.
### `GetLength`
Returns the number of items in an array.
### `GetLowerBound`
Returns the lower bound of an array.
### `GetUpperBound`
Returns the upper bound of an array.
### `GetValue`
Returns the value of the specified item in an array.
### `IndexOf`
Returns the index of the first occurrence of a value in an one-dimensional array or in a portion of the array.
### `Initialize`
Initialize every item of the value-type array by calling the default constructor of the value type.
### `LastIndexOf`
Returns the index of the last occurrence of the value in a one-dimensional array or in a portion of the array.
### `Reverse`
Reverses the order of the items in a one-dimensional array or in a portion of the array.
### `SetValue`
Sets the specified items in the current array to the specified value.
### `Sort`
Sorts the items in the one-dimensional array objects.