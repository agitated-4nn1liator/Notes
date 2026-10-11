The logic for camera zoom can be encapsulated inside a separate script called `CinemachineCameraZoom2D`.
```C#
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
        cinemachineCamera.Lens.OrthographicSize = Mathf.Lerp(cinemachineCamera.Lens.OrthographicSize, targetOrthographicSize, Time.deltaTime * zoomSpeed);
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

`cinemachineCamera.Lens.OrthographicSize = Mathf.Lerp(cinemachineCamera.Lens.OrthographicSize, targetOrthographicSize, Time.deltaTime * zoomSpeed);`
- This line smoothly changes the camera’s zoom level (orthographic size) over time toward a target zoom value.
- `cinemachineCamera.Lens.OrthographicSize` is the current **zoom** value for an orthographic `Cinemachine` camera: smaller values = zoomed in, larger values = zoomed out.
- `targetOrthographicSize` is the **desired** zoom level you want to reach.
- `Time.deltaTime * zoomSpeed` produces a small value between 0 and 1 each frame, scaled by `zoomSpeed`, controlling how fast the zoom changes.
- `Mathf.Lerp(a, b, t)` returns a value between `a` and `b`, moving a fraction `t` of the way; here it moves the zoom a bit from the current value toward the target every frame, creating smooth zoom.

`Math.Lerp(float a, float b, float t)`
- This means `Linear intERPolation` between two numbers (a and b by a fraction of t).
- When `t = 0`, it returns `a`; when `t = 1`, it returns `b`; values in between give a straight-line blend between `a` and `b`.
- In update loops, using a small `t` each frame makes values smoothly “ease” toward a target instead of jumping instantly.
- This is useful to make transitions smooth instead of jittery.

