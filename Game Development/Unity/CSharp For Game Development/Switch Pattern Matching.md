We can use the pattern matching inside the `switch` statements to simplify the if-else logic and implement specific functionality based on the type of object.
In later version of C# (C# 7.0 or later), we can also combine additional checks using the `when` keyword.

**For example:**
```C#
using System;
public interface IAttackable {
    void TakeDamage();
}

class SwitchPatternMatchingExample {
    public class Player : IAttackable {
        public int health;
        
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
        IAttackable attackable = new Player() {
            health = 20,
        };
        
        switch(attackable) {
            case Player player when player.health >= 50: {
                Console.WriteLine(player.health);
                player.TakeDamage();
                break;
            }
            case Player player when player.health < 50: {
                Console.WriteLine(player.health);
                Console.WriteLine("Player resisted damage!");
                break;
            }
            case Enemy enemy: {
                enemy.TakeDamage();
                break;
            }
            default: {
                break;
            }
        }
    }
}

// Output
// 20
// Player resisted damage!
```
