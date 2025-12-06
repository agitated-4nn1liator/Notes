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
# Sprite Shape Profile
- Sprite Shape Profile contains the settings that determine which Sprites appear on a Sprite shape at specific angle ranges.
- Same Sprite Shape profiles can be used for multiple sprite shapes in the same scene.

**Creating a Sprite Shape Profile:**
In the project window - Assets -> Create -> 2D -> Sprite Shape Profile
## Property Settings

| **Property**                     | **Function**                                                                                                                                                                                                                                                             |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Control Points**               | -                                                                                                                                                                                                                                                                        |
| Use Sprite Borders               | Enable to draw the Sprite Borders of a Sprite at the control point. Define the Sprite Borders in the Sprite Editor.                                                                                                                                                      |
| **Fill**                         | -                                                                                                                                                                                                                                                                        |
| Texture                          | Set the texture to be used as a Fill. Has no effect if the Open Ended property on the Sprite Shape Controller setting is enabled (Open sprite shapes).                                                                                                                   |
| Offset                           | Determines the border offset at the edges of the Fill texture.                                                                                                                                                                                                           |
| Angle Ranges (tool)              | Used to create angle ranges and assign sprites to those ranges.                                                                                                                                                                                                          |
| Start (Degrees)                  | Enter the starting angle for the selected angle range.                                                                                                                                                                                                                   |
| End (Degrees)                    | Enter the ending angle for the selected angle range.                                                                                                                                                                                                                     |
| Sprites                          | List of sprites assigned to the selected angle range. The order of Sprites in the list determines their Sprite Variant number, starting from zero at the top of the list. The first Sprite at the top of the list is the Sprite displayed by default at a Control Point. |
| **Corners** (All Corner Options) | Assigns specific Sprites to be displayed on the Sprite Shape at the respective corners.                                                                                                                                                                                  |
> To learn more about the angle ranges and open sprite shapes, visit [this page](https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@3.0/manual/SSProfile.html).

