The following code demonstrates how to declare and access each element in a multi-dimensional array in C#.

```C#
using System;

public class MultiDimensionalArrayExample
{
    public static void Main(string[] args)
    {
        int[,] arr = new int [4,4];
        
        for(int i = 0; i < arr.GetLength(0); i++) {
            for(int j = 0; j < arr.GetLength(1); j++) {
                arr[i,j] = j;
            }
        }
        
        for(int i = 0; i < arr.GetLength(0); i++) {
            for(int j = 0; j < arr.GetLength(1); j++) {
                Console.Write(arr[i,j] + " ");
            }
            Console.WriteLine();
        }
    }
}
```

- The `Array.GetLength()` method in C# returns a 32-bit integer representing the number of elements in a specified dimension of an array. 
- This method is primarily used with multidimensional arrays to determine the size of individual dimensions, as distinct from the `Length` property which returns the total number of elements across all dimensions.
- If we used the `Length` property in the above nested loops, we would get the result of total number of cells in the array, i.e. 16.
# Array Of Arrays
Alternatively, we can create an array of arrays. The method to do so is very similar to how normal arrays are created in java.

```C#
using System;
class ArrayOfArraysExample {
  static void Main() {
    int[][] arrayOfArays = new int[5][];
    for(int i = 0; i < arrayOfArays.Length; i++) {
        arrayOfArays[i] = new int[6];
        for(int j = 0; j < arrayOfArays[i].Length; j++) {
            arrayOfArays[i][j] = j;
        }
    }
    
    for(int i = 0; i < arrayOfArays.Length; i++) {
        for(int j = 0; j < arrayOfArays[i].Length; j++) {
            Console.Write(arrayOfArays[i][j] + " ");
        }
        Console.WriteLine();
    }
  }
}
```

> [!Note]
> Using the normal multi-dimensional array will default the values to the default value of the type contained within the array. For example, 0 for `int`.
> However, using array of arrays will default to `null`.
> Using array of arrays enable us to have the functionality of a jagged array.
