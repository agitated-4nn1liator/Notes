- An interface defines a contract that a class or `struct` must implement.
- It specifies as set of members (methods, properties, events and indexers) that the implementing type must provide, but the interface itself does not provide implementation details.
- Interfaces don't contain fields.

**Contract Enforcement:** An interface acts as a blueprint, forcing any class or `struct` that implements it to provide concrete implementations for all its defined members. This ensures consistency and adherence to a specific structure.

**Abstraction:** Interfaces promote abstraction by hiding implementation details. Developers can focus on what a class should do rather than how it does it.

**Multiple Inheritance:** C# does not support multiple inheritance of classes, but a class can implement multiple interfaces. This allows a class to incorporate behaviors from multiple sources.

**Polymorphism:** Interface reference variables can refer to objects of any class that implements the interface. This enables different objects to be used interchangeably through a common interface, which is key to polymorphic behavior.
# Syntax and Implementation
- Interfaces are declared using the `interface` keyword.
- By convention, interface names start with a capital "I" (e.g., `IShape`, `ILogger`).
- Interface members are by default `public` and `abstract` (no body).
- Interfaces cannot contain fields, constructors, or static constructors (prior to C# 8.0 which introduced static members in interfaces).

**Example:**
```C#
using System;
public interface IAttackable {
    void TakeDamage();
}

class InterfaceExample {
    public class Player : IAttackable {
        public void TakeDamage() {
            Console.WriteLine("Player took damage!");
        }
    }
    
    public class Enemy : IAttackable {
        public void TakeDamage() {
            Console.WriteLine("Enemy took damage!");
        }
    }
    
    public static void AttackDamage(IAttackable attackable) {
        attackable.TakeDamage();
    }
    
    static void Main() {
        AttackDamage(new Player());
        AttackDamage(new Enemy());
    }
}

// Output:
// Player took damage!
// Enemy took damage!
```
