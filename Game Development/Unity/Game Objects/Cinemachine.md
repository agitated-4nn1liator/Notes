- It is a free procedural camera system for Unity that allows developers to create complex and sophisticated camera behaviors without writing code.
- It is a suite of modules for controlling the Unity camera.
- `Cinemachine` solves the complex mathematics and logic of tracking targets, composing, blending, and cutting between shots.
- It operates by using a single main camera with a `Cinemachine` brain component which is controlled by various `Cinemachine` cameras (also known as Virtual Cameras).
- The procedural nature of these modules makes `Cinemachine` robust and forgiving. 
- When you make adjustments - for example, change an animation, vehicle speed, terrain, or other `GameObjects` in your Scene - `Cinemachine` dynamically adjusts its behavior to make the best shot. 
- There is no need, for example, to re-write camera scripts just because a character turns left instead of right (automatic target tracking).

**`Cinemachine` Brain**
- The `Cinemachine Brain` component is added to the main camera upon adding the `Cinemapchine` to the project.
- It monitors all active `Cinemachine` cameras in the scene and decides which one should be "live" (control the main camera) based on a priority system or commands from the Unity timeline.
- It also manages smooth transitions (blending) between cameras.

**`Cinemachine` Camera (Virtual Camera)**
- These are light-weight Game Objects that define a specific shot, including position, aim, lens settings (like Field of View), and procedural effects (like Camera Shake).
- They are "virtual" because they don't render anything themselves but provide instructions to the main camera.

**Procedural Modules:** `Cinemachine` uses procedural algorithms for movement and aiming, such as:
- **Follow / Body:** Controls the camera's position relative to a target (e.g., `Transposer`, `Framing Transposer`, `Orbital Follow` for a third-person view).
- **Aim / `LookAt`:** Controls what the camera points at (e.g., `Composer` for Compositional Framing, `Hard Look At` to center the target).
- **Noise / Impulse:** Adds realistic camera effects like handheld shake or collision-based impact shakes.
- **Extensions:** Additional behaviors like `Cinemachine Confiner` (keeps the camera within a defined boundary) or `Cinemachine Decollider` (automatically moves the camera to avoid obstacles).
# Common Uses and Benefits
- **Codeless Camera Logic:** `Cinemachine` significantly reduces the need for manual scripting of complex camera logic.
- **Dynamic Gameplay:** It is used across various genres (2D, 3D, FPS, third-person, RTS) to create professional, dynamic camera movements that react in real-time to game events, such as a player entering a new area or a change in health.
- **Seamless Transitions:** It allows for smooth blending between different shots, for example, transitioning from gameplay to a cutscene and back, providing a polished, cinematic experience.
- **Easy Iteration:** Settings can be tuned and experimented with in real-time during Play mode, with changes saved back to the scene automatically.
# Adding `Cinemachine`
To use the `Cinemachine` in a Unity project:
1. Open the Package Manager (Window -> Package Management -> Package Manager).
2. Search for `Cinemachine` from the available Unity packages and install it.
3. Once the package is installed, a new `Cinemachine Camera` can be added to the project Hierarchy (Right click -> `Cinemachine` -> `Cinemachine Camera`).
4. This will create a new [[Game Objects]] and add the [[Cinemachine Camera]] component to it.

> After we've added the `Cinemachine` package to the project, we can't directly modify the camera settings because `Cinemachine` will be controlling it. Any changes will have to be made to the `Cinemachine` itself.

