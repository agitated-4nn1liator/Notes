Input actions are core features of the new Input System Package (see [[Active Input Handling]]) that allow you to define the purpose of an input (e.g., "Jump", "Move", "Fire") and map it to various physical controls (keyboard keys, gamepad buttons, touchscreen gestures, etc.) across different devices.

This system separates the behavior of the game from specific hardware, making it easier to support multiple platforms and allowing players to customize their key bindings at runtime.

**Key Components**
- **Input Action Asset**: A `.inputactions` file in your project that stores all your actions, bindings, and control schemes in a central location.
- **Action Maps**: Groups of actions that can be enabled or disabled together based on the current context (e.g., a "Gameplay" map for character control and a "UI" map for menu navigation).
- **Bindings**: The specific physical controls (e.g., the "Space" key on a keyboard, or the "South Button" on a gamepad) that trigger an action.

**Creating New Input Actions for the Project**
Project Window > Assets > Right Click > Create > Input Actions
This will create a new `.inputactions` file in the `Asset` directory of the Project.

> Edits the Input Actions in the Editor will be saved automatically with Auto-Save enabled. Alternatively, you can save manually by using the Save Asset option.

After saving the asset, a C# script will be generated for new Input Actions or if changes are made to an existing input actions, the respective C# file will be updated accordingly.
# Input Actions Editor
![[InputActionsEditor.png]]

**Action Maps:** Action Maps group related actions together for different game contexts, like "Player" for movement/jumping or "UI" for menu navigation. Enable/disable entire maps as needed, such as switching from gameplay to pause menu inputs.

> Different action maps can be created for different purposes, for example in a game with complex input systems, we can have a walking action map, a driving action map, a shooting action map, etc.

**Actions:** Actions represent specific player inputs like "Move", "Jump", or "Look" within a selected Action Map. Each action connects to one or more Bindings (keyboard keys, gamepad buttons, mouse axes) and defines the Action Type (Button, Value, Pass Through). Right-click to add, rename, or duplicate them.

**Action Properties / Binding Properties:** The Properties panel (right side) shows editable settings for the currently selected Action or Binding. For Actions: set Action Type, Interactions (press/hold), Processors (scale/invert values). For Bindings: configure Path (specific key/device), Groups (keyboard vs gamepad), and modifiers. Changes apply instantly with auto-save enabled.
## Action Types
Each action can have one of three types, which determine how the input system processes the control's state changes.
- **`Value`**: Used for continuous inputs that track ongoing changes, such as joystick movement (`Vector2`) or trigger pulls (`float`). It automatically chooses the most actuated control if multiple are bound (disambiguation).
- **`Button`**: Used for single, discrete presses, such as jumping or attacking. It does not perform an initial state check, meaning a button must be released and pressed again to trigger the action if it was already held down when the action was enabled.
- **`Pass-Through`**: Bypasses the disambiguation process of `Value` and `Button` types. It triggers a callback for _any_ value change on _any_ bound control, useful for processing all inputs simultaneously.
