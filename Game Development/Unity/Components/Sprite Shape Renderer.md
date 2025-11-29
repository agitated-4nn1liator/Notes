- Sprite Shape Renderer is a Unity component on [[Game Objects]] with [[Sprite Shape Controller]] component.
- It is responsible for rendering dynamic 2D shapes formed by tiling sprites along a Spline path ([[Sprite Shapes]]).
- It is ideal for creating organic platforms, terrain, or borders in 2D games.
# Key Properties
- **Color:** It tints the entire sprite shape by multiplying the vertex color with this value.
- **Mask Interaction:** It controls interaction with Sprite Mask Components - *None* ignores mask, *Visible Inside Mask* makes the Sprite shape visible only where the Sprite mask is present, and *Visible Outside Mask* makes the Sprite shape visible only when it is outside of the Sprite Mask.
- **Sprite Shape Sort Point:** It defines the reference point on the Sprite shape for sorting on the render queue - *center* uses the geometric center as the reference point for sorting, and *pivot* uses a custom point that can be set in the sprite editor.
