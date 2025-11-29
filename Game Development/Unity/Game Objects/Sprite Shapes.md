- Sprite shapes in Unity are special 2D assets that allow you to create flexible, curved, or organic level geometry by tiling sprites along a custom path or outline.
- Unlike [[Sprites]], which are simple images, sprite shapes use a spline tool that lets you modify the shapes in real time.
- This is useful in designing platforms, terrain, or backgrounds in 2D.
- They are [[Game Objects]] that have [[Sprite Shape Renderer]] and [[Sprite Shape Controller]] components.

**Creating Sprite Shapes**
Right click in the Hierarchy window -> 2D Objects -> Sprite Shape -> Choose between open or closed sprite shapes.

**Key Features:**
- Sprite shapes automatically swap and deform sprites along the path, so the level edges look natural and seamless.
- You assign sprites for different angles and corners, making transitions more smooth as the spine bends and turns.
- Profiles define whether the shape is open-ended (suited for platform edges) or closed (encompassing an area, with optional fill texture).
- The [[Sprite Shape Controller]] component lets you edit control points to change the path's shape and appearance.