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
- [x] Sprite shape profile
- [x] Sprite shape controller
# Game Components
- [x] Sprite renderer
- [x] Rigid body component and rigid body 2d (also its different properties - refer to Unity editor)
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
# Thruster Visuals
```cs
using UnityEngine;

public class LanderVisuals : MonoBehaviour
{
    // Adding references to the thruster particle systems
    [SerializeField] private ParticleSystem leftThrusterParticleSystem;
    [SerializeField] private ParticleSystem middleThrusterParticleSystem;
    [SerializeField] private ParticleSystem rightThrusterParticleSystem;

    private void Start()
    {
        // Diabling the left thruster particle system
        ParticleSystem.EmissionModule leftThrusterEmission = leftThrusterParticleSystem.emission;
        leftThrusterEmission.enabled = false;
    }
}
```
- [ ] C Sharp Events
- [ ] Delegates
- [ ] Null Conditional Operator

**Using events in the Lander Script to trigger events based on what buttons are being pressed**
```cs
using System;
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
    public event EventHandler OnUpForce;
    public event EventHandler OnRightForce;
    public event EventHandler OnLeftForce;

    private Rigidbody2D landerRigidBody2D;

    private void Awake()
    {
        landerRigidBody2D = GetComponent<Rigidbody2D>();
    }

    private void FixedUpdate()
    {
        // Runs at fixed intervals (suited for listening to inputs where we have to hold the buttons)
        if (Keyboard.current.upArrowKey.isPressed)
        {
            float force = 700f;
            landerRigidBody2D.AddForce(force * transform.up * Time.deltaTime);
            // Firing up an event for the force
            OnUpForce?.Invoke(this, EventArgs.Empty);
        }

        if (Keyboard.current.leftArrowKey.isPressed)
        {
            float turnSpeed = +100f;
            landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
            // Firing up an event for the force
            OnLeftForce?.Invoke(this, EventArgs.Empty);
        }

        if (Keyboard.current.rightArrowKey.isPressed)
        {
            float turnSpeed = -100f;
            landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
            // Firing up an event for the force
            OnRightForce?.Invoke(this, EventArgs.Empty);
        }
    }
}
```

**Using a custom script to handle the visuals and decouple the logic from visuals:** `LanderVisuals`
```cs
using UnityEngine;

public class LanderVisuals : MonoBehaviour
{
    // Adding references to the thruster particle systems
    [SerializeField] private ParticleSystem leftThrusterParticleSystem;
    [SerializeField] private ParticleSystem middleThrusterParticleSystem;
    [SerializeField] private ParticleSystem rightThrusterParticleSystem;

    private Lander lander;

    private void Awake()
    {
        lander = GetComponent<Lander>();

        lander.OnUpForce += Lander_OnUpForce;
        lander.OnLeftForce += Lander_OnLeftForce;
        lander.OnRightForce += Lander_OnRightForce;
        lander.OnBeforeForce += Lander_OnBeforeForce;

        // Set every thruster particle system to false
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(middleThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, false);
    }

    private void Lander_OnUpForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, true);
        SetEnabledThrusterParticleSystem(middleThrusterParticleSystem, true);
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, true);
    }

    private void Lander_OnLeftForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, true);
    }

    private void Lander_OnRightForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, true);
    }

    private void Lander_OnBeforeForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(middleThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, false);
    }

    private void SetEnabledThrusterParticleSystem(ParticleSystem particleSystem, bool enabled)
    {
        ParticleSystem.EmissionModule emissionModule = particleSystem.emission;
        emissionModule.enabled = enabled;
    }
}
```
# Fuel Pickups
- [ ] isTrigger on Collider 2D
- [ ] OnTriggerEnter2D

**Adding a fuel pickup**
```cs
// In the lander script
private void OnTriggerEnter2D(Collider2D collider2D)
{
    if (collider2D.gameObject.TryGetComponent(out FuelPickup fuelPickup)) // here FuelPickup is another monobehavior script which is attached to the FuelPickup GameObject in the Unity Editor
    {
        float addFuelAmount = 10f;
        fuelAmount += addFuelAmount;
    }
}
```
# Game Manger, Singleton
- A general script for managing general game logic like score calculation, etc. (The `GameManager` is just the name of the script)
- [ ] Singleton Pattern - a way to access a global reference

**Properties in C Sharp**
```cs
public class Lander : MonoBehaviour {
	public static Lander Instance {get; private set;}
	
	private void Awake() {
		Instance = this;
	}
}
```
# UI
- [ ] Canvas (Hierarchy -> Create -> UI -> Canvas)
- [ ] EventSystem
- [ ] TextMeshPro (for world text objects) and TextMeshProUGUI (for UI objects) - in `[SerializeField] private TextMeshProUGUI statsTextMesh;` to get an external reference
- [ ] 