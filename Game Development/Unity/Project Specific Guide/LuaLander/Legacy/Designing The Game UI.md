Unity provides a root container for all UI elements called [[Canvas]] which is automatically created when adding the UI via `GameObject` > UI. It manages rendering, scaling, and positioning of the entire UI hierarchy using `RectTransform` components.

All UI elements must be children of a Canvas; draw order follows Hierarchy position (later siblings render on top).

**Canvas Render Modes**

| Mode                       | Use Case                      | Setup                     |
| -------------------------- | ----------------------------- | ------------------------- |
| **Screen Space - Overlay** | HUD, menus (always on screen) | Default, no camera needed |
| **Screen Space - Camera**  | 3D UI facing camera           | Assign main camera        |
| **World Space**            | In-world signs, billboards    | Position in 3D space      |

> For more info on creating UI, visit [this link](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html).