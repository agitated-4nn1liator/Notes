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
- [x] RigidBody2D properties - Simulated, Mass, Linear Damping (friction), angular damping (rotation friction), gravity scale, interpolate
- [x] Collider components (such as box collider, polygon collider, etc)

# C-Sharp
- [x] Update and Start methods
- [x] Awake method and other methods also included while inheriting the MonoBehaviour class and their execution order
- [x] FixedUpdate method - runs on fixed interval (Edit -> Project Settings -> Time (timestamp unit is seconds))
- [x] Listening to player inputs (input manager (old), input system package (new)) (Edit -> Project Settings -> Player -> Other settings -> Configuration -> Active Input handling)
- [x] Keyboard class (UnityEngine.InputSystem)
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
- [x] `landerRigidBody2D.AddForce(new Vector2(0, 1));` (moves based on the global vectors) (check the Vector2 struct of csharp)
- [x] `landerRigidBody2D.AddForce(transform.up);` (moved based on the rotation of the global object - parent of the sprite)
- [x] `landerRigidBody2D.AddForce(transform.up * Time.deltaTime);` - adding the time factor to the equation makes the movement dependent on the time between each frames. This disregards the frame rate at which the game is running. Although if the force is applied within the FixedUpdate method, we technically don't need it as the update will happen every fixed interval but it is recommended to include it in order to avoid any weird behavior. However, if we are updating in the update method, the Time.deltaTime is a must.
- [x] To add rotation, we use AddTorque - `landerRigidBody2D.AddTorque(+5 * Time.deltaTime);` - we multiply with positive value to rotate left and negative to rotate right
# Cinemachine
- After we've added the cinemachine package to the project, we can't directly modify the camera settings because cinemachine will be controlling it. Any changes will have to be made to the cinemachine itself.
- Adding cinemachine (window -> package management -> package manager -> unity registry -> cinemachine)
## Camera Settings
- [x] Orthographic size
- [x] Following the player with the camera (Inspector view of cinemachine -> procedural components -> position control -> position composer) This will add a new component asking that camera needs to follow a target (Lens -> tracking target -> set to the player GameObject)
- [x] Dead zones 
- [x] Game view guides
# 2D sorting order
- Since the 2d camera uses the orthographic mode to render objects, the objects are rendered in layer.
- We can add multiple layers using the additional settings of the sprites in inspector window (additional settings -> sorting layer -> add sorting layer) - we can also adjust the order of sorting layers in layers tab which are sorted from top to bottom. Top one will be in the back and bottom one will be in the front
- We can also define the order of sprites on the same layer. lower order will be in the back while higher order in the front
# Testing when collision happens (Landing detection)
- [x] OnCollision methods
- [x] For angular collision decision making, we can use the dot product (0 degrees -> 1, 45 degrees -> 0.5, 90 deg -> 0, 180 deg -> -1)
- [x] To check the dot products of the various angles, we can use the following code
```cs
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0, 1))); // same direction (0 degrees)
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0.5f, 0.5f))); // 45 degrees angle
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(1, 0))); // perpendicular
Debug.Log(Vector2.Dot(new Vector2(0, 1), new Vector2(0, -1))); // opposite (180 degrees)
```
- [x] Global vectors (Vector2.up) and local vector (transform.up)
# Landing Pad (differentiating between terrain and landing pad)
## CSahrp
- [ ] Not using strings to identify the objects. Use classes.
- [ ] Keywords - ref, out, in

```cs
if(!collision2d.gameObject.TryGetComponent(out LandingPad landingPad))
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
- [ ] Event Listener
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
- [ ] Canvas (Hierarchy -> Create -> UI -> Canvas) Game Object and the components that are attached to it (Canvas, CanvasScaler, Graphic Raycaster)
- [ ] EventSystem Game Objecta and the components that are attached to it (EventSystem and Input UI Input Module)
- [ ] TextMeshPro (for world text objects) and TextMeshProUGUI (for UI objects) - in `[SerializeField] private TextMeshProUGUI statsTextMesh;` to get an external reference

**The following code is to manipulate the statusUI**
```cs
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class StatsUI : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI statsTextMesh;
    [SerializeField] private GameObject speedUpArrowGameObject;
    [SerializeField] private GameObject speedDownArrowGameObject;
    [SerializeField] private GameObject speedLeftArrowGameObject;
    [SerializeField] private GameObject speedRightArrowGameObject;
    [SerializeField] private Image fuelImage;

    private void Update()
    {
        UpdateStatsTextMesh();
    }

    private void UpdateStatsTextMesh()
    {
        speedUpArrowGameObject.SetActive(Lander.Instance.GetSpeedY() >= 0f);
        speedDownArrowGameObject.SetActive(Lander.Instance.GetSpeedY() < 0f);
        speedRightArrowGameObject.SetActive(Lander.Instance.GetSpeedX() >= 0f);
        speedLeftArrowGameObject.SetActive(Lander.Instance.GetSpeedX() < 0f);

        fuelImage.fillAmount = Lander.Instance.GetFuelAmountNormalized();

        statsTextMesh.text = GameManager.Instance.GetScore() + "\n" +
            Mathf.Round(GameManager.Instance.GetTime()) + "\n" +
            Mathf.Abs(Mathf.Round(Lander.Instance.GetSpeedX() * 10f)) + "\n" +
            Mathf.Abs(Mathf.Round(Lander.Instance.GetSpeedY()));
    }
}
```
# Landed UI
- [ ] cSharp Enums

**Following is the code for LandedUI:**
```cs
using TMPro;
using UnityEngine;

public class LandedUI : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI titleTextMesh;
    [SerializeField] private TextMeshProUGUI statsTextMesh;

    private void Start()
    {
        Lander.Instance.OnLanded += Lander_OnLanded;
        Hide();
    }

    private void Lander_OnLanded(object sender, Lander.OnLandedEventArgs e)
    {
        if(e.landingType == Lander.LandingType.Success)
        {
            titleTextMesh.text = "SUCCESSFUL LANDING!";
        }
        else
        {
            titleTextMesh.text = "<color=#ff0000>CRASH!</color>";
        }

        statsTextMesh.text = 
            Mathf.Round(e.landingSpeed * 2f) + "\n" +
            Mathf.Round(e.dotVector * 100f) + "\n" +
            "x" + e.scoreMultiplier + "\n" +
            e.score;

        Show();
    }

    private void Show()
    {
        gameObject.SetActive(true);
    }

    private void Hide()
    {
        gameObject.SetActive(false);
    }
}
```
> The Hide method is called inside Start instead of Awake. Because it we call the method in Awake the Game Object will be disabled and Start will never run failing to attach the events to the object.
# Start, Game Over, Restart
- [ ] State Machines (Design Pattern) - Waiting to start state, done state (or Normal state), game over state (uses enum for states)

**For lander explosion visuals (inside LanderVisuals.cs)**
```cs
   private void Lander_OnLanded(object sender, Lander.OnLandedEventArgs e)
   {
       switch(e.landingType)
       {
           case Lander.LandingType.TooFastLanding:
           case Lander.LandingType.TooSteepAngle:
           case Lander.LandingType.WrongLandingArea:
               Instantiate(landerExplosionVFX, transform.position, Quaternion.identity);
               gameObject.setActive(false);
                   break;
       }
   }
```
**To restart the game in LandedUI.cs:**
```cs
[SerializeField] private Button nextButton;

private void Awake()
{
    nextButton.onClick.AddListener(() =>
    {
        SceneManager.LoadScene(0);
    });
}
```

**To verify the scene name and index:**
In the Unity Editor, File -> Build Profiles (Ctrl + Shift + B) -> Scene List - Make sure the scene is selected and indexed correctly.
# Levels
- [ ] Vector3 class in CSharp

**For loading the level in the GameManager Script:**
```cs
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering;

public class GameManager : MonoBehaviour
{
    [SerializeField] private int levelNumber;
    [SerializeField] private List<GameLevel> gameLevelList;

    private void Start()
    {
        LoadCurrentLevel();
    }

    private void LoadCurrentLevel()
    {
        foreach(GameLevel gameLevel in gameLevelList)
        {
            if(gameLevel.GetLevelNumber() == levelNumber)
            {
                Instantiate(gameLevel, Vector3.zero, Quaternion.identity);
            }
        }
    }
```
- [ ] Instantiate method in the above code

**Starting next level:**
In LandedUI.cs
```cs
using System;
using TMPro;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class LandedUI : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI nextButtonTextMesh;
    [SerializeField] private Button nextButton;

    private Action nextButtonClickAction;

    private void Awake()
    {
        nextButton.onClick.AddListener(() =>
        {
            nextButtonClickAction();
        });
    }

    private void Start()
    {
        Lander.Instance.OnLanded += Lander_OnLanded;
    }

    private void Lander_OnLanded(object sender, Lander.OnLandedEventArgs e)
    {
        if(e.landingType == Lander.LandingType.Success)
        {
            titleTextMesh.text = "SUCCESSFUL LANDING!";
            nextButtonTextMesh.text = "CONTINUE";
            nextButtonClickAction = GameManager.Instance.GoToNextLevel;
        }
        else
        {
            titleTextMesh.text = "<color=#ff0000>CRASH!</color>";
            nextButtonTextMesh.text = "RETRY";
            nextButtonClickAction = GameManager.Instance.RetryLevel;
        }
}
```

In GameManager.cs
```cs
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering;
using UnityEngine.SceneManagement;

public class GameManager : MonoBehaviour
{
    private static int levelNumber = 1;

    public void GoToNextLevel()
    {
        levelNumber++;
        SceneManager.LoadScene(0);
    }

    public void RetryLevel()
    {
        SceneManager.LoadScene(0);
    }
}
```
# Zoom
**CinemachineCameraZoom2D.cs**
```cs
using Unity.Cinemachine;
using UnityEngine;

public class CinemachineCameraZoom2D : MonoBehaviour
{
    private const float NORMAL_ORTHOGRAPHIC_SIZE = 10f;
    public static CinemachineCameraZoom2D Instance { get; private set; }

    [SerializeField] private CinemachineCamera cinemachineCamera;

    private float targetOrthographicSize = 10f;

    private void Awake()
    {
        Instance = this;
    }

    private void Update()
    {
        float zoomSpeed = 2f;
        cinemachineCamera.Lens.OrthographicSize = Mathf.Lerp(cinemachineCamera.Lens.OrthographicSize, targetOrthographicSize, Time.deltaTime * zoomSpeed); // for smooth transition from zoomed-out state
    }

    public void SetTargetOrthofraphicSize(float targetOrthographicSize)
    {
        this.targetOrthographicSize = targetOrthographicSize;
    }

    public void SetNormalOrthographicSize()
    {
        SetTargetOrthofraphicSize(NORMAL_ORTHOGRAPHIC_SIZE);
    }
}
```

**GameManager.cs**
```cs
using System.Collections.Generic;
using Unity.Cinemachine;
using UnityEngine;
using UnityEngine.Rendering;
using UnityEngine.SceneManagement;

public class GameManager : MonoBehaviour
{
    private static int levelNumber = 1;
    [SerializeField] private List<GameLevel> gameLevelList;
    [SerializeField] private CinemachineCamera cinemachineCamera;


    private void Start()
    {
        Lander.Instance.OnStateChanged += Lander_OnStateChanged;

        LoadCurrentLevel();
    } 

    private void LoadCurrentLevel()
    {
        foreach(GameLevel gameLevel in gameLevelList)
        {
            if(gameLevel.GetLevelNumber() == levelNumber)
            {
                GameLevel spawnedGameLevel = Instantiate(gameLevel, Vector3.zero, Quaternion.identity);
                cinemachineCamera.Target.TrackingTarget = spawnedGameLevel.GetCameraStartTargetPosition();
                CinemachineCameraZoom2D.Instance.SetTargetOrthofraphicSize(spawnedGameLevel.GetZoomedOutOrthographicSize());
            }
        }
    }

    private void Lander_OnStateChanged(object sender, Lander.OnStateChangedEventArgs e)
    {
        isTimerActive = e.state == Lander.State.Normal;

        if(e.state == Lander.State.Normal)
        {
            cinemachineCamera.Target.TrackingTarget = Lander.Instance.transform;
            CinemachineCameraZoom2D.Instance.SetNormalOrthographicSize();
        }
    }
}
```
# Input System Refactoring, Gamepad
- [ ] [Input System Package - Code Monkey tutorial](https://www.youtube.com/watch?v=Yjee_e4fICc)
- [ ] Input Actions (creating new input actions Assets->Right Click->Create->Input Actions)
- [ ] [[Input Actions Editor]] - action maps, action and action properties (Different action maps can be created for different purposes, for example in a game with complex input systems, we can have a walking action map, a driving action map, a shooting action map, etc.)
- [ ] After saving the actions -> Generate C# class and Apply

**After the C# class is generated, open it in the code editor to view its contents. There will be a struct within the script that contains the actions defined in the action editor**
- Create a wrapper class that interacts with this C# class to handle inputs.
- For example, the name of the input actions class is `InputActions`, then create a script called `GameInput`

```cs
using UnityEngine;

public class GameInput : MonoBehaviour
{
    public static GameInput Instance { get; private set; }

    private InputActions inputActions;

    private void Awake()
    {
        Instance = this;
        inputActions = new InputActions();
        inputActions.Enable(); // this needs to be enabled always otherwise the actions won't work
    }

    public bool isUpActionPressed()
    {
        return inputActions.Player.LanderUp.IsPressed();
    }

    public bool isRightActionPressed()
    {
        return inputActions.Player.LanderRight.IsPressed();
    }

    public bool isLeftActionPressed()
    {
        return inputActions.Player.LanderLeft.IsPressed();
    }
    
    private void OnDestroy()
{
    inputActions.Disable();
}
}
```

Use the above methods to listen to inputs in the `Lnader.cs`
```cs
using System;
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
    private void FixedUpdate()
    {

        switch(state)
        {
            default:
                case State.WaitingToStart:
                if (GameInput.Instance.isUpActionPressed() ||
                   GameInput.Instance.isLeftActionPressed() ||
                   GameInput.Instance.isRightActionPressed())
                {
                    //ConsumeFuel();
                }
                break;
                case State.Normal:
                if (GameInput.Instance.isUpActionPressed() ||
                   GameInput.Instance.isLeftActionPressed() ||
                   GameInput.Instance.isRightActionPressed())
                {
                    ConsumeFuel();
                }

                if (GameInput.Instance.isUpActionPressed())
                {
                    float force = 700f;
                    landerRigidBody2D.AddForce(force * transform.up * Time.deltaTime);
                    OnUpForce?.Invoke(this, EventArgs.Empty);
                }

                if (GameInput.Instance.isLeftActionPressed())
                {
                    float turnSpeed = +100f;
                    landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
                    OnLeftForce?.Invoke(this, EventArgs.Empty);
                }

                if (GameInput.Instance.isRightActionPressed())
                {
                    float turnSpeed = -100f;
                    landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
                    OnRightForce?.Invoke(this, EventArgs.Empty);
                }
                break;
                case State.GameOver:
                // do nothing
                break;
        }
    }
```

> Controller bindings can also be added similarly by listening to inputs while a controller is connected.
# Touch Input
- To create a touch input system, you have to design a touch UI within the Canvas. For simple button inputs, you can design buttons with basic images provided by the Unity editor. After designing the button, we need to add a component to the button which will listen to player inputs.
- [ ] On-Screen Button component

> To enable or disable a game object, select the object and press (alt + shift + a)

**Touch Screen Joystick**
- To listen to input using a touch screen joystick, we have to create a new action (let's call it Movement) inside the input action editor.
- In the action properties of the Movement action, choose action type - Value and Control type - Vector2 for 2d movement.
- Add a binding to the left stick of the gamepad to the Movement action.
- Inside the `GameInput` script, expose the Movement action:

```cs
public Vector2 GetMovementInputVector2()
{
    return inputActions.Player.Movement.ReadValue<Vector2>();
}
```

Use this method in the Lander script to listen to inputs:
```cs
private void FixedUpdate()
{
    switch(state)
    {
        default:
            case State.WaitingToStart:
            if (GameInput.Instance.isUpActionPressed() ||
               GameInput.Instance.isLeftActionPressed() ||
               GameInput.Instance.isRightActionPressed() ||
               GameInput.Instance.GetMovementInputVector2() != Vector2.zero)
            {
                //ConsumeFuel();
            }
            break;
            case State.Normal:
            if (GameInput.Instance.isUpActionPressed() ||
               GameInput.Instance.isLeftActionPressed() ||
               GameInput.Instance.isRightActionPressed() ||
               GameInput.Instance.GetMovementInputVector2() != Vector2.zero)
            {
                ConsumeFuel();
            }

            float gamepadDeadZone = 0.2f;
            if (GameInput.Instance.isUpActionPressed() || GameInput.Instance.GetMovementInputVector2().y > gamepadDeadZone)
            {
                float force = 700f;
                landerRigidBody2D.AddForce(force * transform.up * Time.deltaTime);
                OnUpForce?.Invoke(this, EventArgs.Empty);
            }

            if (GameInput.Instance.isLeftActionPressed() || GameInput.Instance.GetMovementInputVector2().x < -gamepadDeadZone)
            {
                float turnSpeed = +100f;
                landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
                OnLeftForce?.Invoke(this, EventArgs.Empty);
            }

            if (GameInput.Instance.isRightActionPressed() || GameInput.Instance.GetMovementInputVector2().x > gamepadDeadZone)
            {
                float turnSpeed = -100f;
                landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
                OnRightForce?.Invoke(this, EventArgs.Empty);
            }
            break;
            case State.GameOver:
            // do nothing
            break;
    }
```

- Now design the joystick inside the TouchUI in canvas. Add the On-Screen Stick component to the joystick UI. In the control path property of the component, choose Left Stick(GamePad) or listen tot input of the gamepad.
- [ ] On-Screen Stick
# Main menu, Loading
- For main menu, you can create a new scene (Project->Scene->Create->Scene->Scene) and name it `MainMenuScene`
- Open the main menu scene and create a new canvas in the hierarchy. Set up the canvas with the below settings:
	- UI Scale Mode - Scale with Screen size
	- Reference resolution - 1920 X 1080
	- Screen match mode - match width or height
	- Match - 1(Height)

**Creating the main menu UI**
- Inside the canvas, create an empty game object and stretch the object to occupy the entire canvas.
- Press alt and then select the stretch option to set the position of the background as well to fit the entire canvas.

> After adding the main menu scene, make sure to add it to the scene list (File->Build Profiles ->Scene List) or press (Ctrl + Shift + B)

**Logic of the main menu**
- We need to have a scene loader static class to handle what scene needs to be loaded.

```cs
using UnityEngine;
using UnityEngine.SceneManagement;

public static class SceneLoader
{
    public enum Scene
    {
        MainMenuScene,
        GameScene
    }

    public static void LoadScene(Scene scene)
    {
        SceneManager.LoadScene(scene.ToString());
    }
}
```

The main menu UI class will handle the button events and invoke the appropriate method:
```cs
using UnityEngine;
using UnityEngine.UI;

public class MainMenuUI : MonoBehaviour
{
    [SerializeField] private Button playButton;
    [SerializeField] private Button quitButton;

    private void Awake()
    {
        playButton.onClick.AddListener(() =>
        {
            SceneLoader.LoadScene(SceneLoader.Scene.GameScene);
        });
        quitButton.onClick.AddListener(() =>
        {
            Application.Quit();
        });
    }
}
```

In the game manager class we also need to update the explicit index to retry the level with the appropriate method call.
```cs
public void RetryLevel()
{
    SceneLoader.LoadScene(SceneLoader.Scene.GameScene);
}
```
## Pause Menu
- First design a paused UI in the Game Scene.

**Attach a script to handle pausing and unpausing the game:**
```cs
using UnityEngine;
using UnityEngine.UI;

public class PausedUI : MonoBehaviour
{
    [SerializeField] private Button resumeButton;

    private void Awake()
    {
        resumeButton.onClick.AddListener(() =>
        {
            GameManager.Instance.UnpauseGame();
        });
    }

    private void Start()
    {
        GameManager.Instance.OnGamePaused += GameManager_OnGamePaused;
        GameManager.Instance.OnGameUnpaused += GameManager_OnGameUnpaused;


        Hide();
    }

    private void GameManager_OnGamePaused(object sender, System.EventArgs e)
    {
        Show();
    }

    private void GameManager_OnGameUnpaused(object sender, System.EventArgs e)
    {
        Hide();
    }

    private void Show()
    {
        gameObject.SetActive(true);
    }

    private void Hide()
    {
        gameObject.SetActive(false);
    }
}
```

**We need to fire an event when the esc key is pressed. For than we need to modify the GameInput script:**
```cs
using System;
using UnityEngine;

public class GameInput : MonoBehaviour
{
    public static GameInput Instance { get; private set; }

    public event EventHandler OnMenuButtonPressed; // updates

    private InputActions inputActions;

    private void Awake()
    {
        Instance = this;
        inputActions = new InputActions();
        inputActions.Enable();

        inputActions.Player.Menu.performed += Menu_performed; // updates
    }

// updates
    private void Menu_performed(UnityEngine.InputSystem.InputAction.CallbackContext obj)
    {
        OnMenuButtonPressed?.Invoke(this, EventArgs.Empty);
    }
/////////////////////////////

    public bool isUpActionPressed()
    {
        return inputActions.Player.LanderUp.IsPressed();
    }

    public bool isRightActionPressed()
    {
        return inputActions.Player.LanderRight.IsPressed();
    }

    public bool isLeftActionPressed()
    {
        return inputActions.Player.LanderLeft.IsPressed();
    }

    public Vector2 GetMovementInputVector2()
    {
        return inputActions.Player.Movement.ReadValue<Vector2>();
    }

    private void OnDestroy()
    {
        inputActions.Disable();
    }
}
```

**We also need to make some changes to the GameManager script:**
```cs
public class GameManager : MonoBehaviour
{
    public event EventHandler OnGamePaused;
    public event EventHandler OnGameUnpaused;

    private void Start()
    {
        GameInput.Instance.OnMenuButtonPressed += GameInput_OnMenuButtonPressed;
    }

    private void GameInput_OnMenuButtonPressed(object sender, System.EventArgs e)
    {
        PauseUnpauseGame();
    }
    
    public void PauseUnpauseGame()
    {
        if(Time.timeScale == 1f)
        {
            PauseGame();
        }
        else
        {
            UnpauseGame();
        }
    }

    public void PauseGame()
    {
        Time.timeScale = 0f;
        OnGamePaused?.Invoke(this, EventArgs.Empty);
    }

    public void UnpauseGame()
    {
        Time.timeScale = 1f;
        OnGameUnpaused?.Invoke(this, EventArgs.Empty);
    }
}
```

- [ ] Time.TimeScale property
# Sounds And Music
**For basic pickup and crash or successful landing audio clips:** A sound manager script is added to keep the code decoupled.
```cs
using UnityEngine;

public class SoundManager : MonoBehaviour
{
    [SerializeField] private AudioClip fuelPickupAudioClip;
    [SerializeField] private AudioClip coinPickupAudioClip;
    [SerializeField] private AudioClip crashAudioClip;
    [SerializeField] private AudioClip landingSuccessAudioClip;

    private void Start()
    {
        Lander.Instance.OnFuelPickup += Lander_OnFuelPickup;
        Lander.Instance.OnCoinPickup += Lander_OnCoinPickup;
        Lander.Instance.OnLanded += Lander_OnLanded;
    }

    private void Lander_OnFuelPickup(object sender, System.EventArgs e)
    {
        AudioSource.PlayClipAtPoint(fuelPickupAudioClip, Camera.main.transform.position);
    }

    private void Lander_OnCoinPickup(object sender, System.EventArgs e)
    {
        AudioSource.PlayClipAtPoint(coinPickupAudioClip, Camera.main.transform.position);
    }

    private void Lander_OnLanded(object sender, Lander.OnLandedEventArgs e)
    {
        switch(e.landingType)
        {
            case Lander.LandingType.Success:
                AudioSource.PlayClipAtPoint(landingSuccessAudioClip, Camera.main.transform.position);
                break;
            default:
                AudioSource.PlayClipAtPoint(crashAudioClip, Camera.main.transform.position);
                break;
        }
    }
}
```
## Thruster Audio - Continuous audio playback
- [ ] Audio Source component

- To play the thruster audio continuously, we need to create an empty game object inside the Lander game object in the scene. Name the empty game object `ThrusterAudio`.
- In the ThrusterAudio, add the Audio source component and add the thruster audio source.
- Uncheck the play on awake property and enable the loop property.
- Select the Spatial Blend to 0 (left 2D)
- On the parent game object `Lander`, add another script called `LanderAudio`.

**LanderAudio**
```cs
using UnityEngine;

public class LanderAudio : MonoBehaviour
{
    [SerializeField] private AudioSource thrusterAudioSource;

    private Lander lander;

    private void Awake()
    {
        lander = GetComponent<Lander>();
    }

    private void Start()
    {
        lander.OnBeforeForce += Lander_OnBeforeForce;
        lander.OnUpForce += Lander_OnUpForce;
        lander.OnLeftForce += Lander_OnLeftForce;
        lander.OnRightForce += Lander_OnRightForce;

        thrusterAudioSource.Pause();
    }

    private void Lander_OnRightForce(object sender, System.EventArgs e)
    {
        if(!thrusterAudioSource.isPlaying)
        {
            thrusterAudioSource.Play();
        }
    }

    private void Lander_OnLeftForce(object sender, System.EventArgs e)
    {
        if (!thrusterAudioSource.isPlaying)
        {
            thrusterAudioSource.Play();
        }
    }

    private void Lander_OnUpForce(object sender, System.EventArgs e)
    {
        if (!thrusterAudioSource.isPlaying)
        {
            thrusterAudioSource.Play();
        }
    }

    private void Lander_OnBeforeForce(object sender, System.EventArgs e)
    {
        thrusterAudioSource.Pause();
    }
}
```
## Music
Empty game object called MusicManager, add Audio Source component.
Attach MusicManager script
```cs
using UnityEngine;

public class MusicManager : MonoBehaviour
{
    private static float musicTime;

    private AudioSource musicAudioSource;

    private void Awake()
    {
        musicAudioSource = GetComponent<AudioSource>();
        musicAudioSource.time = musicTime;
    }

    private void Update()
    {
        musicTime = musicAudioSource.time;
    }
}
```
## Changing the volume
- Update the paused UI to include the sound and music control buttons.
- Modify the MusicManager and SoundManager scripts to control the volume of the sound and music.

**SoundManager**
```cs
using System;
using UnityEngine;

public class SoundManager : MonoBehaviour
{
    private const int SOUND_VOLUME_MAX = 10;
    private static int soundVolume = 6;

    public event EventHandler OnSoundVolumeChanged;

    public static SoundManager Instance { get; private set; }

    [SerializeField] private AudioClip fuelPickupAudioClip;
    [SerializeField] private AudioClip coinPickupAudioClip;
    [SerializeField] private AudioClip crashAudioClip;
    [SerializeField] private AudioClip landingSuccessAudioClip;

    private void Awake()
    {
        Instance = this;
    }

    private void Start()
    {
        Lander.Instance.OnFuelPickup += Lander_OnFuelPickup;
        Lander.Instance.OnCoinPickup += Lander_OnCoinPickup;
        Lander.Instance.OnLanded += Lander_OnLanded;
    }

    private void Lander_OnFuelPickup(object sender, System.EventArgs e)
    {
        AudioSource.PlayClipAtPoint(fuelPickupAudioClip, Camera.main.transform.position, GetSoundVolumeNormalized());
    }

    private void Lander_OnCoinPickup(object sender, System.EventArgs e)
    {
        AudioSource.PlayClipAtPoint(coinPickupAudioClip, Camera.main.transform.position, GetSoundVolumeNormalized());
    }

    private void Lander_OnLanded(object sender, Lander.OnLandedEventArgs e)
    {
        switch(e.landingType)
        {
            case Lander.LandingType.Success:
                AudioSource.PlayClipAtPoint(landingSuccessAudioClip, Camera.main.transform.position, GetSoundVolumeNormalized());
                break;
            default:
                AudioSource.PlayClipAtPoint(crashAudioClip, Camera.main.transform.position, GetSoundVolumeNormalized());
                break;
        }
    }

    public void ChangeSoundVolume()
    {
        soundVolume = (soundVolume + 1) % SOUND_VOLUME_MAX;
        OnSoundVolumeChanged?.Invoke(this, EventArgs.Empty);
    }

    public int GetSoundVolume()
    {
        return soundVolume;
    }

    public float GetSoundVolumeNormalized()
    {
        return (float)soundVolume / SOUND_VOLUME_MAX;
    }
}
```

**MusicManager**
```cs
using System;
using UnityEngine;

public class MusicManager : MonoBehaviour
{
    private const int MUSIC_VOLUME_MAX = 10;

    public static MusicManager Instance { get; private set; }

    private static float musicTime;
    private static int musicVolume = 4;

    public event EventHandler OnMusicVolumeChanged;

    private AudioSource musicAudioSource;

    private void Awake()
    {
        Instance = this;
        musicAudioSource = GetComponent<AudioSource>();
        musicAudioSource.time = musicTime;
    }

    private void Start()
    {
        musicAudioSource.volume = GetMusicVolumeNormalized();
    }

    private void Update()
    {
        musicTime = musicAudioSource.time;
    }

    public void ChangeMusicVolume()
    {
        musicVolume = (musicVolume + 1) % MUSIC_VOLUME_MAX;
        musicAudioSource.volume = GetMusicVolumeNormalized();
        OnMusicVolumeChanged?.Invoke(this, EventArgs.Empty);
    }

    public int GetMusicVolume()
    {
        return musicVolume;
    }

    public float GetMusicVolumeNormalized()
    {
        return (float)musicVolume / MUSIC_VOLUME_MAX;
    }
}
```

**PausedUI**
```cs
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class PausedUI : MonoBehaviour
{
    [SerializeField] private Button resumeButton;
    [SerializeField] private Button mainMenuButton;
    [SerializeField] private Button soundVolumeButton;
    [SerializeField] private TextMeshProUGUI soundVolumeTextMesh;
    [SerializeField] private Button musicVolumeButton;
    [SerializeField] private TextMeshProUGUI musicVolumeTextMesh;

    private void Awake()
    {
        resumeButton.onClick.AddListener(() =>
        {
            GameManager.Instance.UnpauseGame();
        });

        mainMenuButton.onClick.AddListener(() =>
        {
            SceneLoader.LoadScene(SceneLoader.Scene.MainMenuScene);
        });
        soundVolumeButton.onClick.AddListener(() => {
            SoundManager.Instance.ChangeSoundVolume();
            soundVolumeTextMesh.text = "SOUND: " + SoundManager.Instance.GetSoundVolume().ToString();
        });
        musicVolumeButton.onClick.AddListener(() => { 
            MusicManager.Instance.ChangeMusicVolume();
            musicVolumeTextMesh.text = "MUSIC: " + MusicManager.Instance.GetMusicVolume().ToString();
        });
    }

    private void Start()
    {
        GameManager.Instance.OnGamePaused += GameManager_OnGamePaused;
        GameManager.Instance.OnGameUnpaused += GameManager_OnGameUnpaused;

        soundVolumeTextMesh.text = "SOUND: " + SoundManager.Instance.GetSoundVolume().ToString();
        musicVolumeTextMesh.text = "MUSIC: " + MusicManager.Instance.GetMusicVolume().ToString();
        Hide();
    }

    private void GameManager_OnGamePaused(object sender, System.EventArgs e)
    {
        Show();
    }

    private void GameManager_OnGameUnpaused(object sender, System.EventArgs e)
    {
        Hide();
    }

    private void Show()
    {
        gameObject.SetActive(true);
        resumeButton.Select();
    }

    private void Hide()
    {
        gameObject.SetActive(false);
    }
}
```
# Other Bonus Mechanics
- [ ] Scriptable objects (for key-door systems)
- [ ] Cinemachine impulse (source and listener components) for screen shakes
- [ ] Trail Renderer component (for trails of moving objects)
- [ ] Light2D component
- [ ] Animator component (for animations)
## Parallax Background
- We can add a parallax effect by adding a script on the background game object that contains the background image in the scene.

```cs
using UnityEngine;

public class ParallaxBackground : MonoBehaviour
{
    [SerializeField] private float parallaxMultiplier = 0.1f;

    private Vector2 lastCameraPosition;

    private void Start()
    {
        lastCameraPosition = Camera.main.transform.position;
    }

    private void LateUpdate()
    {
        Vector2 newCameraPosition = Camera.main.transform.position;
        Vector2 positionDelta = newCameraPosition - lastCameraPosition;

        transform.position += (Vector3)positionDelta * parallaxMultiplier;
        lastCameraPosition = newCameraPosition;
    }
}
```

- [ ] Creating 2D tileable textures (in Photoshop and Unity) texture2D
- [ ] Unity Version Control

