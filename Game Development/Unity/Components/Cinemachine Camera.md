The [[Cinemachine]] Camera component represents a `Cinemachine` Camera in the Unity Scene.

> The documentation for the `Cinemachine Camera` component can be found [here](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineCamera.html).
# Properties of `CinemachineCamera`
## Orthographic Size
- It controls the zoom level for orthographic projections in Unity, defining half the vertical height of the camera's viewing volume in world units.
- It mirrors Unity's standard `Cameera.orthographicSize`, where the full vertical view height equals `orthographicSize` multiplied by 2, and the horizontal width adjusts based on the screen's aspect ratio.
- `Cinemachine` applies it dynamically to the linked main camera when the virtual camera is active, enabling smooth transitions via the `Cinemachine` Brain's blending.

**Practical Usage**
- Set it directly in the `Cinemachine` Virtual Camera's Lens section in the Inspector for 2D games, such as 5 units for a 10-unit tall view. 
- Lower values zoom in (tighter view), while higher values zoom out; changes blend smoothly without overriding perspective cameras.

> Access it via script as `virtualCamera.Lens.OrthographicSize` for runtime zooming, often paired with input for effects like player-focused close-ups. Ensure the projection of the [[Main Camera]] is orthographic, as the property is ignored otherwise.
## Game View Guides
- The Game View Guides property in Unity's `Cinemachine` Camera (or Virtual Camera) component toggles visual overlays in the Game view to preview and adjust framing, dead zones, and compositional elements from components like Composer or Position Composer.
- When enabled, it displays interactive guides such as dead zone rectangles, screen position markers, and framing bounds tied to the Look At or Follow targets, visible only when the relevant Aim/Body components (e.g., Composer) are active. 
- These aids help tune camera behavior in real-time without play mode, showing how the target fits within defined zones.
