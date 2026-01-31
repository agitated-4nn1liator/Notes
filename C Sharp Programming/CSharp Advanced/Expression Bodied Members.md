Expression-bodied members are a compact way to define logic with a single instruction.

Expression-bodied members in C# provide a concise syntax for defining members (methods, properties, constructors, etc.) that consist of a single expression, using the `=>` (lambda or "fat arrow") operator instead of a traditional block body with curly braces and an explicit return statement.

Expression bodies are supported by the following members:
- Methods
- Read-only properties
- Constructors
- Finalizers / Destructors
- Property `get` and `set` accessors
- Indexers
- Operator functions and type conversions
- Event `add` and `remove` accessors

**Concise Syntax:** They reduce boilerplate code, making simple implementations cleaner and more readable.

**Single Expression Only:** They can only be used when the bodu can be a single expression that either returns a calue or performs an action. Multiple statements are not allowed.

**No `return` Keyword:** The result of the expression is implicitly returned if the member has a return type.

**Example Usage**
```C#
using System;

class ExpressionBodiedMemebersExample {
    private static void Main() {
        Player player = new Player(20);
        Console.WriteLine("Player speed: " + player.GetPlayerSpeed());
    }
    
    private class Player {
        private int speed;
        
        public Player(int speed) => this.speed = speed;
        
        public int GetPlayerSpeed() => speed;
    }
}
```
