A render pipeline performs a series of operations that take the contents of a scene, and displays them on a screen.

**Scene:** A Scene contains the environments and menus of your game. Think of each unique Scene file as a unique level. In each Scene, you place your environments, obstacles, and decorations, essentially designing and building your game in pieces.
# How A Render Pipeline Works
- **Culling:** The pipeline decides what objects to display from the scene. It removes objects that are outside the camera view (frustum culling) or hidden behind other objects (occlusion culling).
- **Rendering:** In this process, the render pipeline draws the objects with the correct lighting into pixel buffers.
- **Post-processing:** The pipeline modifies the pixel buffer to generate the final output frame for the display.

> A render pipeline repeats these steps each time unity generates a new frame.
## Scriptable Render Pipelines (SRP) In Unity
Unity provides 3 pre-built render pipelines with different performance capabilities. Alternatively, you can also build your own which are base on the SRP itself.

**1. Universal Render Pipeline (URP)**
It is a scriptable render pipeline that you can customize. It lets you create scalable graphics across a wide range of platforms. It works well with indie development.
![[URP_example.png]]

**2. High-Definition Render Pipeline (HDRP)**
It is a Scriptable Render Pipeline that lets you create cutting-edge, high-fidelity graphics on high-end platforms.
![[HDRP_example.png]]

**3. Built-in Render Pipeline**
It is a general purpose render pipeline with limited options for customization.
![[buil-in_render_pipeline.png]]

> The Scriptable Render Pipelines let you inspect and change how culling, rendering, and post-processing work directly in C#.
> Each render pipeline has the support for 2D as well as 3D projects.



