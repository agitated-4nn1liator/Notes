# Projection
- The Main camera in Unity provides 2 different types of projections - Perspective and Orthographic.
- Orthographic and perspective projections in Unity's main camera define how 3D space renders on screen, with orthographic providing parallel lines without depth distortion and perspective mimicking human vision with realistic depth cues

**Core Differences**
- Orthographic projection uses a box-shaped viewing volume where objects maintain constant size regardless of distance, controlled by `orthographicSize` for uniform scaling. 
- Perspective projection employs a pyramid-shaped frustum where distant objects appear smaller, governed by `fieldOfView` for natural foreshortening and depth perception.

**Use Cases**
- Orthographic suits 2D games, UI, or isometric views to avoid size inconsistencies and ensure precise measurements. 
- Perspective fits 3D environments like first-person shooters or simulations for immersive depth, though it can distort edges in tight spaces.