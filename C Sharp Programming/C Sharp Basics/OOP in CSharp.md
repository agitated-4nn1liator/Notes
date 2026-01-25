# Classes And Objects
- Classes in C# form the cornerstone of object-oriented programming, serving as blueprints for creating objects that bundle data (fields) and behavior (methods). 
- They enable encapsulation, inheritance, and polymorphism for modular, reusable code.

**Defining Classes**
```C#
public class Person
{
    // Fields (data)
    public string Name;
    public int Age;

    // Constructor
    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }

    // Method (behavior)
    public void Introduce()
    {
        Console.WriteLine($"Hi, I'm {Name}, {Age} years old.");
    }
}
```

**Default Access Modifiers for classes**
- For a class defined directly within a namespace, the default access modifier is `internal`. This means the class is accessible by any code within the same assembly, but not from another assembly.
- For a class nested within another class, the default access modifier is `private`. This means it is only accessible within its containing class.

**Creating and Using Objects**
Objects are reference types on the heap; multiple variables can reference the same instance
Instantiate with `new`, accessing members via dot notation.

**For example:**
```C#
Person alice = new Person("Alice", 30);
alice.Introduce();  // Output: Hi, I'm Alice, 30 years old.
```

**Key features:**
- **Access Modifiers**: `public`, `private`, `protected` control visibility.
- **Properties**: Encapsulate fields, e.g., `public string Name { get; set; }`.
- **Inheritance**: `class Student : Person` extends base class.
- **Static Members**: Belong to class, e.g., `static int Count;`.
## Access Modifiers
- Access modifiers in C# control the visibility and accessibility of classes, members (fields, methods, properties), and other types, enforcing encapsulation and security. 
- They determine from where code can access a member, ranging from anywhere to only within the same class.

| Modifier             | Accessibility Scope                       | Example Use Case                |
| -------------------- | ----------------------------------------- | ------------------------------- |
| `public`             | Anywhere (no restrictions)                | Public APIs, entry points       |
| `private`            | Within the same class/struct only         | Internal fields, helpers        |
| `protected`          | Same class or derived classes             | Base class data for inheritance |
| `internal`           | Within the same assembly (project/DLL)    | Library internals               |
| `protected internal` | Same assembly or derived classes anywhere | Shared assembly inheritance     |
| `private protected`  | Derived classes in same assembly only     | Restricted inheritance sharing  |
