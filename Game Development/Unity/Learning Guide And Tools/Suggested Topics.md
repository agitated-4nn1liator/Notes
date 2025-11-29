- [x] Rendering Pipelines
- [x] MonoBehaviour Script
- [x] GameObject and Components
- [x] Sprites
- [x] Sprite Shapes
- [x] Sprite Renderer (and its properties - draw modes - sliced uses 9-slices)
- [x] Global Volume
- [x] Post-processing
- [x] Global Light 2D and light intensity
- [x] Project Structure
# Assets (Project Window)
- [x] Prefabs - pre fabricated object (making new prefabs)
- [x] Prefab variants
- [ ] Sprite shape profile / Sprite shape controller
# Game Components
- [ ] Sprite renderer
- [ ] Rigid body component and rigid body 2d (also its different properties - refer to Unity editor)
- [ ] RigidBody2D properties - Simulated, Mass, Linear Damping (friction), angular damping (rotation friction), gravity scale, interpolate
- [ ] Collider components (such as box collider, polygon collider, etc)

# C-Sharp
- [ ] Update and Start methods
- [ ] Awake method and other methods also included while inheriting the MonoBehaviour class and their execution order
- [ ] FixedUpdate method - runs on fixed interval (Edit -> Project Settings -> Time (timestamp unit is seconds))
- [ ] Listening to player inputs (input manager (old), input system package (new)) (Edit -> Project Settings -> Player -> Other settings -> Configuration -> Active Input handling)
- [ ] Keyboard class (UnityEngine.InputSystem)
## Player Inputs
- checking if up arrow key is pressed using input system package
```cs
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
    private void Update()
    {
        if(Keyboard.current.upArrowKey.isPressed) // using the new input system
        {
            Debug.Log("Up!");
        }
    }
}
```
- To do the same using input manager
```cs
public class Lander : MonoBehaviour
{
    private void Update()
    {
        if(Input.GetKey(KeyCode.UpArrow)) // using the legacy input manager
        {
            Debug.Log("Up!");
        }
    }
}
```
## Adding Forces and Vectors
- [ ] `landerRigidBody2D.AddForce(new Vector2(0, 1));` (moves based on the global vectors) (check the vector class of csharp)
- [ ] `landerRigidBody2D.AddForce(transform.up);` (moved based on the rotation of the global object - parent of the sprite)
- [ ] `landerRigidBody2D.AddForce(transform.up * Time.deltaTime);` - adding the time factor to the equation makes the movement dependent on the time between each frames. This disregards the frame rate at which the game is running. Although if the force is applied within the FixedUpdate method, we technically don't need it as the update will happen every fixed interval but it is recommended to include it in order to avoid any weird behavior. However, if we are updating in the update method, the Time.deltaTime is a must.
- [ ] To add rotation, we use AddTorque - `landerRigidBody2D.AddTorque(+5 * Time.deltaTime);` - we multiply with positive value to rotate left and negative to rotate right
# Cinemachine
- After we've added the cinemachine package to the project, we can't directly modify the camera settings because cinemachine will be controlling it. Any changes will have to be made to the cinemachine itself.
- Adding cinemachine (window -> package management -> package manager -> unity registry -> cinemachine)
## Camera Settings
- [ ] Orthographic size
- [ ] Following the player with the camera (Inspector view of cinemachine -> procedural components -> position control -> position composer) This will add a new component asking that camera needs to follow a target (Lens -> tracking target -> set to the player GameObject)
- [ ] Dead zones 
- [ ] Game view guides
# 2D sorting order
- Since the 2d camera uses the orthographic mode to render objects, the objects are rendered in layer.
- We can add multiple layers using the additional settings of the sprites in inspector window (additional settings -> sorting layer -> add sorting layer) - we can also adjust the order of sorting layers in layers tab which are sorted from top to bottom. Top one will be in the back and bottom one will be in the front
- We can also define the order of sprites on the same layer. lower order will be in the back while higher order in the front
# Testing when collision happens (Landing detection)
- [ ] OnCollision methods
- [ ] For angular collision decision making, we can use the dot product (0 degrees -> 1, 45 degrees -> 0.5, 90 deg -> 0, 180 deg -> -1)
- [ ] To check the dot products of the various angles, we can use the following code
```cs
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0, 1))); // same direction (0 degrees)
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0.5f, 0.5f))); // 45 degrees angle
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(1, 0))); // perpendicular
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0, -1))); // opposite (180 degrees)
```
- [ ] Global vectors (Vector2.up) and local vector (transform.up)
# Landing Pad (differentiating between terrain and landing pad)
## CSahrp
- [ ] Not using strings to identify the objects. Use classes.
- [ ] Keywords - ref, out, in

```cs
if(collision2d.gameObject.TryGetComponent(out LandingPad landingPad))
 {
     Debug.Log("Crashed on the terrain!");
     return;
 }
```
- This method will let you know if there is any error at compile time itself rather than relying on hard coded strings.
## Adding Score Multiplier
```cs
using UnityEngine;

public class LandingPad : MonoBehaviour
{
    [SerializeField] private int scoreMultiplier; // this will make the field available in the unity editor
}
```
## Displaying the score multiplier dynamically
- [ ] TextMeshPro - for world text
- [ ] TextMeshProUGUI - for UI text

```cs
using TMPro;
using UnityEngine;

public class LandingPadVisual : MonoBehaviour
{
    [SerializeField] private TextMeshPro scoreMultiplierTextMesh;

    private void Awake()
    {
        LandingPad landingPad = GetComponent<LandingPad>();
        scoreMultiplierTextMesh.text = "x" + landingPad.GetScoreMultiplier();
    }
}
```
