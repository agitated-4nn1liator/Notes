To modify the `TextMesh` to display something dynamically, we can use the following approach.
```c#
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

> For more info on the `TextMeshPro`, see [[TextMeshPro And TextMeshProUGUI]] article.

# `GetComponent` Method
In the above code, we've used the `GetComponent` to retrieve a reference to a specified component attached to a `GameObject`, returning the first match or `null` if none exists. 
In the example `LandingPad landingPad = GetComponent<LandingPad>();`, it searches the current `GameObject` (where the script runs) for a `LandingPad` component and assigns it to the `landingPad` variable.

**Key Characteristics of `GetComponent` method:**
- **Generic method**: `GetComponent<T>()` where `T` is the component type (MonoBehaviour, Collider, Rigidbody, etc.).
- **Performance note**: Cache the result in `Awake()` or `Start()` rather than calling repeatedly in `Update()`.
- **Returns null safely**: No exceptions thrown; check with `if(landingPad != null)` before use.

**Common Patterns**
```c#
// On current GameObject
LandingPad pad = GetComponent<LandingPad>();

// On another GameObject
LandingPad otherPad = otherGameObject.GetComponent<LandingPad>();

// Multiple components
LandingPad[] pads = GetComponents<LandingPad>();
```
## Differences Between `GetComponent` and `TryGetComponent`
`GetComponent` and `TryGetComponent` both retrieve components from `GameObjects` in Unity, but they differ significantly in return type, safety, and performance characteristics.

| Method                           | Returns          | Usage Pattern                                            |
| -------------------------------- | ---------------- | -------------------------------------------------------- |
| `GetComponent<T>()`              | `T` or `null`    | `var comp = GetComponent<T>(); if(comp != null) { ... }​ |
| `TryGetComponent<T>(out T comp)` | `bool` (success) | `if(TryGetComponent<T>(out var comp)) { ... }`​          |

- **Performance**: `TryGetComponent` avoids memory allocation in the Editor when components don't exist (~20% faster in benchmarks).
- **Safety**: `TryGetComponent` combines lookup + null check in one operation; no separate null checking needed.

**Recommendation**: Use `TryGetComponent` for runtime collision checks and uncertain component lookups; cache `GetComponent` results for guaranteed components in Start/Awake.

> For collision testing, see [[GameObject Detection]].

