---

---
- [ ] Box Collider / 2D
- [ ] Capsule Collider / 2D
- [ ] Cinemachine Decollider
- [ ] Circle Collider 2D
- [ ] Composite Collider 2D
- [ ] Custom Collider 2D
- [ ] Edge Collider 2D
- [ ] Mesh Collider
- [ ] Polygon Collider 2D
- [ ] Sphere Collider
- [ ] Terrain Collider
- [ ] Tilemap Collider 2D
- [ ] Wheel Collider
---
Collider components are used to detect collisions and triggers in both 2D and 3D physics simulations.
# Box Collider
# Box Collider 2D
- Unity has separate versions of Box Collider for 2D and 3D use cases.
- It defines rectangular collision bounds, ideal for walls, crates, or platforms.

**Property Overview:**
- **Material:** Select the Physics Material 2D that determines properties of collisions, such as friction and bounciness.
- **Is Trigger:** Enable this if you want the collider to behave as a trigger. The physics system will ignore this collider when the option is enabled.
- **Auto Tiling:** Enable this if the [[Sprite Renderer]] component for the selected Sprite hast the Draw Mode set to Tiled. This automatically updates the shape of the collider, allowing it to automatically readjust when the Sprite's dimensions change.
- **Offset:** Sets the local offset values of the Collider 2D geometry.
- **Size:** Sets the size of the box in local space units.
- **Edge Radius:** It forms a radius around the edge of the collider. This results in a larger Collider 2D with rounded convex corners. The default value is 0 (no radius).
