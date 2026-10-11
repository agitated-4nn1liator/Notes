> [!Tip]
> Always separate visual from the logic. Make a container for the game object which has the logic component attached to it and place the visual inside the container object.
> Make sure that all the logic (scripts) are attached to the parent game object.
> - The logic component go on the container object.
> - The visual components are attached to the child object.

# Character Controller Script
This code only registers the keys and calculates the movement vector based on the keys being pressed.
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Player : MonoBehaviour
{
    private void Update() {
	    // the character moves in 2d so movement vector can be stored in a vector2 with x axis used for left and right and y axis used for up and down
        Vector2 inputVector = new Vector2(0, 0);
        if(Input.GetKey(KeyCode.W)) {
            inputVector.y = +1;
        }
        if(Input.GetKey(KeyCode.S)) {
            inputVector.y = -1;
        }
        if(Input.GetKey(KeyCode.A)) {
            inputVector.x = -1;
        }
        if(Input.GetKey(KeyCode.D)) {
            inputVector.x = +1;
        }

		// when 2 keys are pressed together, w and d then the value of the vecotr becomes (1,1) which makes the character moves faster diagonally than in a straight line. Using normalized makes the values (0.71, 0,71) so the actual speed become 1 overall.
        inputVector = inputVector.normalized;

        Debug.Log(inputVector);
    }
}
```