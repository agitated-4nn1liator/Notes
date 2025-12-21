Unity Engine provides 3 different ways to manage player inputs. To learn more about the input system in Unity, refer to [[Active Input Handling]] in Unity.
# Checking For Player Input
**1. To check for player input using the old Input Manager, we can use:**
```csharp
using UnityEngine;

public class Lander : MonoBehaviour
{
    private void Update()
    {
        if(Input.GetKey(KeyCode.UpArrow)) // using the legacy input manager
        {
            Debug.Log("Up!");
        }
    }
}
```

> The old Input Manager is very basic and limited.

**2. To check for player input using the new Input System Package, we can use:**
```csharp
using UnityEngine;
using UnityEngine.InputSystem; // importing the InputSystem Package

public class Lander : MonoBehaviour
{
    private void Update()
    {
        if(Keyboard.current.upArrowKey.isPressed) // using the new input system
        {
            Debug.Log("Up!");
        }
    }
}
```

> Using the new Input System package is recommended as it is more flexible and advanced and has support for cross-platform functionality.

- The new Input System package uses the [[Keyboard Class]] to identify which keys are being pressed.
- The `Keyboard` class is designed for use with the new Input System Package and should not be mixed with the legacy Input Manager.
- It supports simultaneous key presses, but hardware limitations may affect certain combinations.
