The parallax effect creates an illusion of depth by making nearby objects appear to move faster than distant ones relative to the observer's viewpoint. This optical phenomenon occurs due to perspective shifts, where closer elements shift more noticeably against a background when the viewer changes position.

**Scientific Bias**
- Parallax describes the apparent displacement of an object viewed from two different lines of sight, forming a measurable angle between them.
- Astronomers use stellar parallax to estimate star distances by observing shifts against distant background stars over Earth's orbit. 
- Everyday examples include roadside trees whipping by faster than far-off mountains while driving.

**In Game Design**
- We can simulate the parallax background in 2D environments by offsetting background layers slower than the camera, mimicking depth in the 2D scene - closer layers use higher multipliers (e.g., 0.5), distant ones use lower multipliers (e.g., 0.1).

**Simulating a Parallax Background**
- We need to attach a custom script to the background game object that contains the logic for parallax background.
```C#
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

**Core Components**
The class `ParallaxBackground` inherits from `MonoBehaviour` and uses a serialized field `parallaxMultiplier` (default 0.1f) to set the movement speed relative to the camera—lower values create deeper, slower layers. The `lastCameraPosition` variable stores the camera's position from the previous frame for calculating deltas.

**Initialization**
In `Start()`, the script captures the initial position of the main camera via `Camera.main.transform.position` and assigns it to `lastCameraPosition`. This establishes a baseline before any movement occurs.

**Movement Logic**
`LateUpdate()` runs after all `Update()` methods, ensuring the camera has finalized its position for the frame (critical for smooth following). It computes the camera's new position, finds the delta from the last frame (`positionDelta`), scales it by `parallaxMultiplier`, and adds it to the object's transform position. Finally, it updates `lastCameraPosition` for the next frame. This avoids jitter since `LateUpdate` executes post-camera logic.

