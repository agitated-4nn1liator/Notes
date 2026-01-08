# Unity's Collision Callback Methods
Unity's Collision callback methods detect physical interactions between `GameObjects` with colliders and [[Rigidbody]] components, with 3D variants using physics and 2D variants using for sprite-based games.

`OnCollisionEnter` and `OnCollisionEnter2D` 
- These trigger once when a collision first begins.
- `OnCollisionEnter(Collision collision)` provides 3D contact point and forces.
- `OnCollisionEnter2D(Collision2D collision2D)` handles 2D collisions with relative velocity.
- Use these methods for initial impacts like damage on hit.

`OnCollisionExit` and `OnCollisionExit2D`
- Called once when colliders stop touching after separation.
- Ideal for cleanups like ending effects or respawning.
- Parameters match their Enter counterparts for collision details.

`OnCollisionStay` and `OnCollisionStay2D`
- These execute every Physics frame (`FixedUpdate`) while colliders remain in contact.
- Useful for continuous effects like friction damage or platform standing checks; throttle with counters to avoid spam.

`OnParticleCollision`
- Fires on `GameObjects` hit by `ParticleSystem` collisions (requires Collider, no [[Rigidbody]] needed).
- It takes in the parameter `ParticleCollisionEvent array` for hit points and velocities; suited for particle effects like explosions damaging targets.
# `Collision2D`
#ScriptingAPI 
- This class represents the details returned by 2D Physics callback methods discussed above.
- It details which `Collider2D` and `Rigidbody2D` pairs are involved in collision as well as contact points where the `Collider2D` meet.
- Note that during the `OnColliderExit2D`, there are no contacts to be retrieved.

| **Property**       | **Description**                                                                                                                                                      |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `collider`         | The incoming `Collider2D` involved in the collision with the other `otherCollider`.                                                                                  |
| `contactCount`     | Gets the number of contacts for this collision.                                                                                                                      |
| `contacts`         | The specific points of contact with the incoming `Collider2D`. You should avoid using this as it produces memory garbage. Use `GetContact` or `GetContacts` instead. |
| `enabled`          | Indicates whether the collision response or reaction is enabled or disabled.                                                                                         |
| `gameObject`       | The incoming `GameObject` involved in the collision.                                                                                                                 |
| `otherCollider`    | The other `Collider2D` involved in the collision with the collidion.                                                                                                 |
| `otherRigidbody`   | The other `Rigidbody2D` involved in the collision with the `rigidbody`.                                                                                              |
| `relativeVelocity` | The relative linear velocity of the two colliding objects (Read only).                                                                                               |
| `rigidbody`        | The incoming `Rigidbody2D` involved in the collision with the `otherRgidbody`.                                                                                       |
| `transform`        | The transform property of the incoming object involved in the collision.                                                                                             |
**Public Methods**

| **Methods**   | **Description**                                                                 |
| ------------- | ------------------------------------------------------------------------------- |
| `GetContact`  | Gets the contact point at the specified index.                                  |
| `GetContacts` | Retrieves all contact points for contacts between collider and `otherCollider`. |
# Angular Collisions
For decision making on Angular collisions we can use the dot product of the Global up vector and the local transform up vector of the `Rigidbody2D` to determine the angle of the colliding `Rigidbody2D`.

For instance, to check the dot products of the various angles, we can use the following logic;
```csharp
// same direction (0 degrees)
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0, 1)));
// Output - 1

// 45 degrees angle
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0.5f, 0.5f))); 
// Output - 0.5

// perpendicular (90 degrees)
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(1, 0)));
// Output - 0

// opposite (180 degrees)
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0, -1))); 
// Output - -1
```

**An example script for checking the landing angle of a Lander**
```csharp
using System;
using UnityEngine;

public class Lander : MonoBehaviour {
	// check landing angle
	float dotVector = Vector2.Dot(Vector2.up, transform.up);
	float minDotVector = 0.90f;
	if(dotVector < minDotVector)
	{
	    Debug.Log("Landed on a too steep angle!");
	    return;
	}
}
```
- In the above code, the `dotVector` is calculated between the global up vector and the local transform vector of the Lander.
- A threshold is set for the `minDotVector` that determines how forgiving the landing should be.
- A value of `0.90f` is assigned to the `minDotVector` that makes the Lander accept the landing if the angle between the global up and the local transform up is slightly below 90 degrees, otherwise the landing will fail.

