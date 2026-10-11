- In Unity to identify the [[Game Objects]], we use its associated components.
- Every Game Object has some specific component that we can look for to distinguish that game object from the rest of the objects in the scene.
- To do so, we can use Strings to retrieve the components attached to any game object and check if the component matches what we are looking for.
- However, hardcoding the String values for checking whether a certain component exists on the Game Object or not is a bad practice.
- Instead, we should aim to fetch the Component itself and match whether the component matches the specific type or not.

**For example:**
```csharp
using System;
using UnityEngine;

public class Lander : MonoBehaviour {
	private void OnCollisionEnter2D(Collision2D collision2d) {
		// check where the collision happened
        if(!collision2d.gameObject.TryGetComponent(out LandingPad landingPad))
        {
            return;
        }
	}
}
```
The code checks if a collision occurred with a `GameObject` that has a `LandingPad` component attached; if not, it logs a crash message and exits the method early.

`TryGetComponent`
- It attempts to retrieve a specified component from a `GameObject` without throwing an exception if the component is missing. 
- It returns a `boolean` indicating success: true if the component is found and assigned, false otherwise.

**The `out` keyword:**
- It enables passing a variable by reference to a method, allowing the method to modify the caller's variable. 
- Unlike `ref`, `out` does not require the variable to be initialized beforehand, and the method must assign a value to it before returning. 
- Here, `out LandingPad landingPad` declares and potentially assigns the component reference if found.

> For more information on the `out` keyword, refer to the [[in, ref And out Modifiers]] article.

