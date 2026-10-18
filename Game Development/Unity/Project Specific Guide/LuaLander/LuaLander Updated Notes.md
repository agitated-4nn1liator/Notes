# Render Pipelines
**URP** - can run on multiple devices, pc, consoles, mobile phones, etc.
**HDRP** - for high-end PCs and consoles
**Built-in render pipeline** - legacy render pipeline

- For 2D, use Universal 2D render pipeline while creating a new project
- For 3D, use Universal 3D render pipeline while creating a new project

Also, in the Unity editor, enable V-Sync to reduce load on the GPU. This synchronizes the game's frame rate with the refresh rate of the monitor.
# Setting up Post-Processing
Although not required in the initial stage of production, applying post-processing gives the game more artistic look.
To apply post-processing, a global volume should be present in the project's hierarchy window and the post-processing option needs to be enabled on the main camera.
# Creating the Lander
> [!Important]
> Always separate visuals from the logic.

The `GameObjects` are set up in the following way:
```text
Lander (Parent GameObject)
  |
  | - Sprite (Chile GameObject)
  |
```

- The parent object has all the logic component attached to it and the child object has the visual components, sprite renderer with the actual sprite.
- Make sure that the transform of the child object is (0, 0, 0), since it is local transform values.
- We can add different child game objects for different visual styles under the same parent game object.
- On the parent game object, add colliders and `rigidbody` components to make the objects interact with the physics system.
# Player Input
To check what input system the project is using, navigate to: 
Edit -> Project Settings -> Player -> Configuration section -> Active input handling
- Old input manager
- New input system

To check for inputs we can use the following code:
- New input system: `Keyboard.current.upArrowKey.ispRessed`
- Old input manager: `Input.GetKey(KeyCode.UpArrow)`
# Physics Control
After successfully listening to player input, we need to add force to the `Rigidbody2D` of the lander in order to make the lander move. To add linear force, we'll use `AddForce()` on `Rigidbody2D` component and to add rotation, we'll use `AddTorque()`.

- `AddForce(new Vector2(0, 1))` - adds a global up force and doesn't take local rotation into consideration.
- `AddForce(transform.up)` - adds force in the local up direction.

However, this method will result in different forces applied on different frame rates. To check, we can set the target frame rate manually: `Application.targetFrameRate = 10;` and disable `VSync` in Unity editor.

To make the movement frame rate independent, multiply it by `Time.deltaTime`, not necessary on `FixedUpdate`.
`Time.deltaTime` represents the time passed between last frame update.


> [!Note]
> - Use `Awake()` for grabbing local game object references.
> - For references to other game objects, use `Start()`.

To get components attached to the game object, we can use: `GetComponent<Rigidbody2D>()`

For physics based updates, use `FixedUpdate()` which is called at regular time intervals, unlike `Update()` which is called once every frame update.
To check the fixed timestamp:
Edit -> Project settings -> Time -> Fixed timestamp (updates per second)

> [!Important]
> - Listening to whether keys are being held down on `FixedUpdate()` is fine.
> - If listening to button presses, don't listen them on `FixedUpdate()`, instead use `Update()`.

Also, we tweaked some `Rigidbody2D` properties on the lander to make the movement a little more fun by applying linear and angular damping for friction and changing the gravity scale to 0.7 instead of 1.

To make movement even smoother on higher FPS devices, select interpolate in `Rigidbody2D` component properties.
