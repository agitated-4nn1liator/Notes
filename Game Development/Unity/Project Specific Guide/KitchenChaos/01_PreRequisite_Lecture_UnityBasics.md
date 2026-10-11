# Components
Each Game Object is defined by the components that are attached to it.
**For example,** to create a simple cube from an empty game object, we can follow the following steps:
1. Create an empty game object in the hierarchy.
2. Attach the [[Mesh Filter]] component on the object to hold a reference to the 3D mesh asset.
3. Attach the [[Mesh Renderer]] component to take the geometric data from the mesh filter and render it on the screen.
4. The cube will be rendered in the scene with a default pink color.
# Materials
- Materials are assets that define how the surface of a 3D or a 2D object is rendered.
- It controls the visual appearance of the object - such as its color, shininess, or texture - by combining a shader with specific property value.

**Key components of Material**
- *[[Shaders]]:* A small script that contains the mathematical calculations for how the GPU should draw pixels based on light and camera angles.
- *Textures:* Image files, like bitmaps or normal maps, wrapped on the surface to give it patterns, colors, or simulated bumps.

**How materials work**
- *Assignment:* Materials are applied to objects via a component like a [[Mesh Renderer]].
- *Reusability:* A single material file (`.mat`) can be shared across different objects in a scene, which optimizes rendering performance.
- *Separation from physics:* Materials in unity deal with appearance and lighting only, not physics of the object.
