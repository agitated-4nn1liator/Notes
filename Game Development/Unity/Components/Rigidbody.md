- `Rigidbody` is the component that allows the [[Game Objects]] to interact with the Physics engine.
- They allow objects to respond to forces like gravity, collisions and external impulses, resulting in realistic movements and interactions.
- Unity provides 2 types of `Rigidbody` components - `Rigidbody` and `Rigidbody 2D`.
- The difference between these two components lies between the dimensionality of the physics simulation they handle.

> [!Important]
> There is a difference between `Rigidbody` and [[Collider Component]]s.
> A good way to think about it is:
> - A collider is a shape that can be hit, like a ground, or any static object.
> - A `rigidbody` is the object that moves according to physics. 
# Property Settings

| **Property**            | **Function**                                                                                                                                                                                                                                                                                                                                                                     |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Body type**           | It defines how the object interacts with the physics system.                                                                                                                                                                                                                                                                                                                     |
| *Static*                | The object does not move under physics simulation. It is immovable and acts as a ground or a wall. It only collides with the dynamic bodies.                                                                                                                                                                                                                                     |
| *Dynamic*               | It is the default type for objects that should move. It is fully affected by forces, gravity, and collisions. It can collide with all other body types.                                                                                                                                                                                                                          |
| *Kinematic*             | The object moves under simulation but is not affected by forces or gravity. It is controlled manually via scripting (using `MovePosition`, or `MoveRotation`) and primarily interacts with dynamic bodies.                                                                                                                                                                       |
| **Material**            | This field holds a Physics Material 2D that defines the physical properties of the surface like its friction and bounciness. It allows affects like making a ball bounce or an object slide.                                                                                                                                                                                     |
| **Simulated**           | Used to enable or disable the object and any attached collider from interfacing with the 2D physics simulation. If enabled, the object moves via the simulation. If disabled, the object won't be affected by the simulation (gravity and physics forces are not applied).                                                                                                       |
| **Use Auto Mass**       | When enables, the object's mass is automatically calculated based on the area and density properties of all attached [[Collider Component]]. It provides a physically consistent mass calculation based on the object's shape and material density.                                                                                                                             |
| **Mass**                | It determines how heavy the object is. The value influences how much force is required to accelerate or decelerate the object. Heavier objects are less affected by collisions with lighter objects. It is only editable when the Use Auto Mass property is disabled.                                                                                                            |
| **Linear Damping**      | It defines the rate at which the object's linear velocity decays. Any `GameObject` with a linear damping will eventually come to a stop, even if no other forces (like gravity) are acting upon it. A value of 0 means the object will move indefinitely unless acted upon by an external force. Higher values increase the drag effect, causing the object to slow down faster. |
| *Start Awake*           | `Rigidbody 2D` is active in the simulation from the start.                                                                                                                                                                                                                                                                                                                       |
| **Angular Damping**     | It defines the rate at which the object's angular velocity decays. An object with angular damping will eventually stop rotating.                                                                                                                                                                                                                                                 |
| **Gravity Scale**       | It is a multiplier applied to the global gravity setting defined by the Project's Physics 2D setting. A value of 1 means the object is affected by the gravity normally. A value of 0 means the object will float as if it is in space. A negative value makes the object fall "up".                                                                                             |
| **Collision Detection** | It controls how collisions are detected, which can help prevent the fast-moving objects from passing through.                                                                                                                                                                                                                                                                    |
| *Discrete (Default)*    | Collisions are checked only at the time of physics update. This is the most performant option but can result in fast-moving objects "tunnelling" (passing through thin colliders).                                                                                                                                                                                               |
| *Continuous*            | Unity calculates if a collision will occur between physics updates and moves the object to the point of impact. This is more CPU-intensive but prevents tunnelling for fast-moving objects.                                                                                                                                                                                      |
| **Sleeping Mode**       | It manages how the physics engine saves performance when an object is at rest.                                                                                                                                                                                                                                                                                                   |
| *Never Sleep*           | The object is never allowed to sleep, constantly using CPU resources even when stationary (avoid if possible).                                                                                                                                                                                                                                                                   |
| *Start Awake*           | `Rigidbody2D` begins active at scene start and can enter sleep mode automatically if its speed drops below thresholds like linear sleep tolerance (0.01 m/s) after a time-to-sleep countdown (default 0.5 s). After asleep, collisions or forces wake it up.                                                                                                                     |
| *Start Asleep*          | `Rigidbody2D` begins inactive until a force of collision wakes it up.                                                                                                                                                                                                                                                                                                            |
| **Interpolate**         | It smooths out jerky movement that can happen because physics updates occur at a fixed rate, while rendering happens at a variable frame rate.                                                                                                                                                                                                                                   |
| *None (Default)*        | No smoothing is applied. Movement might appear jerky.                                                                                                                                                                                                                                                                                                                            |
| *Interpolate*           | Movement is smoothed based on the object's position in previous pframes.                                                                                                                                                                                                                                                                                                         |
| *Extrapolate*           | Movement is smoothed based on an estimation of the object's position in the next frame.                                                                                                                                                                                                                                                                                          |
| **Constraints**         | Restrictions on the `Rigidbody 2D`'s motion.                                                                                                                                                                                                                                                                                                                                     |
| *Freeze Position*       | Stops the object moving in the world's X and Y axes selectively.                                                                                                                                                                                                                                                                                                                 |
| *Freeze Rotation*       | Stops the object from rotating around the world's Z axis selectively.                                                                                                                                                                                                                                                                                                            |
> The documentation for the `Rigidbody` in the Scripting API is available on [this page](https://docs.unity3d.com/ScriptReference/Rigidbody.html). Refer to the documentation to learn about the properties and methods of the `Rigidbody` class.

# `Rigidbody` Script
#ScriptingAPI
**To get the Rigidbody2D component from the attached Game Object, we can use:**
```csharp
using System;
using UnityEngine;

public class Lander : MonoBehaviuor {
	private Rigidbody2D landerRigidBody2D;
	
	private void Awake() {
		landerRigidBody2D = GetComponent<Rigidbody2D>();
	}
}
```

- Adding a `Rigidbody` component will put its motion under the control of the Unity's physics engine.
- Even without adding any code, a `Rigidbody` object will be pulled downward by gravity and will react to collisions with incoming objects if the right [[Collider Component]] is also present.
- The `Rigidbody` also has a scripting API that lets you apply forces to the object and control it in a physically realistic way.
- In a script, the `FixedUpdate` function is recommended as the place to apply forces and change `Rigidbody` settings, as opposed to `Update` which handles most other frame update tasks.
- This is because the physics updates are carried out in measured time steps that don't coincide with the frame updates.
- `FixedUpdate` is called immediately before each physics update and so any changes made there will be processed directly.
## Properties

| **Property**             | **Description**                                                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `angularDamping`         | The angular damping of the object.                                                                                                 |
| `angularVelocity`        | The angular velocity vector of the `Rigidbody` measured in radians per second.                                                     |
| `centerOfMass`           | The center of mass relative to the transform's origin.                                                                             |
| `collisionDetectionMode` | The `Rigidbody's` collision detection mode.                                                                                        |
| `detectCollisions`       | Boolean value indicating if the collision detection should be enabled (enabled by default).                                        |
| `freezeRotation`         | Controls whether physics will change the rotation of the object.                                                                   |
| `isKinematic`            | Controls whether the physics affect this `Rigidbody`.                                                                              |
| `linearDamping`          | The linear damping of the `Rigidbody` linear velocity.                                                                             |
| `linearVelocity`         | The linear velocity vector of the `Rigidbody`. It represents the rate of change in the `Rigidbody's` position.                     |
| `mass`                   | The mass of the `Rigidbody`.                                                                                                       |
| `maxAngularVelocity`     | The maximum angular velocity of the `Rigidbody` measured in radians per second (default is 7 and the range is from 0 to infinity). |
| `maxLinearVelocity`      | The maximum linear velocity of the `Rigidbody` measured in meters per second.                                                      |
| `position`               | The position of the `Rigidbody`.                                                                                                   |
| `rotation`               | The rotation of the `Rigidbody`.                                                                                                   |
| `sleepThreshold`         | The mass-normalized energy threshold, below which objects start going to sleep.                                                    |
| `useGravity`             | Controls whether gravity affects the rigidbody.                                                                                    |
| `worldCenterOfMass`      | The center of mass of the `Rigidbody` in world space (Read only).                                                                  |
