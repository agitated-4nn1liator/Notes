- The `IEnumerable` interface represents a collection of elements that can be iterated (looped) over. 
- It is the fundamental interface for all collections in the `System.Collections` and `System.Collections.Generic` namespaces, such as `List<T>`, `Array`, and `Dictionary`.
- The primary purpose of `IEnumerable` is to enable the use of the foreach loop, which abstracts the underlying mechanics of moving through a collection.

`GetEnumerator()` - The interface defines a single method, `GetEnumerator()`, which returns an `IEnumerator` object. The enumerator is responsible for tracking the current position during iteration (using `Current`, `MoveNext()`, and `Reset()` methods/properties).

**Example of implimenting `IEnumerable`**
```C#
using System;
using System.Collections;
using System.Collections.Generic;


class IEnumerableExample {
    private static void Main() {
        PlayerStats stats = new PlayerStats();
        foreach(Stat stat in stats) {
            Console.WriteLine(stat.name);
        }
    }
    
    public class Stat {
        public string name;
        public int value;
    }
    
    public class PlayerStats : IEnumerable<Stat> {
        public Stat dex = new Stat{name = "Dexterity", value = 12};
        public Stat str = new Stat{name = "Strength", value = 9};
        public Stat wis = new Stat{name = "Wisdom", value = 11};
        
        public IEnumerator<Stat> GetEnumerator() {
            yield return dex;
            yield return str;
            yield return wis;
        }
        
        IEnumerator IEnumerable.GetEnumerator() {
            return GetEnumerator();
        }
    }
}
```
# `yield return` Statement
- The yield return statement in C# provides a way to implement an iterator without creating a temporary collection, enabling lazy evaluation and efficient memory usage. 
- It returns elements one at a time as they are requested by the consuming code (e.g., a foreach loop) and preserves the method's state between iterations.
- A method using yield return must have a return type of `IEnumerable`, `IEnumerable<T>`, `IEnumerator`, or `IEnumerator<T>`.
- It cannot be used within try-catch blocks, although it can be used in a try block that has a finally block (the finally block logic is guaranteed to run when the iteration finishes or is disposed).
- It cannot be used in methods with ref or out parameters, in anonymous methods, or in lambda expressions.

