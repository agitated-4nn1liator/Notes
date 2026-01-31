- Events in C# provide a way for objects to communicate with each other. 
- They are based on the publisher-subscriber model, where one class (publisher) notifies other classes (subscribers) when something of interest occurs. 
- Events are built on top of delegates and form a key part of event-driven programming.

**Event**
- An event is a mechanism for sending notifications from one object to another. 
- It is declared in a class and is triggered when a specific action happens.
- Events rely on delegates to point to the method that will handle the occurrence.

**Syntax**
```C#
public event EventHandler EventName;
```
Here the `EventHandler` is just a delegate. We can also use our own delegates or use the built-in delegates like `Action`, or `Func`.

**Subscribing and Unsubscribing to the event**
To subscribe to an event, use the `+=` operator.
It is important to unsubscribe to the event if it is no longer needed, otherwise, it would create a memory leak issue, where the publisher wil keep firing off events event if the life cycle of the subscriber has ended.
To unsubscribe from an event, use the `-=` operator.

**Example of an Event using Action delegate**
```C#
using System;

class EventExample {
    private static void Main() {
        Player player = new Player();
        PlayerHealthBar playerHealthBar = new PlayerHealthBar(player);
        
        player.Damage();
    }
    
    private class Player {
        public event Action? OnPlayerDamaged;
        
        public void Damage() {
            OnPlayerDamaged?.Invoke();
        }
    }
    
    private class PlayerHealthBar {
        public PlayerHealthBar(Player player) {
            player.OnPlayerDamaged += Player_OnPlayerDamaged;
        }
        
        public void Player_OnPlayerDamaged() {
            Console.WriteLine("Player took damage!");
        }
    }
}

// Output
// Player took damage!
```
# Event Handler
An `EventHandler` is a delegate that responds to an event.
It contains the code to be executed when the event is raised. Event handlers are usually void methods with two parameters:
- The sender (object that raised the event).
- Event data (information about the event, derived from EventArgs).

**Syntax**
```C#
public delegate void EventHandler(object sender, EventArgs e);
```
Since `EventHandler` is a delegate. To subscribe to this event a class mu st have a method with void return type and two input parameters of the types:
- **object sender** - the publisher class that raised the event
- **`EventArgs e`** - an object containing event data. If no data is required, use `EventArgs.Empty` instead.

**Example of using `EventHandler`**
```C#
using System;

class EventExample {
    private static void Main() {
        Player player = new Player();
        PlayerHealthBar playerHealthBar = new PlayerHealthBar(player);
        
        player.Damage();
    }
    
    private class Player {
        public event EventHandler? OnPlayerDamaged;
        
        public void Damage() {
            OnPlayerDamaged?.Invoke(this, EventArgs.Empty);
        }
    }
    
    private class PlayerHealthBar {
        public PlayerHealthBar(Player player) {
            player.OnPlayerDamaged += Player_OnPlayerDamaged;
        }
        
        public void Player_OnPlayerDamaged(Object? sender, EventArgs e) {
            Console.WriteLine("Player took damage!");
        }
    }
}
```
**Passing data using `EventArgs`**
```C#
using System;

class EventExample {
    private static void Main() {
        Player player = new Player();
        PlayerHealthBar playerHealthBar = new PlayerHealthBar(player);
        
        player.Damage();
    }
    
    private class Player {
        public class OnPlayerDamagedEventArgs : EventArgs {
            public int previousHealth;
        }
        
        public event EventHandler<OnPlayerDamagedEventArgs>? OnPlayerDamaged;
        
        public void Damage() {
            OnPlayerDamaged?.Invoke(this, new OnPlayerDamagedEventArgs {
                previousHealth = 100,
            });
        }
    }
    
    private class PlayerHealthBar {
        public PlayerHealthBar(Player player) {
            player.OnPlayerDamaged += Player_OnPlayerDamaged;
        }
        
        public void Player_OnPlayerDamaged(Object? sender, Player.OnPlayerDamagedEventArgs e) {
            Console.WriteLine("Player took damage!");
            e.previousHealth -= 10;
            Console.WriteLine("Current Health: " + e.previousHealth);
        }
    }
}

// Output
// Player took damage!
// Current Health: 90
```
