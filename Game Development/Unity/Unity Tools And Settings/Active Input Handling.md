![[ActiveInputHandling_PeojectSettings.png]]
To access the settings window, navigate to:
Edit -> Project Settings -> Player -> Configuration Section -> Active Input Handling.

- Unity's active input handling determines which input system your project uses for processing user inputs.
- Unity provides three options - the old Input Manager, the new Input System Package, or both.

**Input Manager (Old)**
- It id the Unity's legacy input system.
- It uses the `UnityEngine.Input` class to read input, such as `Input.GetAxis("Horizontal")` or `Input.GetKeyDown(KeyCode.Space)`.
- Input is defined in the Input Manager window (Edit -> Project Settings -> Input), where you can map keys, axes, and buttons to names.
- It is simple but less flexible. It does not support advanced features like Action Maps, multiple device types, or input rebinds.

**Input System Package (new)**
- The Input System is a modern, extensible input solution that comes as a package.
- It uses action maps, bindings, and events, allowing for more complex and flexible input handling.
- You define actions and bind them to various controls in the [[Input Actions]] Editor.
- Input is accessed via the [[Game Development/Unity/Components/Player Input]] component and event-driven callbacks (e.g., `action.performed`), making it more suitable for complex games and cross-platform support.

**Both (Hybrid mode)**
- You can enable both systems, but Unity warns about conflicts and potential errors.
- If you switch active input handling to the Input System, using the old `Input` class will throw an error.
- Hybrid mode is generally discouraged, unless you are migrating from the old system and need temporary compatibility.

