[Source Article](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-10.0)

**Namespace:** `System.Collecions.Generic`
**Inheritance:** `Object -> Dictionary<TKey, TValue>`

- A `Dictionary<TKey, TValue>` in C# is a generic collection that stores data as a set of unique key-value pairs, allowing for efficient data retrieval (near O(1) time complexity) based on the key. 
- It is part of the `System.Collections.Generic` namespace.

**Key Characteristics**
- Data is stored and accessed using an associated unique key.
- Each key in a dictionary must be unique. Attempting to add a duplicate key will throw an `ArgumentException`.
- Dictionaries use hash tables internally, providing very fast access, insertion, and deletion times (average O(1)) based on the key.
- The order of elements is not guaranteed and can change as items are added or removed.

**Example of Dictionary:**
```C#
using System;
using System.Collections.Generic;
class DictionaryExample {
    private enum ResourceType {
        Stone,
        Wood,
        Gold
    }
  static void Main() {
      Dictionary<ResourceType, int> resourceAmount = new Dictionary<ResourceType, int>();
      
      resourceAmount.Add(ResourceType.Stone, 10);
      resourceAmount.Add(ResourceType.Wood, 12);
      resourceAmount.Add(ResourceType.Gold, 9);
      
      foreach(KeyValuePair<ResourceType, int> keyValuePair in resourceAmount) {
          Console.WriteLine(keyValuePair.Key + ": " + keyValuePair.Value);
      }
  }
}
```
**Iterating over the dictionary**
To iterate over the dictionary, we can use `KeyValuePair` as well as an `Enumerator` using the `GetEnumerator()` method of dictionary.
However, we can also follow the following approach:
```C#
using System;
using System.Collections.Generic;
class HelloWorld {
    private enum ResourceType {
        Stone,
        Wood,
        Gold
    }
  static void Main() {
      Dictionary<ResourceType, int> resourceAmount = new Dictionary<ResourceType, int>();
      
      resourceAmount.Add(ResourceType.Stone, 10);
      resourceAmount.Add(ResourceType.Wood, 12);
      resourceAmount.Add(ResourceType.Gold, 9);
      
      foreach(ResourceType resourceType in resourceAmount.Keys) {
          Console.WriteLine(resourceType + ": " + resourceAmount[resourceType]);
      }
  }
}
```
# Constructors

| **Name** | **Description** |
| -- | -- |
| `Dictionary<TKey,TValue>()` | Initializes a new empty instance of the Dictionary class, having the default initial capacity. |
| `Dictionary<TKey,TValue>(IDictioary<TKey,TValue>)` | Initializes a new instance of the dictionary class that contains the copied elements from the specified dictionary. |
| `Dictionary<TKey,TValue>(IEnumerable<KeyValuePair<TKey,TValue>>)` | Initializes a new instance of the Dictionary class that contains elements copied from the specified Enumerables. |
# Properties

| **Name**   | **Description**                                                                           |
| ---------- | ----------------------------------------------------------------------------------------- |
| `Capacity` | Gets the total numbers of elements the internal data structure can hold without resizing. |
| `Count`    | Gets the number of key-value pairs contained in the dictionary.                           |
| `Keys`     | Gets a collection containing the keys in the dictionary.                                  |
| `Values`   | gets a collection containing the values in the dictionary.                                |
# Methods

| **Name**                   | **Description**                                                                                              |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `Add(TKey,TValue)`         | Adds the specified key and value to the dictionary.                                                          |
| `Clear()`                  | Removes all keys and values from the dictionary.                                                             |
| `ContainsKey(TKey)`        | Determines whether the dictionary contains the specified key.                                                |
| `ContainsValue(TValue)`    | Determines whether the dictionary contains a specific value.                                                 |
| `Equals(Object)`           | Determines whether the specified object is equal to the current object.                                      |
| `GetEnumerator()`          | Returns an enumerator that inherits through the dictionary.                                                  |
| `GetType()`                | Gets the type of the current instance.                                                                       |
| `Remove(TKey,TValue)`      | Removes the value with the specified key from the dictionary, and copies the element to the value parameter. |
| `Remove(TKey)`             | Removes the value with the specified key.                                                                    |
| `ToString()`               | Returns a string that represents the current object.                                                         |
| `TryAdd(TKey,TValue)`      | Attempts to add the specified key and value to the dictionary.                                               |
| `TryGetValue(TKey,TValue)` | Gets the value associated with the specified key.                                                            |
 