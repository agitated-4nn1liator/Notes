- The Sprite Renderer component is responsible for displaying the 2D images ([[Sprites]]) in both 2D and 3D scenes.
- It is an essential component for rendering the visual representation of [[Game Objects]] that use sprites.
# Properties of Sprite Renderer Component
## Sprite
- This property holds the sprite image to be rendered, which is generally generated from a texture set as a sprite in the texture importer.
## Color
- It allows tinting the sprite by changing its vertex color.
- It is useful for effects like fading or highlighting.
## Flip
- It enables flipping the sprite along X or Y axes.
- It is useful for creating mirrored versions without needing separate images.
## Material
- It defines the material (shader) used to render the sprites, allowing custom effects or optimized performance.
## Draw Mode
- It controls how the sprite is drawn and scaled.
- It is useful in designing UI and scalable sprites.
- There are 3 draw modes available in Unity editor - Simple, Sliced (for 9-slicing), and Tiled.

**Simple Draw Mode**
- It is the default mode.
- The sprite scales uniformly in all directions when you resize the `GameObject`.
- It simply stretches or shrinks the entire entire image, which can lead to distortion if the sprite is resized unevenly.
- No 9-slicing is applied.

**Sliced Draw Mode**
- This mode applies 9-slicing to the sprite.
- The sprite is divided into 9 sections - 4 corners, 4 edges, and the center.
- The corner sections stay the same size, preventing distortion in these areas.
- The edges (top, bottom, left, right) and the center stretch to fill the resized area.
- This is ideal for UI elements like buttons or panels that need to scale but maintain border proportions without distortion.

**Tiled Draw Mode**
- It also uses 9-slicing, but instead of stretching the edges and center, it repeats (tiles) these sections.
- The corners remain unchanged.
- The center and edges are tiled horizontally and vertically to fill the area.
- It is useful for backgrounds or patterns where you want the image to repeat instead of stretch.
- Additional tile mode options control how the tiling behaves when the size changes.

**9-Slicing**
- It is a technique where a sprite is divided into a grid of 9 sections: four corners, four edges, and the center. 
- This allows the corners to remain fixed in size, preserving their shape and preventing distortion, while the edges and center sections stretch or tile to accommodate resizing. 
- This technique is commonly used for UI elements to keep their borders crisp and unaffected by scaling while the middle areas adjust flexibly.
## Sorting Layer and Order in Layer
- It determines the rendering order relative to other sprites, vital for rendering visuals correctly.
## Mask Interaction
- Specifies how the sprite interacts with sprite masks for visibility control.
