- Delegates provide practical, powerful and clean solutions for communication between systems, without tight coupling.

**Problems delegate solve** - How do you let one object notify another object that something happened—without hard‑wiring them together?

Game systems are often highly modular:
- Player
- UI
- Audio Manager
- Enemy AI
- Inventory System
- Achievement System
- Quest Manager, etc.

If these systems all directly reference each other, your code becomes rigid and unmaintainable.
Delegates give you a flexible event system that keeps your game components decoupled.
# Event-Driven Gameplay
Games are fundamentally event‑driven:
- Player takes damage → Update UI → Play animation → Play sound.
- Enemy dies → Drop loot → Update score → Trigger quest step.
- Player presses jump → Trigger animation → Play sound → Apply force.

Without delegates, the Player class would need to know about:
- `UIHealthBar`
- AudioManager
- AchievementTracker
- AnalyticsLogger
…which becomes a dependency nightmare.

With delegates, we can trigger events when something happens to notify the subscribers:
```C#
public static class PlayerEvents {
    public static event Action<int> OnHealthChanged;
}
```
This way, we've let other classes know about the event, without the Player knowing they exist. This is decoupling.
# Delegates Allow Modular Behavior
You can “swap out” behaviors at runtime:
**For example** Enemy attack AI can change based on difficulty.
```C#
public delegate void AttackBehavior();

public class Enemy {
    public AttackBehavior Attack;
}
```
We can assign different logic:
```C#
enemy.Attack = StrongAttack;
```
Or,
```C#
enemy.Attack = WeakAttack;
```

You can dynamically change behavior in:
- Boss phases
- Power-ups
- Player progression
- Dynamic difficulty adjustments
# Make UI And Gameplay Interactions Smoother
UI elements don’t have to poll for state changes.
Instead of:
```C#
void Update() {
    healthText.text = player.health.ToString();
}
```
Update only when needed:
```C#
player.OnHealthChanged += UpdateHealthUI;
```
# Input Handling
Input is naturally event-based:
- Button pressed → jump
- Mouse clicked → shoot
- Touch event → drag UI

```C#
public static event Action OnJump;

void Update() {
    if (Input.GetKeyDown(KeyCode.Space))
        OnJump?.Invoke();
}
```
