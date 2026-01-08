# Serialize Field
- `[SerializeField]` is a Unity-specific attribute that forces the Unity Inspector to serialize and display private or protected fields, enabling editing without making them public. 
- Unity's serialization system automatically handles public fields but ignores private ones unless this attribute is applied. 
- This maintains encapsulation while allowing designer-friendly access in the editor.

**Usage example:**
- Basic private field exposure: `[SerializeField] private int health = 100;`
- Implicit private (no access modifier needed): `[SerializeField] int score;`
- Backing field for properties: `[field: SerializeField] public float Health { get; private set; }`

**For example,** to add a field called `scoreMultiplier` to the `LandingPad` component, we can use the following code:
```c#
using UnityEngine;

public class LandingPad : MonoBehaviour
{
    [SerializeField] private int scoreMultiplier; // this will make the field available in the unity editor
}
```

