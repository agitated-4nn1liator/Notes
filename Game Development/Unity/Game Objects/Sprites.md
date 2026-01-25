> Similar to Sprites, see [[Sprite Shapes]]

- Sprites are 2D graphic objects used to represent visual elements such as characters, items, or backgrounds in a scene.
- They are essentially textures (or images) that are displayed on the screen.
- They are primarily used in 2D games but can also be used in 3D for billboards or static images on a flat surface.

**Key characteristics:**
- Sprites are created by importing an image or a texture and setting its type to "Sprite" in the game engine.
- A [[Sprite Renderer]] component is added to the sprite game object, which makes it visible to the player.
- Sprites can be static or animated using sprite sheets, or keyframes, simulating movements or environmental effects.
# Static And Animated Sprites
In Unity, Static sprites are single, unchanging images used for non-animated elements like backgrounds or UI, while animated sprites are sequences of sprites (often from a Sprite Sheet) played in order to create movement, like characters or effects, controlled via Unity's animation tools or scripting for actions like walking, jumping, or attacking.

**Sprite Sheet**
- A sprite sheet is a single image file containing multiple individual sprites (like animation fames) arranged in a grid, allowing you to load one large image and slice out smaller parts for creating 2D animations by playing them sequentially.
- Instead of small files, you use one, then use Unity's Sprite editor to define each sprite's area and create animation clips that rapidly display these slices to create fluid movement.

> You must set the image's sprite mode to "Multiple" and use the sprite editor slicing tool to cut out individual sprites from the sheet.
## Static Sprites
- **Definition**: A single image file (e.g., a JPG, PNG) that represents a fixed visual element.
- **Usage**: Ideal for background tiles, UI buttons, static props, or any object that doesn't need to change frame-by-frame.
- **Performance**: Can be optimized using techniques like static batching to reduce draw calls, improving performance for many non-moving objects.
## Animated Sprites
- **Definition**: A collection of individual sprites (frames) from a sprite sheet, presented sequentially to create motion.
- **Creation in Unity**:
    1. Import a sprite sheet.
    2. Slice the sheet into individual frames using the Sprite Editor.
    3. Select the frames and drag them into the Hierarchy to automatically generate an Animator Controller and Animation Clip.
- **Control**: Playback speed, direction, and transitions between animations (e.g., Idle to Run) are managed through the Animator window and scripting.
- **Usage**: Essential for character animations (walking, running, jumping), particle effects, and dynamic game elements.
## Animating Sprites Using Sprite Sheet
To animate sprite in Unity, we need to make sure that we have the 2D Sprite package installed in our project. This will enable the sprite editor window on our sprite images. To do so, navigate to:
Window > Package Management > Package Manager > Unity Registry > 2D Sprite > Install

**Preparing the Sprite Sheet for animation**
- Import the Sprite Sheet in your project directory (Assets > Materials).
- Set the texture type of the Sprite Sheet to "Sprite (2D and UI)".
- Set the Sprite Mode to "Multiple".

Now the Sprite Sheet is prepared to be edited for animation. With the Sprite Sheet image selected, select the Open Sprite Editor from the Inspector window.
In the Sprite Editor, change the Slice settings to slice the image. The Sprite Sheet image contains multiple 2D sprite images distributed evenly, so a good approach is to set the slice type to "Grid by cell count". 
- Change the number of columns to the number of images in the sprite sheet.
- You can also apply padding to better fit the slicing.
- After adjusting the slicing settings, select "Slice".
- Now, apply the changes and close the Sprite Editor.

Now the Sprite Sheet is sliced and ready to be animated. Drag the sliced Sprite Sheet image in the Scene. This will prompt you to save the animation. Save the animation file in Assets > Animations directory.

Saving the animation creates 2 animation files within the animation directory - an animation clip and an animation controller.
Using the animation controller, we can adjust the animation settings such as speed, etc.

