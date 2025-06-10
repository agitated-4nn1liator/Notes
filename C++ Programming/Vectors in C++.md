* Vectors are dynamic arrays. They have the ability to resize themselves automatically when an element is inserted or deleted.
* Vector elements are stored in contiguous memory locations so they can be accessed and traversed using iterators.
* In vectors, data is inserted at the end.
* Inserting at the end of the array takes differential time as sometimes the array may need to be extended.
* Removing last element takes a constant time as no resizing happens.
* Inserting or erasing an element at the beginning or in the middle takes linear time.
# Declaration of vectors in C++
* `std::vector` in C++ is a class template that contains the vector container and its member functions.
* It is defined inside `<vector>` header file.
* **Syntax:**
```C++
std::vector<dataType> vectorName;
```
# Vector Initialization
## Initialization using List
* It is done with the vector declaration.
* A list of elements is passed to the vector constructor to create a vector with the specified elements.

**For example:**
```C++
vector<int> demoVar({1, 2, 3, 4, 5});
```
## Initialization with a single value
* This initialization is also done at the declaration of the vector.
* We specify the size of the vector and then initialize every element of the vector with the same value.

**For example:**
```C++
int size = 5;
int value = 0;
vector<int> demoVar(size, value);
```
## Initialization from another vector
* This initialization is also done at the time of vector declaration.
* This initialization is used to create a copy that is an exact copy of another vector.

**For example:**
```C++
int size = 5;
int value = 0;

vector<int> demoVar(size, value);
vector<int> demoVar2(demoVar);
```
# Functions of Vectors
`begin()`:
* Returns a bidirectional iterator pointing to the first element.
* No parameters are passed.

**For example:**
```C++
#include<iostream>
#include<vector>

using namespace std;
int main(){
	int size = 5;
	int value = 0;
	
	vector<int> demoVar(size, value);
	
	int num = *demoVar.begin();
	
	cout << num;
	return 0;
}
```
The output of the above code will be:
```Shell
0
```
`end()`:
* Returns a bidirectional iterator pointing to the theoretical element that follows the last element in the vector.
* It doesn't take any parameters.

**For example:** using `vector.begin()` and `vector.end()` to iterate over the vector.
```C++
#include<iostream>
#include<vector>

using namespace std;
int main(){
  vector<int> demoVar({1, 2, 3, 4, 5});

  for(auto it = demoVar.begin(); it != demoVar.end(); it++)
  {
    cout << *it << " ";
  }
  return 0;
}
```

The output of the above code will be:
```Shell
1 2 3 4 5
```
`rbegin()`:
* Returns a reverse iterator pointing to the last element in the vector.
* It moves from last to first element.
`rend()`:
* Returns a reverse iterator pointing to the theoretical element preceding the first element in the vector (considered as reverse end).
`size()`: 
* Returns the number of elements in the vector.
`max_size()`:
* Returns the maximum number of elements that the vector can hold.
`capacity()`:
+ Return the size of the storage space currently allocated to the vector expressed as number of elements.
`resize(n)`:
+ Resizes the container so that it contains 'n' number of elements.
`empty()`:
+ Returns whether the container is empty or not.
`vector[g]`:
* Returns a reference to the element at position 'g' in the vector.
`at[g]`:
+ Also returns a reference to the element at the position 'g' in the vector.
`front()`:
- Returns a reference to the first element in the vector.
`back()`:
- Returns a reference to the last element in the vector.
`assign()`:
- It assigns a new value to the vector elements by replacing the old ones.

**For example:**
```C++
#include<iostream>
#include<vector>

using namespace std;
int main(){
  vector<int> demoVar({1, 2, 3, 4, 5});

  demoVar.assign(6, 10);

  for(auto it = demoVar.begin(); it != demoVar.end(); it++)
  {
    cout << *it << " ";
  }

  return 0;
}
```
The output of the above code will be:
```Shell
10 10 10 10 10 10
```
`push_back()`:
- It pushes the element into a vector from the back.
`pop_back()`:
- It is used to pop or remove elements from a vector from the back.
`insert()`:
- It inserts new elements before the element at the specified position.

**For example:**
```C++
#include<iostream>
#include<vector>

using namespace std;
int main(){
  vector<int> demoVar({1, 2, 3, 4, 5});

  demoVar.assign(6, 10);

  demoVar.insert(demoVar.begin() + 3, 5);

  for(auto it = demoVar.begin(); it != demoVar.end(); it++)
  {
    cout << *it << " ";
  }

  return 0;
}
```
The output of the above code will be:
```Shell
10 10 10 5 10 10 10
```
`erase()`:
- It is used to remove elements from a container from the specified position or range.
`swap()`:
- It is used to swap the contents of one vector with another vector of same type.
- Sizes may differ.
`clear()`:
- It is used to remove all the elements of the vector container.
