- Attributes are a form of declarative metadata used to annotate program elements such as classes, methods, properties, and assemblies with extra information. 
- This metadata can be read at compile-time or retrieved at runtime using a process called reflection to influence program behavior or provide additional context.
- Attributes are defined by classes that inherit from the abstract `System.Attribute` base class, and by convention, their names end with the suffix "Attribute". 
- They are applied using square brackets (`[]`) placed immediately before the element they describe.

**Metadata:** Attributes add descriptive information about the code itself, separate from its core logic.

**Reflection:** The primary way to access attribute information at runtime is through the reflection APIs in the `System.Reflection` namespace.

**Sntax:** Attributes can be used with or without the Attribute suffix in the code (e.g., `[Serializable]` is equivalent to `[SerializableAttribute]`).

**Targets:**  Attributes can be applied to specific targets, such as assembly, module, type (class, `struct`, interface, `enum`, delegate), method, property, field, event, and `param`. The `[AttributeUsage]` attribute is used to specify which targets a custom attribute can be applied to.

**Common Built-In Attributes**
- `[Serializable]`: Marks a class or structure so its instances can be persisted to a stream or file.
- `[NonSerialized]`: Used within a serializable class to indicate a specific field that should be ignored during serialization.
- `[Obsolete]`: Marks a program element as deprecated, causing a compiler warning or error when it is used.
- `[Conditional]`: Instructs the compiler to include or omit calls to a method based on a specified conditional compilation symbol (e.g., DEBUG).
- `[DllImport]`: Used to declare a static method implemented in an unmanaged dynamic link library (DLL).
- `[CallerMemberName]`: Applied to an optional parameter, it provides the method name of the caller at compile-time, useful for implementing `INotifyPropertyChanged` in UI frameworks.
# Creating Custom Attributes
Developers can define their own attributes to store custom metadata as per application requirements. 

1. Define a class that inherits from `System.Attribute`.
2. Optionally, use `[AttributeUsage]` on your custom attribute to restrict where it can be applied (e.g., only on methods).
3. Define constructors and properties to accept arguments when the attribute is applied. Parameters are limited to simple types (`bool`, `int`, string, Type, `enums`, etc.) and arrays of those types.

**Example**
```C#
using System;
using System.Reflection;

class AttributeExample {
    private static void Main() {
        object[] attributeObjectArray = typeof(Player).GetCustomAttributes(typeof(IsObjectTypeAttribute), false);
        IsObjectTypeAttribute isObjectTypeAttribute = (IsObjectTypeAttribute)attributeObjectArray[0];
        Console.WriteLine(isObjectTypeAttribute.GetObjectType());
    }
    
    [IsObjectTypeAttribute(ObjectType.Unit)]
    public class Player {
        
    }
    
    public enum ObjectType {
        Unit,
        Object,
        Prop
    }
    
    [AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct)]
    public class IsObjectTypeAttribute : System.Attribute {
        private ObjectType objectType;
        
        public IsObjectTypeAttribute(ObjectType objectType) {
            this.objectType = objectType;
        }
        
        public ObjectType GetObjectType() {
            return objectType;
        }
    }
}
```
