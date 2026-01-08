#ScriptingAPI 
**Namespace:** `UnityEngine.InputSystem`
**Syntax:** `[Preserve] public class Keyboard : InputDevice, ITextInputReceiver`

> The Scripting API documentation for the Keyboard class can be found [here](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/api/UnityEngine.InputSystem.Keyboard.html)

- The Keyboard class in `UnityEngine.InputSystem` is used to manage and read keyboard input in Unity's new Input System.
- It allows you to check the state of individual keys, get list of all keys, and handle text input from the keyboard.
- The `Keyboard` class inherits from `InputDevice` and implements `ITextInputReceiver`, making it suitable for both button and text input.
- You can access specific keys using properties like `aKey`, `spaceKey`, or `escapeKey`. 
- For example, `Keyboard.current.aKey.wasPressedThisFrame` checks if the `A` key was pressed in the current frame.
- The class also provides `allKeys` property, which is a read-only array containing all key controls on the keyboard, allowing you to iterate through every key.
- For text input, you can subscribe to the `onTextInput` event, which fires whenever a character is entered from the keyboard.

**Example Usage:**
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class InputExample : MonoBehaviour
{
    private string inputText = "";

    void Start()
    {
        Keyboard.current.onTextInput += OnTextInput;
    }

    void Update()
    {
        if (Keyboard.current.aKey.wasPressedThisFrame)
        {
            Debug.Log("A Key pressed");
        }
    }

    private void OnTextInput(char ch)
    {
        inputText += ch;
    }
}
```

This code logs when the 'A' key is pressed and accumulates typed characters into a string.