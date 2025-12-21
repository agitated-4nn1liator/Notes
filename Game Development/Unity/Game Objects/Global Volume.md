- Global Volume is a type of volume in the Universal Render Pipeline (URP) that affects the entire scene uniformly.
- It is used to apply effects such as lighting, [[Post Processing]] and environmental settings globally, regardless of the camera's location.
- It is a game object which has 2 components attached to it - [[Game Development/Unity/Components/Transform]] and [[Volume]].

**What is Global Volume**
- The global volume has its volume component set to "global" mode, meaning its effects are applied to everywhere in the scene.
- This contrasts with Local Volume which affects only spatial areas defined by colliders.
- The global volume carries post-processing profiles that define visual effects such as color adjustments, bloom, vignette and more.

**Usage Context**
- Global volumes are ideal for consistent visual effects throughout the entire scene.
- They simplify applying effects without needing to set up spatial boundaries.

**Adding a Global Volume to the Scene**
Right click in the Hierarchy window -> Volume -> Global Volume -> Adjust the settings.

> To see the effects on the scene, make sure that [[Post Processing]] is enabled on the main camera.

