- The **Canvas** is the area that all UI elements should be inside. The Canvas is a Game Object with a Canvas component on it, and all UI elements must be children of such a Canvas.

- Creating a new UI element, such as an Image using the menu **`GameObject` > UI > Image**, automatically creates a Canvas, if there isn't already a Canvas in the scene. The UI element is created as a child to this Canvas.

- The Canvas area is shown as a rectangle in the Scene View. This makes it easy to position UI elements without needing to have the Game View visible at all times.

- Canvas uses the [[Event System]] object to help the Messaging System.

**Creating a Canvas for UI**
Hierarchy window -> UI -> Canvas will create a new canvas and add the `EventSystem` Game Object automatically to the Hierarchy.

**Draw Order of Elements**
- UI elements in the Canvas are drawn in the same order they appear in the Hierarchy. 
- The first child is drawn first, the second child next, and so on. 
- If two UI elements overlap, the later one will appear on top of the earlier one.
- To change which element appear on top of other elements, simply reorder the elements in the Hierarchy by dragging them. 
- The order can also be controlled from scripting by using these methods on the Transform component: `SetAsFirstSibling`, `SetAsLastSibling`, and `SetSiblingIndex`.

The Canvas Object will already have the following components attached to it:
- Canvas
- Canvas Scaler
- Graphic `Raycaster`
# Canvas Component
- The **Canvas** component represents the abstract space in which the UI is laid out and rendered. 
- All UI elements must be children of a `GameObject` that has a Canvas component attached.

We can specify the render modes for the UI elements using this component. Unity provides 3 different render modes:
- Screen Space - Overlay
- Screen Space - Camera
- World Space
## Screen Space - Overlay
- This render mode places UI elements on the screen rendered on top of the scene. 
- If the screen is resized or changes resolution, the Canvas will automatically change size to match this.

![[Canvas_ScreenSpace-Overlay.png]]
## Screen Space - Camera
- This is similar to **Screen Space - Overlay**, but in this render mode the Canvas is placed a given distance in front of a specified **Camera**. 
- The UI elements are rendered by this camera, which means that the Camera settings affect the appearance of the UI. 
- If the Camera is set to **Perspective**, the UI elements will be rendered with perspective, and the amount of perspective distortion can be controlled by the Camera **Field of View**. 
- If the screen is resized, changes resolution, or the camera frustum changes, the Canvas will automatically change size to match as well.

![[Canvas_ScreenSpace-Camera.png]]
## World Space
- In this render mode, the Canvas will behave as any other object in the scene. 
- The size of the Canvas can be set manually using its `Rect` Transform, and UI elements will render in front of or behind other objects in the scene based on 3D placement. 
- This is useful for UIs that are meant to be a part of the world. This is also known as a "diegetic interface".

![[Canvas_WorldSpace.png]]
# Canvas Scaler Component
- The Canvas Scaler component is used for controlling the overall scale and pixel density of UI elements in the Canvas. 
- This scaling affects everything under the Canvas, including font sizes and image borders.
## Properties
| **Property**             | **Function**                                                                              |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| **UI Scale Mode**        | Determines how UI elements in the Canvas are scaled.                                      |
| *Constant Pixel Size*    | Makes UI elements retain the same size in pixels regardless of screen size.               |
| *Scale With Screen Size* | Makes UI elements bigger the bigger the screen is.                                        |
| *Constant Physical Size* | Makes UI elements retain the same physical size regardless of screen size and resolution. |

**Settings for Constant Pixel Size**

| **Property**                  | **Function**                                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Scale Factor**              | Scales all UI elements in the Canvas by this factor.                                                        |
| **Reference Pixels Per Unit** | If a sprite has this 'Pixels Per Unit' setting, then one pixel in the sprite will cover one unit in the UI. |

**Settings for Scale With Screen Size**

| **Property**                  | **Function**                                                                                                                                                                                                           |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reference Resolution**      | The resolution the UI layout is designed for. If the screen resolution is larger, the UI will be scaled up, and if it's smaller, the UI will be scaled down. For example, for a desktop game, it can be `1920 x 1080`. |
| **Screen Match Mode**         | A mode used to scale the canvas area if the aspect ratio of the current resolution doesn't fit the reference resolution.                                                                                               |
| *Match Width or Height*       | Scale the canvas area with the width as reference, the height as reference, or something in between.                                                                                                                   |
| *Expand*                      | Expand the canvas area either horizontally or vertically, so the size of the canvas will never be smaller than the reference.                                                                                          |
| *Shrink*                      | Crop the canvas area either horizontally or vertically, so the size of the canvas will never be larger than the reference.                                                                                             |
| **Match**                     | Determines if the scaling is using the width or height as reference, or a mix in between. (Height is recommended)                                                                                                      |
| **Reference Pixels Per Unit** | If a sprite has this 'Pixels Per Unit' setting, then one pixel in the sprite will cover one unit in the UI. (Recommended value is 100)                                                                                 |

**Settings for Constant Physical Size**

| **Property**                  | **Function**                                                                                                                       |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Physical Unit**             | The physical unit to specify positions and sizes in.                                                                               |
| **Fallback Screen DPI**       | The DPI to assume if the screen DPI is not known.                                                                                  |
| **Default Sprite DPI**        | The pixels per inch to use for sprites that have a 'Pixels Per Unit' setting that matches the 'Reference Pixels Per Unit' setting. |
| **Reference Pixels Per Unit** | If a sprite has this 'Pixels Per Unit' setting, then its DPI will match the 'Default Sprite DPI' setting.                          |

**Settings for World Space Canvas (shown when Canvas component is set to World Space)**

| **Property**                  | **Function**                                                                                                                                                                                                                        |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dynamic Pixels Per Unit**   | The amount of pixels per unit to use for dynamically created bitmaps in the UI, such as Text.                                                                                                                                       |
| **Reference Pixels Per Unit** | If a sprite has this 'Pixels Per Unit' setting, then one pixel in the sprite will cover one unit in the world. If the 'Reference Pixels Per Unit' is set to 1, then the 'Pixels Per Unit' setting in the sprite will be used as-is. |
# Graphic `Raycaster`
- The Graphic `Raycaster` is used to `raycast` against a Canvas. 
- The `Raycaster` looks at all Graphics on the canvas and determines if any of them have been hit.
- The Graphic `Raycaster` can be configured to ignore `backfacing` Graphics as well as be blocked by 2D or 3D objects that exist in front of it. 
- A manual priority can also be applied if you want processing of this element to be forced to the front or back of the `Raycasting`.

| **Property**                 | **Function**                                                                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Ignore Reversed Graphics** | Should graphics facing away from the raycaster be considered?                                                 |
| **Blocking Objects**         | Type of objects that are checked to determine if they block graphic raycasts.                                 |
| **Blocking Mask**            | Type of objects specified through `LayerMask` that are checked to determine if they block graphic `raycasts`. |

> For more info on `Raycasters` see [this article](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/Raycasters.html).