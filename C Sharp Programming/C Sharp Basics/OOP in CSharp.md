C# is an object-oriented programming language. The four basic principles of object-oriented programming are:
1. **Encapsulation:** Hiding the internal state and functionality of an object and only allowing access through a public set of functions.
2. **Inheritance:** Ability to create new abstractions based on existing abstractions.
3. **Polymorphism:** Ability to implement inherited properties or methods in different ways across multiple abstractions.
4. **Abstraction:** Modeling the relevant attributes and interactions of entities as classes to define an abstract representation of a system.
# Encapsulation
This principle bundles data and the methods that operate on it within a single unit (a class) and controls access to the internal state using access modifiers like `private` and `public`.
## Classes And Objects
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
### Destructors
- A destructor is a special method used to perform final cleanup operations, primarily to release unmanaged resources before an object is reclaimed by the garbage collector.
- The destructor's name is the same as the class name, prefixed with a tilde (`~`) symbol. For example, `~MyClass()`.
- Destructors cannot be called explicitly by the programmer. The `.NET` garbage collector automatically invokes them at an indeterminate time when the object is no longer in use.
- A destructor cannot have access modifiers (like public or private), return types (not even void), or parameters.
- A class can have only one destructor, and it cannot be overloaded or inherited.
- Destructors can only be defined within classes, not in `structs`.

**Example Usage:**
```C#
public class ResourceHandler
{
    // Constructor
    public ResourceHandler()
    {
        Console.WriteLine("Constructor called.");
    }

    // Destructor
    ~ResourceHandler()
    {
        Console.WriteLine("Destructor called.");
        // Cleanup for unmanaged resources would go here
    }
}

class Program
{
    static void Main(string[] args)
    {
        ResourceHandler obj = new ResourceHandler();
        // Object is used here
        // When the program exits or the object goes out of scope and is garbage collected, 
        // the destructor will be called automatically.
    }
}
```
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
## Sealed Class
- A sealed class in C# is a class that can not be inherited by any other class.
- The primary purpose is to ensure that a class is the final class in a hierarchy and cannot serve as a base class.
- Unlike abstract or static classes, you can create instances (objects) of a sealed class.
- An abstract class is designed to be a base class for others to implement, which is a direct conflict with the purpose of a sealed class; therefore, a class cannot be both abstract and sealed.
- The C# compiler and runtime (JIT) can make certain optimizations knowing that the class will not have any derived classes, potentially leading to minor performance improvements.
- Sealing a class helps maintain the integrity of its implementation and behavior, preventing unintended modifications through inheritance, which is especially useful for classes with security-sensitive logic, such as a `PaymentProcessor`.

**Syntax:**
```C#
public sealed class PaymentProcessor
{
    public void ProcessPayment(decimal amount)
    {
        // Core logic that should not be overridden
        Console.WriteLine($"Processing payment of {amount}...");
    }
}
```

> Attempting to inherit from this class will result in a compile-time error.
### Sealed Methods
- The `sealed` modifier can also be applied to methods or properties that override a virtual member in a base class.
- This prevents any further derived classes from overriding that specific method, allowing you to stop the overriding process at a specific point in the inheritance chain.
- The `sealed` modifier must always be used with the override keyword when applied to a method or property.

**For example:**
```C#
public class BaseClass
{
    public virtual void DisplayMessage()
    {
        Console.WriteLine("Message from BaseClass");
    }
}

public class DerivedClass : BaseClass
{
    // Sealed override prevents further overrides in subsequent classes
    public sealed override void DisplayMessage()
    {
        Console.WriteLine("Message from DerivedClass");
    }
}

// Error: 'FurtherDerivedClass' cannot override inherited member 
// 'DerivedClass.DisplayMessage()' because it is sealed
public class FurtherDerivedClass : DerivedClass
{
    // public override void DisplayMessage() { ... } 
}
```
# Inheritance
In C#, following syntax is followed when a class needs to inherit from another class:
```C#
public class Animal
{
    public void Eat() { /* ... */ }
}

public class Dog : Animal
{
    public void Bark() { /* ... */ }
}
```

Instance constructors are not inherited. Each class must define its own constructors, but the derived class constructor can call the base class constructor using the base keyword.
## Types of Inheritance in C#
C# classes can only inherit from a single base class (single inheritance). All the supported inheritance in C# are as follows:
1. **Single Inheritance:** A derived class inherits from only one base class.
2. **Multilevel Inheritance:** A class derives from another class which is a child class of another base class, creating a chain of inheritance.
3. **Hierarchical Inheritance:** Multiple classes inherit from a single base class.

> [!Important]
> Multiple inheritance is not allowed in C#. This means a class can not inherit from multiple classes at once. However, this can be achieved by implementing multiple interfaces.
## Virtual And Override
When a base class declares a method as virtual, a derived class can override the method with its own implementation.
## Abstract Methods
If a base class declares a member as abstract, that method must be overridden in any non-abstract class that directly inherits from that class.
If a derived class is itsef abstract, it inherits the abstract members without implementing them.
## Abstract Base Classes
- Classes declared as abstract can not be instantiated directly using the `new` keyword.
- An abstract class can only be used after a new class inherits it.
- An abstract class can contain one or more method signatures that themselves are declared as abstract. 
- These signatures specify the parameters and return value but have no implementation (method body). 
- An abstract class doesn't have to contain abstract members; however, if a class does contain an abstract member, the class itself must be declared as abstract. 
- Derived classes that aren't abstract themselves must provide the implementation for any abstract methods from an abstract base class.
# Polymorphism
Polymorphism in C# is an object-oriented programming concept that allows objects of different classes to be treated as instances of a common base class or interface, enabling a single action to be performed in different ways.
## Types of Polymorphism
### Compile-time Polymorphism
- This type is resolved at compile time, meaning the compiler decides which method to call based on the method's signature (name, number, and type of parameters). 
- It is also known as early binding.
- There are two ways to achieve compile-time polymorphism: Method Overloading and Operator Overloading.

**Method Overloading**
Defining multiple methods in the same class with the same name but different parameter lists.
*For example*
```C#
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```

**Operator Overloading**
Redefining the behavior of operators (like +, -, *) for user-defined types.
### Runtime Polymorphism
- This type is resolved at run time, meaning the actual method to be executed is determined by the run-time type of the object, not its declared type. 
- It is achieved through inheritance and is also known as late binding.
- Method Overriding is a way to achieve runtime polymorphism.

**Method Overriding**
A derived class provides a specific implementation of a method that is already defined in its base class. This requires using the `virtual` keyword in the base class method and the `override` keyword in the derived class method.

*For example*
```C#
public class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("The animal makes a sound");
    }
}

public class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("The dog barks");
    }
}

public class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("The cat meows");
    }
}
```

You can treat objects of derived classes as objects of the base class. 
*For example:*
```C#
Animal myDog = new Dog();
Animal myCat = new Cat();

myDog.MakeSound(); // Output: The dog barks
myCat.MakeSound(); // Output: The cat meows
```
# Abstraction
- Abstraction involves hiding internal implementation details and showing only the necessary functionality to the user.
- It is primarily achieved using abstract classes and interfaces.
## Achieving Abstraction with Abstract Classes
- An abstract class serves as a blueprint for other classes and can not be instantiated.
- `abstract` keyword is used to declare an abstract classand abstract methods within it.

**Abstract Methods:** They are methods declared with `abstract` keyword that don't have any body or implementation. Derived, non-abstract, classes must provide the concrete implementation using the `override` keyword.

**Non-Abstract Members:** Abstract classes can also contain regular, fully implemented methods, properties, fields, and constructors, which can be shared by all derived classes.

**For example:**
```C#
public abstract class Shape
{
    // Abstract method (no implementation)
    public abstract double Area();

    // Non-abstract method (has implementation)
    public void Display()
    {
        Console.WriteLine("This is a shape.");
    }
}

// Derived class (must implement all abstract members)
public class Circle : Shape
{
    private double radius;

    public Circle(double radius)
    {
        this.radius = radius;
    }

    // Implementation of the abstract method using override
    public override double Area()
    {
        return Math.PI * radius * radius;
    }
}
```

We can use the derived class as follows:
```C#
Circle circle = new Circle(5);
circle.Display(); // Output: This is a shape.
Console.WriteLine("Circle Area: " + circle.Area()); // Output: Circle Area: ~78.54
```
## Achieving Abstraction with Interfaces
Interfaces provide a complete contract or a set of rules that a class must follow, defining what a class should do, but not how it should do it.

- Interface members are abstract by default and do not have implementation.
- A class can implement multiple interfaces, but only inherit from a single abstract class.

