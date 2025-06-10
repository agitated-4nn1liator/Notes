In C#, the equivalent of [[Vectors in C++]], is the `List<T>` class from the `System.Collections.Generic` namespace.
# Dynamic Sizing
* C++ `std::vector` is a dynamic array that can resize itself automatically when elements are added or removed. It manages memory internally.
* C# `List<T>` can also dynamically resize. It provides methods to add, remove and manipulate elements while handling memory management automatically.
# Type Safety
* C++ `std::vector` is a template class, allowing you to create vectors of any data type. For example; `std::vectoe<int>` or `std::vector<string>`.
* C# `List<T>` is a generic class, allowing you to specify the type of elements it will hold. For example; `List<int>` or `List<string>`.
# Common Operations
Both `std::vector` and `List<T>` support similar operation.
## Adding elements
* `C++`: `vector.push_back(value);`
* `C#`: `list.Add(value);`
## Accessing Elements
* `C++`: `value = vector[index];`
* `C#`: `value = list[index];`
## Removing Elements
* `C++`: `vector.erase(vector.begin() + index);`
* `C#`: `list.Remove(index);`
# Performance Considerations
* C++ `std::vector` have lower overhead due to lower-level memory management and can be more efficient in scenarios, especially with custom allocators.
* C# `List<T>` incurs some overhead due to it being a managed type, it is generally efficient for most applications. C# also provides additional features such as LINQ for querying and manipulating collections.

**For example:**
* C++ `std::vector`
```C++
#include<iostream>
#include<vector>

using namespace std;
int main()
{
    vector<int> demoVar;
    for (int i = 0; i < 5; i++)
    {
        demoVar.push_back(i + 1);
    }

    for (int i = 0; i < 5; i++)
    {
        cout << demoVar[i] << " ";
    }

    cout << endl;

    cout << "Rmoving elemnts at 0 and 1 index: " << demoVar[0] << " and " << demoVar[1] << endl;

    demoVar.erase(demoVar.begin() + 0);
    // After removing first element, new array is formed with the second element of the first array being the first element of the second array
	// Therefore removing the 0th index element again
    demoVar.erase(demoVar.begin() + 0);

    for (int i = 0; i < 3; i++)
    {
        cout << demoVar[i] << " ";
    }
    return 0;
}
```
The output of the above code will be:
```Shell
1 2 3 4 5 
Rmoving elemnts at 0 and 1 index: 1 and 2
3 4 5
```
* C# `List<T>`
```C#
List<int> demoVar = new List<int>();

for(int i=0; i<5; i++)
{
    demoVar.Add(i + 1);
}

for(int i=0; i<5; i++)
{
    Console.Write(demoVar[i] + " ");
}
Console.WriteLine();

Console.WriteLine("Removing elements at 0 and 1 index: " + demoVar[0] + " and " + demoVar[1]);
// Removing first two elements
demoVar.RemoveAt(0);
// After removing first element, new array is formed with the second element of the first array being the first element of the second array
// Therefore removing the 0th index element again.
demoVar.RemoveAt(0);

for(int i=0; i<3; i++)
{
    Console.Write(demoVar[i] + " ");
}
Console.WriteLine();
```
The output of the above code will be:
```Shell
1 2 3 4 5
Removing elements at 0 and 1 index: 1 and 2
3 4 5
```
