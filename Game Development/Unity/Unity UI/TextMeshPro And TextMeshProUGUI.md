- `TextMeshPro` and `TextMeshProUGUI` are Unity's advanced text rendering components from the `TextMesh` Pro package, offering superior quality over legacy `TextMesh` and UI Text.
- `TextMeshPro` renders text as a 3D/world-space object on `GameObjects`, ideal for in-world labels, billboards, or floating text. 
- `TextMeshProUGUI` integrates with Unity's Canvas UI system for 2D screen-space text like menus, scores, and HUD elements.

We can use the `TextMeshPro` in C# scripting to access and modify text dynamically.

**For example:**
`TextMeshPro` for 3D/world text
```c#
using TMPro;
public class WorldText : MonoBehaviour {
    [SerializeField] private TextMeshPro textMesh;
    
    void UpdateScore(int score) {
        textMesh.text = $"Score: {score}";
        textMesh.color = Color.red; // Modify appearance
        textMesh.fontSize = 24;
    }
}
```

`TextMeshProUGUI` for UI canvas text
```c#
using TMPro;
using UnityEngine.UI;
public class UIText : MonoBehaviour {
    [SerializeField] private TextMeshProUGUI uiText;
    
    void UpdateHealth(int health) {
        uiText.text = $"Health: {health}%";
        uiText.alpha = health / 100f; // Fade with health
    }
}
```
# Key Properties for Modification
- `.text`: Set / get text content
- `.fontSize`: Adjust size
- `.color`, `.alpha`: Color and transparency
- `.fontMaterial`: Custom shaders/effects
- `.alignment`: Text alignment options

