- Reflection is the ability of managed code to inspect its own metadata and interact with its types, methods, properties, and other code elements at runtime. 
- This powerful feature, contained within the `System.Reflection` namespace, allows programs to dynamically examine their structure and even modify their behavior.

**Core Concept**
- The key class in C# reflection is the abstract class `System.Type`, which represents type declarations such as classes, interfaces, arrays, and value types. 
- You can obtain a Type object using the `typeof` operator for compile-time known types, or the `GetType()` method for an instance of an object at runtime.

Key classes within the `System.Reflection` namespace include:
- `Assembly`: Represents a reusable, versionable, and self-describing building block of a CLR application (an `.exe` or `.dll` file).
- `Module`: Represents a physical file (like a single DLL) that is part of an assembly.
- `MemberInfo`: The base class for information about members (methods, fields, properties, events).
- `MethodInfo`: Discovers the attributes and provides access to method metadata and implementation details.
- `PropertyInfo` / `FieldInfo`: Discover information about properties and fields, and allow getting or setting their values dynamically.
- `ConstructorInfo`: Provides access to constructor metadata, such as parameters and access modifiers

**Use Cases**
- **Plugin Architectures**: Loading assemblies dynamically at runtime and checking if they implement a specific interface to extend application functionality.
- **Attributes Processing**: Querying custom attributes applied to code elements (classes, methods, properties) to access associated metadata and change program behavior.
- **Serialization/Deserialization**: Libraries like `System.Text.Json` or XML serializers use reflection to inspect object properties and map them to file formats.
- **Dependency Injection (DI) Containers and ORMs**: Frameworks use reflection to automatically discover types, resolve constructors, inject services, and map class properties to database columns.
- **Late Binding**: Invoking methods or accessing properties whose names are only known at runtime, often specified in configuration files.
- **IDE Tools**: Visual Studio's "Properties" window uses reflection to display the properties and events of a selected control.

**Usage Example**
```C#
using System;
using System.Reflection;

class ReflectionExample {
    private static void Main() {
        Type playerType = typeof(Exercise).GetNestedType("Player");
        Console.WriteLine(playerType);
        
        object playerObject = Activator.CreateInstance(playerType);
        MethodInfo myFunctionMethodInfo = playerType.GetMethod("MyFunction");
        myFunctionMethodInfo.Invoke(playerObject, new object[] { });
    }
    
    public class Exercise {
        public class Player {
            public void MyFunction() {
                Console.WriteLine("Function called using reflection!");
            }
        }
    }
}

// Output
// ReflectionExample+Exercise+Player
// Function called using reflection!
```
# Binding Flags
- `BindingFlags` is a bitwise combination of enumeration values used to control the search for members (methods, properties, fields, etc.) and types within an assembly. 
- They act as a filter to specify exactly which members should be returned by methods like `Type.GetMethod()`, `Type.GetProperty()`, or `Type.GetField()`.
## Key `BindingFlags` Categories and Common Values
`BindingFlags` can be categorized into filtering flags (which members to include) and modifier flags (how the search should work). 
### Filtering Flags
- These determine the scope of the search.
- You must specify at least one of Instance or Static, along with at least one of Public or Non-Public to return any results.

- `BindingFlags.Public`: Includes public members in the search. By default, reflection methods without parameters (e.g., GetProperties()) only return public members.
- `BindingFlags.NonPublic`: Includes non-public members (private, protected, internal).
- `BindingFlags.Instance`: Includes instance members (associated with an object instance).
- `BindingFlags.Static`: Includes static members (associated with the type itself, not an instance).
- `BindingFlags.DeclaredOnly`: Searches only the members declared directly on the Type, not inherited members from base classes.
- `BindingFlags.FlattenHierarchy`: Includes public and protected static members up the inheritance hierarchy. 
### Modifier Flags
These flags change the behaviour of the search or binding process.

- `BindingFlags.IgnoreCase`: Ignores the case of names during the search, as reflection searches are case-sensitive by default.
- `BindingFlags.CreateInstance`: Used with Type.InvokeMember to call a constructor.
- `BindingFlags.InvokeMethod`: Used with Type.InvokeMember to invoke a method.
- `BindingFlags.GetProperty` / `BindingFlags.SetProperty`: Used with Type.InvokeMember to get or set a property value.

Using binding flags, we can also access the non-public members.
**For example**
```C#
using System;
using System.Reflection;

class ReflectionExample {
    private static void Main() {
        Type playerType = typeof(Exercise).GetNestedType("Player");
        Console.WriteLine(playerType);
        
        object playerObject = Activator.CreateInstance(playerType);
        MethodInfo myFunctionMethodInfo = playerType.GetMethod("MyFunction", BindingFlags.NonPublic | BindingFlags.Instance);
        myFunctionMethodInfo.Invoke(playerObject, new object[] { });
    }
    
    public class Exercise {
        public class Player {
            private void MyFunction() {
                Console.WriteLine("Function called using reflection!");
            }
        }
    }
}

// Output
// ReflectionExample+Exercise+Player
// Function called using reflection!
```
