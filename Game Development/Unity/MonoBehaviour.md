[Official Documentation](https://docs.unity3d.com/6000.2/Documentation/ScriptReference/MonoBehaviour.html)
- `MonoBehaviour` is a base class that many Unity scripts derive from.
- It offers life cycle functions for the `GameObject`.
- They always exist as a component of the `GameObject`, and can be instantiated with `GameObject.AddComponent`.
- Inheriting from `MonoBehaviour` grants access to the `GameObject` it's attached to and its components, such as `transform`, `GetComponent<T>()`, and other useful properties and methods.
- `MonoBehaviour` scripts can interact with Unity's core engine features like the physics engine, rendering loop, input system, and more, through their built-in methods and properties.

```cs
using UnityEngine;

public class LandingPad : MonoBehaviour
{
	// Called on the frame when the script is enabled, before update
    private void Start() {
    
    }
    
    // Called once per frame - for general game logic
    private void Update() {
    
    }
}

```
# Properties
- `didAwake` - returns a `boolean` value representing if `Awake` was called.
- `didStart` - returns a `boolean` value representing if `Start` was called.
# Lifecycle Methods
- `Awake()` - Called when the script instance is being loaded, even if the `GameObject` is disabled.
- `OnEnable()` - Called when the object becomes enabled and active.
- `Start()` - Called on the frame when the script is first enabled, before any `Update` methods are called.
- `Update()` - Called once per frame for general game logic.
- `FixedUpdate()` - Called at fixed intervals for physics calculations.
- `OnDisable()` - Called when the object becomes disabled or inactive.
- `OnDestroy()` - Called when the `MonoBehaviuor` will be destroyed.
# Complete Overview Of Methods
| **Method**                             | Description                                                                                                                                                                                                                                              |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Awake`                                | Unity calls Awake when loading an instance of a script component.                                                                                                                                                                                        |
| `FixedUpdate`                          | Update called at regular, fixed intervals as part of Unity's physics update loop.                                                                                                                                                                        |
| `LateUpdate`                           | LateUpdate is called every frame, if the Behaviour is enabled.                                                                                                                                                                                           |
| `OnAnimatorIK`                         | Callback for setting up animation IK (inverse kinematics).                                                                                                                                                                                               |
| `OnAnimatorMove`                       | Callback for processing animation movements for modifying root motion.                                                                                                                                                                                   |
| `OnApplicationFocus`                   | Sent to all GameObjects when the player gets or loses focus.                                                                                                                                                                                             |
| `OnApplicationPause`                   | Sent to all GameObjects when the playing application pauses or resumes on losing or regaining focus.                                                                                                                                                     |
| `OnApplicationQuit`                    | Sent to all GameObjects before the application quits.                                                                                                                                                                                                    |
| `OnAudioFilterRead`                    | If OnAudioFilterRead is implemented, Unity will insert a custom filter into the audio DSP chain.                                                                                                                                                         |
| `OnBecameInvisible`                    | Called when the renderer is no longer visible to any camera.                                                                                                                                                                                             |
| `OnBecameVisible`                      | Called when the renderer becomes visible to any camera.                                                                                                                                                                                                  |
| `OnChildRectTransformDimensionsChange` | Called when a child RectTransform's dimensions change.                                                                                                                                                                                                   |
| `OnCollisionEnter`                     | OnCollisionEnter is called when this collider/rigidbody has begun touching another rigidbody/collider.                                                                                                                                                   |
| `OnColiisionEnter2D`                   | Sent when an incoming collider makes contact with this object's collider (2D physics only).                                                                                                                                                              |
| `OnCollisionExit`                      | OnCollisionExit is called when this collider/rigidbody has stopped touching another rigidbody/collider.                                                                                                                                                  |
| `OnCollisionExit2D`                    | Sent when a collider on another object stops touching this object's collider (2D physics only).                                                                                                                                                          |
| `OnCollisionStay`                      | OnCollisionStay is called once per frame for every Collider or Rigidbody that touches another Collider or Rigidbody.                                                                                                                                     |
| `OnCollisionStay2D`                    | Sent each frame where a collider on another object is touching this object's collider (2D physics only).                                                                                                                                                 |
| `OnControllerColliderHit`              | OnControllerColliderHit is called when the CharacterController component hits a collider while performing a Move.                                                                                                                                        |
| `OnDestroy`                            | Called when a GameObject or component is about to be destroyed.                                                                                                                                                                                          |
| `OnDisable`                            | Called when a component itself is disabled or its parent GameObject is deactivated.                                                                                                                                                                      |
| `OnDrawGizmos`                         | Implement OnDrawGizmos if you want to draw gizmos that are also pickable and always drawn.                                                                                                                                                               |
| `OnDrawGizmosSelected`                 | Implement OnDrawGizmosSelected to draw a gizmo if the object is selected.                                                                                                                                                                                |
| `OnEnable`                             | Called when a component of an active GameObject is first enabled.                                                                                                                                                                                        |
| `OnGUI`                                | OnGUI is called for rendering and handling GUI events.                                                                                                                                                                                                   |
| `OnJointBreak`                         | Called when a joint attached to the same game object broke.                                                                                                                                                                                              |
| `OnJointBreak2D`                       | Called when a Joint2D attached to the same game object breaks.                                                                                                                                                                                           |
| `OnMouseDown`                          | OnMouseDown is called when the user presses the left mouse button while over the Collider.                                                                                                                                                               |
| `OnMouseDrag`                          | OnMouseDrag is called when the user has clicked on a Collider and is still holding down the mouse.                                                                                                                                                       |
| `OnMouseEnter`                         | Called when the mouse enters the Collider.                                                                                                                                                                                                               |
| `OnMouseExit`                          | Called when the mouse is not any longer over the Collider.                                                                                                                                                                                               |
| `OnMouseOver`                          | Called every frame while the mouse is over the Collider.                                                                                                                                                                                                 |
| `OnMouseUp`                            | Called on releasing the mouse button while the mouse pointer is over the Collider attached to this GameObject.                                                                                                                                           |
| `OnMouseUpAsButton`                    | OnMouseUpAsButton is only called when the mouse is released over the same Collider as it was pressed.                                                                                                                                                    |
| `OnParticleCollision`                  | OnParticleCollision is called when a particle hits a Collider.                                                                                                                                                                                           |
| `OnParticleSystemStopped`              | OnParticleSystemStopped is called when all particles in the system have died, and no new particles will be born. New particles cease to be created either after Stop is called, or when the duration property of a non-looping system has been exceeded. |
| `OnParticleTrigger`                    | OnParticleTrigger is called when any particles in a Particle System meet the conditions in the trigger module.                                                                                                                                           |
| `OnParticleUpdateJobScheduled`         | OnParticleUpdateJobScheduled is called when a Particle System's built-in update job has been scheduled.                                                                                                                                                  |
| `OnPostRender`                         | Event function that Unity calls after a Camera renders the scene.                                                                                                                                                                                        |
| `OnPreCull`                            | Event function that Unity calls before a Camera culls the scene.                                                                                                                                                                                         |
| `OnPreRender`                          | Event function that Unity calls before a Camera renders the scene.                                                                                                                                                                                       |
| `OnRenderImage`                        | Event function that Unity calls after a Camera has finished rendering, that allows you to modify the Camera's final image.                                                                                                                               |
| `OnRenderObject`                       | OnRenderObject is called after camera has rendered the Scene.                                                                                                                                                                                            |
| `OnTransformChildrenChanged`           | Called when the list of direct children of a GameObject's Transform changes.                                                                                                                                                                             |
| `OnTransformParentChanged`             | Called when a direct or indirect parent of a GameObject's Transform changes.                                                                                                                                                                             |
| `OnTriggerEnter`                       | Called when a collider enters a trigger collider.                                                                                                                                                                                                        |
| `OnTriggerEnter2D`                     | Sent when another object enters a trigger collider attached to this object (2D physics only).                                                                                                                                                            |
| `OnTriggerExit`                        | OnTriggerExit is called when a collider stops touching a trigger.                                                                                                                                                                                        |
| `OnTriggerExit2D`                      | Sent when another object leaves a trigger collider attached to this object (2D physics only).                                                                                                                                                            |
| `OnTriggerStay`                        | Called once per physics update for every collider that is touching the trigger.                                                                                                                                                                          |
| `OnTriggerStay2D`                      | Sent once per physics update when another object is within a trigger collider attached to this object (2D physics only).                                                                                                                                 |
| `OnValidate`                           | Editor-only function that Unity calls when the script is loaded or a value changes in the Inspector.                                                                                                                                                     |
| `OnWillRenderObject`                   | Called for each camera if the object is visible and not a UI element.                                                                                                                                                                                    |
| `Reset`                                | Reset a component to default values.                                                                                                                                                                                                                     |
| `Start`                                | Start is called on the frame when a script is enabled just before any of the Update methods are called the first time.                                                                                                                                   |
| `Update`                               | Update is called every frame, if the MonoBehaviour is enabled.                                                                                                                                                                                           |
# Important Methods of a `MonoBehaviour`
## `MonoBehaviour.Awake()`
`Awake()` is called when loading an instance of the script component.
- Use `Awake` to initialize variables or states before the application starts or for setting up references between components.
- `Awake` is called only once during the lifetime of the script instance.
- Script's lifetime lasts until the scene that contains it is unloaded.
- If the scene is loaded again, unity loads the script instance again and the `Awake` method is called.

Unity calls `Awake` if the following conditions are met:
- The `GameObject` the script is attached to is active in the Hierarchy and initializes on scene load.
- The `GameObject` the script is attached to goes from inactive to active.
- After initialization of the parent `GameObject` created with `GameObject.Instantiate`.

> Unity calls `Awake` regardless of the value of `Behaviour.enabled` for the script component itself, as long as the other conditions are met.
> It is always executed before the `MonoBehaviour.Start()`
> Use the Awake method to set up internal references (fields that are attached to the script itself).
## `MonoBehaviour.Start()`
- It is called just before the first frame update only if the script instance is enabled.
- It is typically used for initialization that depends on other objects' valid states in the scene, since it runs after all Awake calls have been made.

> Use the Start method to set up external references.
## `MonoBehaviour.Update()`
- Update runs once per frame.
- It can be used to handle user input, animations, or operations that need to be checked continuously throughout the game.
- If the `MonoBehaviour` or the script is disabled, then Update won't run.
## `MonoBehaviour.FixedUpdate()`
- `FixedUpdate` is called at regular intervals, regardless of the frames.
- It is designed for physics calculations and operations.
- If the movement heavily relies on physics, then `FixedUpdate` can also be used to handle user inputs instead of the `Update` method.
- Its frequency can be adjusted in the project's settings in the Unite Editor.

**Changing the timestamp for the `FixedUpdate`:**
Navigate to `Edit -> Project Settings -> Time`. 
Change the fixed timestamp value to the desired value.

> 0.02 value means there'll be 50 fixed updates per second and a value of 0.01 means there'll be 100 fixed updates per second.
## `MonoBehaviour.LateUpdate()`
- `LateUpdate` is called after all update methods have been called on that frame.
- This method is suitable for camera movements or actions that occurred earlier in the frame, ensuring changes are reflected correctly.
## Execution Order
- `Awake`: Called when the script instance is loaded, before Start method. It is typically used for initializations that need to happen before anything else.
- `Start`: Called before the first frame update, but only if the script is enabled. It is used for initializations that depend on other scripts or objects being initialized.
- `FixedUpdate`: Called at a fixed interval, independent of the frame rate. It is mainly used for physics calculations and in called before Update in each frame.
- `Update`: Called once per frame. It is used for regular game logic, movement, and input handling.
- `LateUpdate`: Called after all Update methods have been executed. It is often used for camera or follow logic that needs to happen after everything else has updated.

