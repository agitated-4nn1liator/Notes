If the gizmos within the scene view are not visible or have been changed, we can reset them using the Tool Settings provided in the Overlay Menu.

**Toggle Tool Handle Position**
The Toggle Tool Handle Position in Unity Editor's Scene view toolbar switches the reference point for transform tool gizmos (Move, Rotate, Scale) between Pivot and Center modes.
- Pivot Mode - Pivot positions the gizmo at the `GameObject's` individual pivot point, defined by its Transform component or the mesh's origin from the import file (e.g., Blender's object origin). For multiple selected objects, each gizmo stays at its own pivot. Rotations and scales apply around this intrinsic point, preserving per-object alignment. **(Default)**
- Center Mode - Center positions the gizmo at the averaged geometric center (bounding box midpoint) of all selected `GameObjects` combined. Transformations affect the group as a whole, snapping the shared gizmo to this calculated position for easier multi-object editing.

**Toggle Tool Handle Rotation**
The Toggle Tool Handle Rotation in Unity Editor's Scene view toolbar switches the orientation reference for transform tool gizmos (primarily Rotate and Scale) between Local and Global modes.
- Local Mode - Local aligns the gizmo axes to the selected `GameObject's` own Transform rotation, so colored handles (red=X, green=Y, blue=Z) match the object's local coordinate system. Rotations occur relative to the object's current orientation, enabling intuitive adjustments like aligning a rotated cube's handles to its faces. This mode suits per-object editing where world alignment isn't needed. **(Default)**
- Global Mode - Global fixes the gizmo axes to the world coordinate system, ignoring individual object rotations. Handles always point in fixed world directions (X along world X-axis), simplifying uniform transformations across misaligned objects. Multi-selections use shared world-aligned gizmos for consistent group editing.

