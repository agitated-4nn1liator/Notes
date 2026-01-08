Forces can be added to the [[Rigidbody]] components that are attached to any [[Game Objects]]. Adding a `Rigidbody` component to a Game Object allows the object to be controlled by the Unity's physics engine.
# Adding an Upward Force
**Using an explicit `Vector2` as the parameter:**
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
	private Rigidbody2D landerRigidBody2D;
	
	private void Awake() 
	{
		landerRigidBody2D = GetComponent<Rigidbody2D>();
	}
	
    private void FixedUpdate()
    {
        if(Keyboard.current.upArrowKey.isPressed)
        {
            landerRigidBody2D.AddForce(new Vector2(0, 1));
        }
    }
}
```

- The above code applies a force to the `Rigidbody2D` in the upward direction.
- The `AddForce` method is used to add a physical force to a Rigidbody2D, which causes the object to accelerate based on its mass.
- The `AddForce` method takes in a `Vector2` as the force to apply on the `Rigidbody2D`.
- If no other parameter is provided, then Unity uses `ForceMode2D.Force` by default, which applies the force continuously over time.

> This script will apply an upwards force strictly in the world's positive y-direction, regardless of the object's rotation.

**Using the [[Transform]] component property:**
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
	private Rigidbody2D landerRigidBody2D;
	
	private void Awake() 
	{
		landerRigidBody2D = GetComponent<Rigidbody2D>();
	}
	
    private void FixedUpdate()
    {
        if(Keyboard.current.upArrowKey.isPressed)
        {
            landerRigidBody2D.AddForce(transform.up);
        }
    }
}
```

- This script applies a force to the `Rigidbody2D` in the direction that the Game Object is currently facing (local up direction).
- The `transform.up` property returns a `Vector2` representing the upward direction of the object in world coordinates, so the force will always push the object up relative to its own orientation, regardless of how it is rotated.

> This script applies the upwards force taking the object's rotation into account.

**Refactoring the above code to follow best coding principles:**
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
	private Rigidbody2D landerRigidBody2D;
	
	private void Awake() 
	{
		landerRigidBody2D = GetComponent<Rigidbody2D>();
	}
	
    private void FixedUpdate()
    {
        if(Keyboard.current.upArrowKey.isPressed)
        {
	        float force = 700f;
            landerRigidBody2D.AddForce(force * transform.up * Time.deltaTime);
        }
    }
}
```

- Adding the time factor to the equation makes the movement dependent on the time between each frames. 
- This disregards the frame rate at which the game is running. 
- Although if the force is applied within the `FixedUpdate` method, we technically don't need it as the update will happen every fixed interval but it is recommended to include it in order to avoid any weird behavior. 
- However, if we are updating in the update method, the `Time.deltaTime` is a must.
# Adding a Rotational Force
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
	private Rigidbody2D landerRigidBody2D;
	
	private void Awake() 
	{
		landerRigidBody2D = GetComponent<Rigidbody2D>();
	}
	
    private void FixedUpdate()
    {
        if(Keyboard.current.rightArrowKey.isPressed)
        {
	        float turnSpeed = -100f;
            landerRigidBody2D.AddTourque(turnSpeed * Time.deltaTime);
        }
        
        if(Keyboard.current.leftArrowKey.isPressed)
        {
	        float turnSpeed = +100f;
            landerRigidBody2D.AddTourque(turnSpeed * Time.deltaTime);
        }
    }
}
```

- To add rotation to a `Rigidbody`, we can use the `AddTorque` method.
- A negative torque means a clockwise rotation and a positive torque implies an counter-clockwise rotation.
- Here too, adding the `TIme.deltaTime` property makes the update frame-rate independent.